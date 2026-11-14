# CalendarBot

A Discord bot for server Scheduled Events: it posts an alert before each event,
collects RSVPs with buttons, mirrors events between servers (`/sync`), and writes
an iCalendar (`.ics`) file per server.

It runs as **any number of identical, stateless instances**. They split Discord's
gateway shards through **NATS JetStream KV leases**, keep all durable state in
**PostgreSQL**, and send each alert exactly once.

- Current version: **v2.0.1** (`main`). v1 was a single process with in-memory timers.
- Production: one instance on a Raspberry Pi Zero 2 W (pm2), with PostgreSQL 15
  and NATS 2.15 on the same host. Host details are deliberately not in this file
  (public repo).
- Design narrative for humans: `docs/ARCHITECTURE.md`. User docs: `README.md`.
  This file is the working reference: how it is built, why, what must not
  regress, how to rebuild it, and where it is going.

## Commands

```bash
bun install
bun run typecheck      # tsc --noEmit (TypeScript 7, strict)
bun test               # 70 tests; needs `nats-server` on PATH
bun run build          # release/main.mjs + release/drizzle (runs on Node >= 22)
bun run db:generate    # new migration after editing src/db/schema.ts
bun dev                # watch mode; needs DATABASE_URL, NATS_URL, DISCORD_TOKEN
```

Runtime split: **Bun** for development, tests and bundling. **Node ≥ 22** runs the
bundle in production (ical-generator 11 requires it). Never use Bun-only APIs in
`src/` (`import.meta.dir`, `Bun.*`).

## Repository map

| Path | Responsibility |
| --- | --- |
| `src/main.ts` | Composition root: builds everything, wires lease events, graceful shutdown |
| `src/config.ts` | zod-validated env; `scrubDiscordShardingEnv()` (see Gotchas) |
| `src/cluster/nats.ts` | Connect (auth, TLS), open KV buckets, agree on shard count |
| `src/cluster/shard-coordinator.ts` | Shard leases, presence heartbeat, balancing, self-fencing |
| `src/cluster/identify-throttler.ts` | Cluster-wide Discord IDENTIFY rate limit (KV slots) |
| `src/cluster/shard-rpc.ts` | Request/reply addressed to a shard (`<cluster>.shard.N.rpc`) |
| `src/cluster/sync-feed.ts` | JetStream work queue, one durable consumer per shard |
| `src/cluster/status-service.ts` | NATS micro-service (`nats micro ls`, `<cluster>.cluster`) |
| `src/db/schema.ts`, `drizzle/` | Drizzle schema and generated SQL migrations |
| `src/db/repos/*.ts` | All SQL: guilds, events, alerts (claims), rsvps, sync |
| `src/discord/shard-runner.ts` | One discord.js `Client` per leased shard |
| `src/discord/shard-manager.ts` | Starts/stops runners; guild → client lookup |
| `src/discord/wire.ts` | Gateway event handlers and interaction routing |
| `src/discord/event-sync.ts` | Mirrors Discord events into Postgres; hooks for `/sync` |
| `src/discord/alert-message.ts`, `channel-resolver.ts`, `custom-ids.ts`, `mapping.ts` | Pure logic: rendering, channel choice, button ids, row mapping |
| `src/discord/commands/` | `/alert` and `/sync` definitions and handlers |
| `src/discord/interactions/buttons.ts` | RSVP and cancel buttons |
| `src/alerts/` | Scheduler (find due → claim → send) and delivery/refresh |
| `src/sync/sync-service.ts` | Cross-server mirroring: inspect, notify, reconcile |
| `src/calendar/` | iCalendar rendering and atomic file export |
| `src/http/server.ts`, `src/metrics.ts` | `/healthz`, `/readyz`, `/metrics` |
| `deploy/` | pm2 config, `setup-pi.sh`, NATS config example |
| `test/` | Unit, PGlite and real-NATS integration tests |

## Design

### 1. Shard ownership (NATS JetStream KV)

Buckets, all prefixed with `CLUSTER_NAME` (default `calendarbot`):

| Bucket | TTL | Contents |
| --- | --- | --- |
| `_shard_leases` | `LEASE_TTL_MS` | `shard.<id>` → instance id |
| `_instances` | `LEASE_TTL_MS` | `<instance id>` → `{shards, startedAt, at}` heartbeat |
| `_identify` | 5.5 s | `bucket.<shard % max_concurrency>` identify slot |
| `_config` | none | `shard_count` |

- **Claim** `create(key)` (fails if held). **Renew** every TTL/3 with
  `update(key, revision)` (fails if someone else wrote). **Release**
  `delete(key, previousSeq)`. **Expire** by bucket TTL when the owner dies.
- **Balancing:** with S shards and n live instances, each instance holds
  ⌊S/n⌋ or ⌈S/n⌉. Claim free shards up to ⌈S/n⌉. If any instance is below
  ⌊S/n⌋, the most loaded instance (ties by id) releases one shard per tick.
- **Self-fencing:** no successful renewal for 80 % of the TTL → drop the shard
  locally before anyone else can claim it.
- **Shard count:** first instance stores it with `create`; everyone else adopts
  the stored value. `SHARD_COUNT=auto` asks Discord. Stored values are validated.
- **Identify throttle:** Discord allows `max_concurrency` IDENTIFYs per 5 s per
  bot across all processes. `NatsIdentifyThrottler` takes a KV slot whose TTL is
  that window; it plugs into discord.js via `ws.buildIdentifyThrottler`.
- On `acquired`: serve the shard's RPC subject, start its sync consumer, start a
  `ShardRunner`. On `released`: the reverse. If the runner cannot start, the
  lease is released.

### 2. State and exactly-once alerts (PostgreSQL)

Tables: `guilds` (name, lead minutes, alert channel override),
`scheduled_events` (mirror of Discord, `sequence` bumps on visible change),
`rsvps`, `alert_deliveries` (PK `(event_id, starts_at)`), `sync_links`,
`sync_mirrors` (PK `(target_guild_id, source_event_id)`).

- **No in-memory timers.** Every `SCHEDULER_INTERVAL_MS` the scheduler asks
  Postgres for events whose alert window is open, that have not started, have
  no live delivery, and whose guild is on a shard this instance owns
  (`(guild_id >> 22) % shard_count`). Restarts, failovers and lead-time changes
  need no rescheduling.
- **Claim before send:** `INSERT … ON CONFLICT (event_id, starts_at) DO UPDATE …
  WHERE failed-with-retries-left OR pending-and-stale RETURNING *`. Only the
  instance that gets a row back sends. 3 attempts, stale after 2 minutes.
  Rescheduling an event changes `starts_at`, so it alerts again.
- Migrations run at boot under a Postgres advisory lock.

### 3. Discord layer

- One `Client` **per shard** (`shards: [id], shardCount`), so shards move between
  instances independently. Intents: `Guilds`, `GuildScheduledEvents` only.
- `EventSync` reconciles a guild fully when its shard connects, then follows
  gateway create/update/delete. Events missing from Discord are marked cancelled.
- Alert channel: `/alert channel` override → system channel → top-most writable
  text channel. Without Embed Links the alert degrades to plain text.
- Alerts are re-rendered when the event changes, is cancelled, or someone
  toggles Interested or presses a button.
- Global slash commands are registered by whoever owns shard 0 (when
  `REGISTER_COMMANDS=true`), which also removes v1's per-guild commands.

### 4. Cross-server sync (`/sync`)

- **Inspect over RPC:** the command runs on the target guild's shard owner and
  asks the *source* guild's shard owner (`<cluster>.shard.N.rpc`,
  `guild.inspect`) whether the bot is there and the user has Manage Events.
  Local shards skip the network. "No responders" / "shard not ready" are retried.
- **Notify over JetStream:** on a source change, the source owner publishes
  `{targetGuildId}` to `<cluster>.sync.shard.<target shard>` in the work-queue
  stream `<cluster>_sync`. Each shard has a durable consumer `sync-shard-N`; a
  new owner resumes it, so notices sent during a failover are not lost.
- **Reconcile (level-triggered):** the target owner computes desired mirrors in
  SQL and diffs against `sync_mirrors`: create (claim the slot first), edit when
  the source `sequence` changed, delete when cancelled or no longer covered.
  Also runs after a shard connects and every 5 minutes.
- **No loops:** mirrors are never sources (excluded via `sync_mirrors` and by
  `creator_id = bot`). A mirror deleted by hand becomes `detached`.

### 5. Observability and shutdown

- pino JSON logs with `instance` and `shard`.
- `/healthz`; `/readyz` (NATS up, Postgres ping, every **leased** shard ready);
  `/metrics` (`calendarbot_alerts_total`, `_shard_lease_events_total`,
  `_interactions_total`, `_shards_owned`, `_cluster_instances`, `_shard_ready`,
  `_gateway_ping_ms`).
- SIGTERM: stop scheduler → close gateway sessions → release leases → flush
  `.ics` writes → drain NATS → close Postgres. Hard exit after 20 s.

## Gotchas (each one cost a bug; do not regress)

1. **discord.js reads `SHARD_COUNT` / `SHARDS` from the environment** when a
   Client uses the default `shardCount` of 1. `SHARD_COUNT=auto` became `NaN`
   and took down the first v2.0.0 production start. `scrubDiscordShardingEnv()`
   must run right after `loadConfig()`, before any Client exists.
2. **`client.destroy()` only works once**, and a login still connecting carries
   on after it. Releasing a shard mid-login left a zombie session.
   `ShardRunner.stop` closes the session on the underlying `client.ws._ws`.
3. **Never reject the identify-throttle wait on your own signal.** @discordjs/ws
   treats that as a failure and reconnects in a tight loop. Only its signal may
   abort the wait.
4. `GuildAvailable` fires for every guild on connect and `ClientReady` follows:
   syncs are coalesced per guild (`wire.ts`).
5. Balancing with `ceil` only starves a newcomer (4 shards / 3 instances →
   2, 2, 0). Keep the floor/ceil logic and its test.
6. Events the bot creates are mirrors and are never synced onward. Tests that
   fake Discord must set `creatorId` to the bot id for created mirrors.
7. Interactions must be acknowledged within 3 s: `deferReply` / `deferUpdate`
   before any REST, NATS or slow DB call.
8. KV bucket TTLs are fixed at creation. All instances must use the same
   `LEASE_TTL_MS`; changing it means deleting the buckets with everything stopped.
9. Changing the shard count: stop all instances, `nats kv del <cluster>_config
   shard_count`, set `SHARD_COUNT`, start again.
10. Work-queue streams reject consumers with overlapping filters: one filter
    subject per shard, nothing broader.
11. NATS micro-service versions must be valid semver.
12. Drizzle: `nullsNotDistinct()` exists on `unique()`, not `uniqueIndex()`.
    `db.execute` returns different shapes per driver; use the query builder so
    the same repos run on postgres.js and PGlite.
13. `/readyz` must compare *leased* shards (coordinator), not started clients.
14. **Bun auto-loads `.env*` files from the working directory.** A local
    `.env.local` may hold the production token. Start manual test instances with
    `env -i … bun run src/main.ts` and an explicit environment.
15. **One token, one cluster.** Never run a second cluster (its own NATS and
    Postgres) with the production token while production runs: separate
    databases share no claims, so alerts duplicate. Use a separate dev
    application. If a token must be shared, set `REGISTER_COMMANDS=false` on the
    non-primary side.

## Configuration

Required: `DISCORD_TOKEN`, `DATABASE_URL`.

| Variable | Default | Notes |
| --- | --- | --- |
| `NATS_URL` | `nats://localhost:4222` | comma-separated list; `tls://` enables TLS |
| `NATS_USER` + `NATS_PASSWORD` / `NATS_TOKEN` / `NATS_CREDS` | — | exactly one method |
| `NATS_TLS_CA` | — | CA bundle; implies TLS |
| `CLUSTER_NAME` | `calendarbot` | prefix for buckets, stream, subjects |
| `INSTANCE_ID` | `<hostname>-<random>` | must be unique per instance |
| `SHARD_COUNT` | `auto` | first instance's value is stored in NATS |
| `LEASE_TTL_MS` | `15000` | ≈ failover time; identical everywhere |
| `DEFAULT_ALERT_LEAD_MINUTES` | `5` | legacy alias `ALERT_LEAD_TIME` |
| `SCHEDULER_INTERVAL_MS` | `10000` | |
| `ICAL_PATH` | `./ical` | `<guild id>.ics` per server |
| `ICAL_EVENT_DURATION_SECONDS` | `1800` | legacy alias `ICAL_EVENT_DURATION` |
| `REGISTER_COMMANDS` | `true` | see Gotcha 15 |
| `HTTP_PORT` / `HTTP_HOST` | `8080` / `0.0.0.0` | use `127.0.0.1` outside containers |
| `MIGRATIONS_DIR` | `./drizzle` | |
| `LOG_LEVEL` | `info` | |

## Testing

- `test/units.test.ts`: pure logic (rendering, channel choice, ids, iCal, config,
  the `SHARD_COUNT` regression).
- `test/db.test.ts`, `scheduler.test.ts`, `sync.test.ts`: **PGlite** (in-process
  Postgres) with the real migrations. `sync.test.ts` uses a fake guild that
  records create/edit/delete.
- `test/cluster.test.ts`, `cross-shard.test.ts`, `nats-auth.test.ts`: a real
  throwaway `nats-server` per file (`test/helpers/nats.ts`), including one with
  an accounts config.
- Two fixture guild ids land on different shards when `shardCount = 2`:
  `1030185189265133677` (shard 0) and `1030185189269328000` (shard 1).
- CI (`.github/workflows/ci.yml`) installs nats-server 2.15.3, runs typecheck,
  tests, the bundle, validates `docker-compose.yml`, and builds the image for
  amd64 + arm64. `v*` tags push to GHCR and create a GitHub Release.

Manual end-to-end runs (no Docker needed):

```bash
# Postgres: native, throwaway (PG 18's initdb has no -q)
initdb -D /tmp/x/pg -U calendarbot --auth=trust
pg_ctl -D /tmp/x/pg -o "-p 55432 -k /tmp/x -c listen_addresses=127.0.0.1" -w start
createdb -h 127.0.0.1 -p 55432 -U calendarbot calendarbot
# or: node_modules/.bin/pglite-server --db=memory:// --port=15432 -m 10

nats-server -js -a 127.0.0.1 -p 4222 -m 8222 -sd /tmp/x/js

env -i PATH=$PATH HOME=$HOME DISCORD_TOKEN=<dev token> \
  DATABASE_URL=postgres://calendarbot@127.0.0.1:55432/calendarbot \
  NATS_URL=nats://127.0.0.1:4222 SHARD_COUNT=4 HTTP_PORT=18081 INSTANCE_ID=inst-a \
  bun run src/main.ts
```

Start a second instance with another `INSTANCE_ID` and `HTTP_PORT` to watch
rebalancing; `kill -9` one to watch failover. Inspect with `nats kv ls`,
`nats kv watch <cluster>_shard_leases`, `nats micro ls`,
`nats consumer ls <cluster>_sync`, `psql`. Pick `SHARD_COUNT` so the test guilds
land on different shards.

Always rehearse the production configuration (bundle, `SHARD_COUNT=auto`, NATS
with the accounts config) before a production deploy. Test with a separate dev
Discord application.

## Working agreements

- Changes go on a branch and a pull request. **The repository owner merges**;
  do not merge into `main` or push to it directly.
- Privileged commands on hosts (`sudo`, systemd units, package installs) are run
  by the owner. Provide a reviewable script instead (see `deploy/setup-pi.sh`).
- Keep secrets out of the repo, logs, commit messages and command lines. Send
  them over stdin and store them in mode-600 `.env` files.
- After editing `src/db/schema.ts`, run `bun run db:generate` and commit the SQL.
  Migrations must be backward compatible (expand, then contract in a later
  release), because old and new instances run side by side during a rolling
  deploy.
- New behaviour needs a test. Bugs found live get a regression test.

## Rebuilding it from scratch

The order the project was built in; each step was verified before the next.

1. **Scaffold:** Bun + TypeScript strict, `discord.js`, `ical-generator`, bundle
   to a single ESM file for Node.
2. **Config and logging:** zod schema over env, pino JSON logger.
3. **Schema and repositories:** Drizzle tables, `drizzle-kit generate`, repos
   with the due-alert query and the claim statement. Test on PGlite, including
   concurrent claimers.
4. **KV lease spike:** prove `create` / revision-checked `update` / TTL expiry /
   `delete` against a real nats-server before designing on top of them.
5. **ShardCoordinator:** leases, presence, floor/ceil balancing, self-fencing.
   Test: even split, third instance joins, crash failover, stolen lease.
6. **Identify throttler and shard-count agreement.**
7. **Discord runtime:** `ShardRunner` (one Client per shard), `ShardManager`,
   `wire.ts`, `EventSync`, mapping.
8. **Alerts:** rendering, channel resolver, `AlertService`, `AlertScheduler`.
9. **Commands and buttons:** `/alert`, RSVP, creator cancel, legacy button ids.
10. **Calendar export:** pure `buildCalendar`, debounced atomic writer.
11. **HTTP and metrics, NATS status micro-service, graceful shutdown.**
12. **End-to-end:** two instances, real Discord, kill one, check failover.
13. **Cross-shard sync:** `ShardRpc`, `SyncFeed`, `SyncRepository`,
    `SyncService`, `/sync`. Test routing, durable-consumer failover, reconcile.
14. **Security:** NATS auth options and TLS, dedicated NATS account,
    `HTTP_HOST`, auth and isolation tests.
15. **Packaging:** multi-stage Dockerfile (Bun build on `$BUILDPLATFORM`,
    `node:24-alpine` runtime), compose stack, CI, multi-arch release.
16. **Host provisioning:** `deploy/setup-pi.sh`, pm2 config.

## Deploying to a single host (current production shape)

```bash
# once, on the host (owner runs it):
sudo bash deploy/setup-pi.sh          # Postgres + NATS, secrets into <bot dir>/.env

# every release, from the dev machine:
bun run build
scp -r release/main.mjs release/drizzle <host>:calendarbot-v2/
scp deploy/ecosystem.config.cjs <host>:calendarbot-v2/
# <bot dir>/.env also needs: DISCORD_TOKEN, INSTANCE_ID, HTTP_HOST=127.0.0.1
ssh <host> 'cd calendarbot-v2 && pm2 restart calendarbot-v2 --update-env'
ssh <host> 'curl -s localhost:8080/readyz'   # expect owned == ready, non-empty
ssh <host> 'pm2 save'                        # so the right app starts at boot
```

A deploy script should poll `/readyz` and roll back automatically if no leased
shard becomes ready within ~45 s. Releasing: merge the PR, `git tag -a vX.Y.Z`,
push the tag; CI publishes `ghcr.io/<owner>/calendarbot:X.Y.Z` (amd64 + arm64).

## Running instances on several machines (e.g. Raspberry Pi + cloud)

The rule: **every instance must reach the same NATS and the same PostgreSQL,
and share one `DISCORD_TOKEN`, `CLUSTER_NAME`, `LEASE_TTL_MS`.** Instances hold
no state of their own, so "adding a machine" is only a networking and
credentials problem.

### Topologies

| Option | NATS and Postgres live | Pi reaches them by | Notes |
| --- | --- | --- | --- |
| **A. Cloud hub (recommended)** | on a cloud VM, or managed Postgres | outbound TLS | No inbound ports at home; the Pi's SD card and home uplink stop being the single point of failure |
| **B. Private mesh** | either side | WireGuard / Tailscale | Services bind to the tunnel address only; simplest to secure; keep NATS auth anyway |
| **C. Pi hub** | on the Pi | cloud instance connects in | Needs port forwarding or a tunnel and a stable address; weakest choice |

### Migration from the single-Pi setup to option A

1. **Cloud Postgres:** managed service, or a VM with `listen_addresses`,
   `hostssl … scram-sha-256` in `pg_hba.conf`, and a firewall. Move the data:
   `pg_dump` on the Pi, restore in the cloud. Use
   `DATABASE_URL=postgres://…?sslmode=require` (prefer `verify-full`).
2. **Cloud NATS:** `deploy/nats-server.conf.example` with `listen: 0.0.0.0:4222`,
   the `tls {}` block (public certificate, or a private CA handed to clients via
   `NATS_TLS_CA`), and the `CALENDARBOT` account. Keep `http:` on loopback. Open
   only 4222. NATS state needs no migration: leases are ephemeral, `shard_count`
   is re-created, and the sync queue is healed by the periodic reconcile.
3. **Repoint the Pi:** set `NATS_URL=tls://nats.example.com:4222`, the NATS
   credentials and the new `DATABASE_URL`; restart; check `/readyz`. Then stop
   the Pi's local Postgres and NATS.
4. **Start the cloud instance** with the same token and URLs and its own
   `INSTANCE_ID`:
   ```bash
   docker run -d --name calendarbot --restart unless-stopped \
     -e DISCORD_TOKEN -e DATABASE_URL -e NATS_URL=tls://nats.example.com:4222 \
     -e NATS_USER -e NATS_PASSWORD -e INSTANCE_ID=cloud-1 \
     -v calendarbot-data:/data ghcr.io/<owner>/calendarbot:2.0.1
   ```
5. **Check:** `nats micro ls` shows both instances; `nats req calendarbot.cluster ''`
   shows the shard map; stop one and watch the other take its shards.

### What to expect and decide

- **One shard = active/standby.** With `shard_count = 1`, one instance serves
  and the other waits (failover ≤ `LEASE_TTL_MS`). To share load, raise the
  shard count (Gotcha 9); Discord only *requires* sharding at 2,500 guilds.
- **WAN latency:** raise `LEASE_TTL_MS` to 20–30 s if renewals over the internet
  are flaky; a flapping link causes self-fencing and reconnects.
- **Clocks:** run NTP everywhere. The scheduler uses the instance clock for
  "now"; skew shifts alert times (duplicates are still prevented by claims).
- **`.ics` files are local** to whichever instance owns the guild's shard. With
  several hosts, either share `ICAL_PATH` (object storage, network volume) or
  build the HTTP feed service that renders from Postgres (see Backlog).
- **Rolling deploys:** restart one instance at a time; SIGTERM hands shards over
  in ~2 s. Keep migrations backward compatible.
- **Commands:** leave `REGISTER_COMMANDS=true` everywhere; only the shard-0
  owner registers, and it is idempotent.
- **Health endpoints:** keep `HTTP_HOST=127.0.0.1` on hosts and scrape through
  the tunnel or a local agent.

### Code changes needed for a highly available NATS

A single NATS server is itself a single point of failure. A 3-node cluster with
replicated JetStream fixes that, but the code creates buckets and the stream
with the default replica count of 1. To support it:

- add `NATS_REPLICAS` (1 or 3) to `config.ts`;
- pass `replicas` to `kvm.create(...)` in `openBuckets` and `num_replicas` to
  the stream config in `SyncFeed.open`;
- list all servers in `NATS_URL` (already supported, comma-separated).

A leaf node on the Pi is *not* a substitute: leases live in the hub's
JetStream, so a Pi cut off from the hub fences itself either way.

## Authentication roadmap

Today: one NATS user and password inside a dedicated `CALENDARBOT` account, one
Postgres role with a random password, everything on localhost, no TLS.

**Before a second machine joins**

1. TLS on NATS and Postgres (above).
2. **Per-host NATS users** in the account, with bcrypt hashes
   (`nats server passwd`) instead of plaintext in the server config, so one
   host can be revoked without touching the other:
   ```
   users: [ { user: pi,    password: "$2a$11$…" },
            { user: cloud, password: "$2a$11$…" } ]
   ```

**Next**

3. **NKey / JWT credentials.** Replace passwords with decentralized auth: an
   operator and account created with `nsc`, one user per instance, each with a
   `.creds` file. The server holds only public keys; users can expire and be
   revoked. The bot already supports this: `NATS_CREDS=/path/instance.creds`.
   Sketch of the setup (not yet run for this project; check flags with
   `nsc <command> --help`):
   ```bash
   nsc add operator calendarbot-op && nsc add account CALENDARBOT
   nsc edit account CALENDARBOT --js-mem-storage 16M --js-disk-storage 512M
   nsc add user --account CALENDARBOT pi && nsc add user --account CALENDARBOT cloud
   nsc generate config --mem-resolver --config-file resolver.conf   # include in nats-server.conf
   nsc generate creds --account CALENDARBOT --name pi > pi.creds
   ```
4. **Subject permissions per user**, so a leaked instance credential cannot
   delete streams or impersonate other shards, for example denying
   `$JS.API.STREAM.DELETE.>` and `$JS.API.STREAM.PURGE.>`. Run the whole test
   suite against the restricted user (extend `test/nats-auth.test.ts`):
   JetStream uses many internal subjects and a missing one fails at runtime.
5. **Mutual TLS** for NATS (`tls { verify: true }`). Needs new options
   `NATS_TLS_CERT` / `NATS_TLS_KEY` mapped to nats.js `tls.certFile` /
   `tls.keyFile` in `natsConnectionOptions`.
6. **Split Postgres privileges, per-host roles:** one migration role that owns
   the schema, and a runtime login role per host (`calendarbot_pi`,
   `calendarbot_cloud`) with DML only, so a host can be revoked and connections
   are attributable (`pg_stat_activity` already shows `calendarbot:<instance>`).
   Needs a `MIGRATION_DATABASE_URL` used by `database.migrate()`; today every
   instance migrates at boot with its own role, so that role must own the schema.
7. **Secrets management:** Discord token and credentials from a secret manager
   in the cloud and `systemd-creds` / `LoadCredential=` on the Pi instead of
   `.env` files; document a rotation procedure (token reset → update every
   instance → rolling restart).
8. If the health endpoints ever leave loopback, put a bearer token or a reverse
   proxy with auth in front of them.

Cross-shard RPC (`guild.inspect`) reveals membership and permissions. It is
protected only by NATS account membership, which is why steps 2–4 matter once
credentials exist on more than one machine.

## Backlog

- `NATS_REPLICAS` for clustered JetStream (above).
- HTTP `.ics` feed service rendered from Postgres (removes the local-file limit).
- `/alert test` to post a sample alert into the configured channel.
- Use the database clock for "now" in the scheduler.
- Publish deploy/rollback as a script instead of a manual sequence.
- Live-untested paths: mirror edit propagation and the *Going* button (covered
  by automated tests only).
