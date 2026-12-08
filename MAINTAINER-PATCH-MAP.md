# Devvit 0.15.x Maintainer Patch Map

- **Evidence cutoff:** 2026-12-08 UTC
- **Verified against:** `devvit@0.15.6` and `devvit@0.15.7` (npm package diff confirmed `@devvit/redis`, `@devvit/test`, `@devvit/build-pack`, `@devvit/realtime`, and `@devvit/web` are byte-identical; `AssetUploader.transformHTML()` and `web-view-scripts` line 89 are unchanged in `0.15.7`).
- **Severity alignment:** Strictly aligned to [`MAINTAINER-TRIAGE-BRIEF.md`](MAINTAINER-TRIAGE-BRIEF.md) (**4 P0s max**, followed by P1 items and Appendix).
- **Upstream PRs & issue filed on `reddit/devvit`:**
  - PR [`reddit/devvit#308`](https://github.com/reddit/devvit/pull/308) — `fix(build-pack): cancel removed devvit.json cron tasks on upgrade` (**53/53 Vitest, `tsc --noEmit`, live before/after verified on `r/breaklab_probe_dev`**)
  - PR [`reddit/devvit#305`](https://github.com/reddit/devvit/pull/305) — `fix(cli): preserve copyPaste flag when storing and revoking copy-paste tokens` (**11/11 Vitest, `tsc --noEmit`**)
  - PR [`reddit/devvit#306`](https://github.com/reddit/devvit/pull/306) — `fix(realtime): match channel suffix on colon boundary without mutating event` (**8/8 Vitest, `tsc --noEmit`**)
  - PR [`reddit/devvit#309`](https://github.com/reddit/devvit/pull/309) — `fix(cli): preserve DOCTYPE when transforming HTML assets` (**19/19 Vitest, live `devvit.net` `BackCompat` Quirks Mode verified on `r/vineswingg_dev`**)
  - PR [`reddit/devvit#310`](https://github.com/reddit/devvit/pull/310) — `fix(web-view-scripts): guard empty post.author in contextFromRequestContext` (**52/52 Vitest, `tsc --noEmit`**)
  - PR [`reddit/devvit#311`](https://github.com/reddit/devvit/pull/311) — `fix(build-pack): resolve server sourceMappingURL relative to server.dir` (**29/29 Vitest, `tsc --noEmit`**)
  - Issue [`reddit/devvit#307`](https://github.com/reddit/devvit/issues/307) — `redis.expireTime() returns relative TTL seconds on live host instead of Unix timestamp seconds`

---

## P0 — Production Correctness, Auth & Data-Integrity Defects (4 P0s)

### P0-1. `blocks.template.ts` & `dependency-spec-util.ts` Cron-Orphan Bug (PR `#308`)
- **Upstream files:** `packages/build-pack/src/esbuild/templatizer/blocks.template.ts:328-345` (`blocks.template.js:234-256`) and `packages/build-pack/src/esbuild/dependency-spec-util.ts:178-185`.
- **Root cause:** `configureScheduler()` already has an early-return branch (`if (jobsToCancel.length === 0 && Object.keys(cronTasks).length === 0) return;`), showing `AppUpgrade` was intended to cancel removed `DEVVIT_JSON` crons. However, `Devvit.addTrigger` is gated by `if (Object.keys(cronTasks).length > 0)`, making that branch unreachable, and `dependency-spec-util.ts:180` only provides `OnAppUpgradeDefinition` when a task still has `cron`.
- **Live proof (`r/breaklab_probe_dev`):**
  - Unpatched Cycle 3 (`v0.0.21 -> v0.0.22`, cron removed while keeping task endpoint): **3 consecutive minute ticks** (`13:17:16Z`, `13:18:16Z`, `13:19:16Z`) returning 404 `[ERROR]` until manual cleanup.
  - Unpatched Cycle 4 (`v0.0.24 -> v0.0.25`): **2 consecutive minute ticks** (`13:22:16Z`, `13:23:16Z`) until manual cleanup.
  - Full `scheduler` block removal: job persists silently in `scheduler.listJobs()`.
  - Built-in vs. user `AppUpgrade` ordering race: `jobsAtT0: []` -> `jobsAtT400: [job]` across runs.
- **Verified fix (PR [`#308`](https://github.com/reddit/devvit/pull/308)):** Always register the cleanup trigger (`['AppInstall', 'AppUpgrade']` when crons exist, `['AppUpgrade']` when all cron fields are removed) and provide `OnAppUpgradeDefinition` whenever `config.scheduler` is present. Equivalent patch verified live (`v0.0.27 -> v0.0.28`): `jobsAtT1200` dropped to `[]` with `0` orphan hits. Unit suite: **53/53 Vitest** + `tsc --noEmit`.

### P0-2. `devvit login --copy-paste` writes `"copyPaste": false`, breaking OAuth refresh after ~1h (PR `#305`)
- **Upstream file:** `packages/cli/src/lib/auth/NodeFSAuthenticationPlugin.ts:76, 106` (`dist/lib/auth/NodeFSAuthenticationPlugin.js:64, 91`).
- **Root cause:** `loginViaCopyPaste()` calls `this.authTokenStore.writeFSToken(token)` without passing `true`, writing `"copyPaste": false` to `~/.devvit/token`. Refresh then sends the copy-paste refresh token with `devvitOAuthClientHeaders` instead of `copyPasteClientHeaders`, returning `HTTP 400`. `Logout()` (`:76`) also omits `tokenInfo.copyPaste`.
- **Verified fix (PR [`#305`](https://github.com/reddit/devvit/pull/305)):** Pass `true` to `writeFSToken(token, true)` in `loginViaCopyPaste()` and `tokenInfo.copyPaste` to `#revokeToken()` in `Logout()`. Unit suite: **11/11 Vitest** + `tsc --noEmit`.

### P0-3. Live Redis `expireTime()` unit contradiction (Issue `#307`) & `set(missing, { xx: true })` bug
- **Upstream files:** `@devvit/redis/types/redis.d.ts:273-276`, `@devvit/redis/test/mocks/RedisMock.js:410-416`, `@devvit/redis/RedisClient.js:326-327`, Platform Redis plugin (`ExpireTime`, `Set`).
- **Root cause & live proof (`r/breaklab_probe_dev`, 2/2 runs):**
  - `redis.d.ts:273` and `RedisMock.js:412` return **absolute Unix timestamps in seconds (`>1.7e9`)**, whereas live Reddit returns **relative TTL in seconds (`60`, `1`, `-1`, `-2`)** — filed as Issue [`#307`](https://github.com/reddit/devvit/issues/307).
  - Live `redis.set(missingKey, v, { xx: true })` returns `"OK"` and **creates** the missing key (`RedisMock` returns `""`). Passing `{ nx: true, xx: true }` strips both flags in `RedisClient.js:326-327` and overwrites live.
- **Candidate fix:** Align host `ExpireTime` RPC with `EXPIRETIME` (or update `redis.d.ts` + `RedisMock` to relative TTL if intentional); honor `XX` on host `Set` RPC; throw synchronously in `RedisClient.set` when both `nx` and `xx` are `true`.

### P0-4. `@devvit/test` request-context blind spot & `RedisMock` `WATCH` no-op
- **Upstream files:** `@devvit/test/server/vitest/devvitTest.js:96-141`, `@devvit/redis/test/mocks/RedisMock.js:320-348, 606-615`.
- **Root cause:** `createDevvitTest()` freezes `Context(headers)` at line 141 using only `{ username, userId, subredditName, subredditId }` with no `postId`, `commentId`, `postData`, or raw `headers`, defaults `config.userId ?? 't2_testuser'` (blocking logged-out tests), and aliases `Header.AppUser` to `userId`. Separately, `RedisMock.Exec()` (`337-348`) never checks `tx.watchedKeys`, returning `["OK"]` and overwriting while live Reddit throws `2 UNKNOWN: redis: transaction failed`.
- **Verified candidate fixes:** Merge `{ postId, commentId, postData, loggedOut, loid, appUserId, headers }` before `Context(headers)`, and add a per-key version map in `RedisMock` so `Exec()` aborts on concurrent modification.

---

## P1 — High-Leverage SDK, Packaging, Build & Docs Fixes

### P1-1. `AssetUploader.transformHTML()` strips `<!DOCTYPE html>` -> Live Quirks Mode (PR `#309`)
- **Upstream file:** `packages/cli/src/util/AssetUploader.ts:667` (unchanged in `0.15.7`).
- **Root cause:** `transformHTML()` returns `dom.window.document.documentElement.outerHTML`, dropping `<!DOCTYPE html>` on every HTML asset where `skipWebViewScriptInjection` is false.
- **Live proof (Dec 8, 2026):** Vineswing's source HTML begins with `<!doctype html>`, yet live Reddit CDN assets (`https://vineswingg-l4l3uo-0-4-10-webview.devvit.net/splash.html` and `game.html`) begin with `<html lang="en">` and evaluate `document.compatMode === "BackCompat"` (`document.doctype === null`) in Chromium.
- **Verified fix (PR [`#309`](https://github.com/reddit/devvit/pull/309)):** Return `dom.serialize()`. Unit suite: **19/19 Vitest**.

### P1-2. Server Source Maps Dropped (PR `#311`) & Empty `post.author` Bootstrap Crash (PR `#310`)
- **`ESBuildPack.ts:507-508` (PR [`#311`](https://github.com/reddit/devvit/pull/311)):** `newServerBundle()` resolves `//# sourceMappingURL=index.cjs.map` against project root instead of `path.dirname(serverEntryPath)` (`dist/server/`), silently dropping server source maps. Fixed and verified (**29/29 Vitest**).
- **`devvit-global.ts:132` (PR [`#310`](https://github.com/reddit/devvit/pull/310)):** `reqCtx.post ? T2(reqCtx.post.author) : undefined` throws uncaught (`Expected account id to start with t2_, got `) if a signed `RequestContext` carries an empty or missing `post.author` (the type's JSDoc only promises an author ID for active accounts; reproduced with a synthetic signed context on shipped `0.15.6`, line unchanged in `0.15.7`). Fix: `reqCtx.post?.author ? T2(reqCtx.post.author) : undefined` (**52/52 Vitest**).

### P1-3. `connectRealtime` Suffix Misrouting & Hyphen Contradiction (PR `#306`)
- **Upstream file:** `packages/realtime/src/client/realtime.ts:50, 135-140`.
- **Root cause:** `event?.channel.endsWith(this.opts.channel)` matches raw substring suffixes (`room` captures `useChannel:lobby_room`), and `event.channel = this.opts.channel` mutates the shared `MessageEvent` in place so a sibling `lobby_room` listener never fires. Separately, `/[^a-zA-Z0-9_]/` rejects 4 hyphenated channel names used in live docs (`my-channel`, `game-updates`, `user-updates`, `live-chat`) even though server `realtime.send('my-channel')` succeeds live.
- **Verified fix (PR [`#306`](https://github.com/reddit/devvit/pull/306)):** Match `channel === this.opts.channel || channel.endsWith(':' + this.opts.channel)` without mutating `event.channel` (**8/8 Vitest**).

### P1-4. Redis `global.watch()`, Compression, `zRange` Cap & Docs `deductBalance`
- **`RedisClient.ts:380-393` (`RedisClient.js:281-283`):** `redis.global.watch()` omits `scope` on `WatchRequest` and `TxClient`, silently executing transactions in `INSTALLATION` scope live even when `redis.global.set()` rejects with `9 FAILED_PRECONDITION` (observed in 1 live run `v0.0.34`). Reject `watch()` on `redis.global` until `scope` is propagated.
- **`redisCompression.js:123-125, 195-197`:** `hScan()` delegates without decompressing `fieldValues[i].value` (leaks `__gz:b64__:...` live); `watch()` returns unwrapped `TxClient`.
- **`RedisClient.js:70-71, 171, 368-382`:** `zRange(..., { by: 'score' })` caps 1,050 -> 1,000 live; `TxClient.exec()` wraps `zRange` in `{ members }`.
- **Live Redis docs (re-verified Dec 8):** Update `deductBalance` to read via `await redis.get(key)` after `watch()` (instead of `await txn.get(key)`, which fails `tsc` and parses `NaN`) and catch transaction conflict throws instead of checking `res !== null`; reconcile `20` vs `30` concurrent transaction limits.

### P1-5. CLI Supply-Chain Advisories & `0.15.7` Client Asset Manifest Gap
- **Upstream files:** `@devvit/cli/package.json`, `@devvit/cli/dist/commands/init.js:27, 392`, `@devvit/shared-types/BundleSize.js`, `@devvit/start/vite/index.js:188-189`, `@devvit/cli/dist/util/AssetUploader.js:65`.
- **Verified fixes:** Overriding 4 transitive packages (`inquirer@9.3.8`, `isomorphic-git@1.45.1`, `ws@8.23.1`, `glob@15.0.0`) cleared all `npm audit` vulnerabilities (still 4 HIGH / 31 total on fresh `devvit@0.15.7` as of Dec 8) to **0 total**. Extend `0.15.7`'s server-only 32 MiB check (`BundleSize.js`) to include a client webroot asset manifest and `--dry-run` flag, and exclude `.js.map` from default production uploads (`12.02 MB` vs `1.30 MB` in default Phaser builds).

### P1-6. Broken `@devvit/test` Mocks Across All 9 Services (12/12 Vitest)
| Mock File:Lines | Defect | Minimal Fix |
|---|---|---|
| `@devvit/test/server/vitest/devvitTest.js:122-126` & `SubredditMock.js:174` | `addSubreddit` omits `name`, producing `url: "https://www.reddit.com/r/undefined/"` | Pass `name: subredditName` or default `url: \`/r/${data.name ?? data.displayName}/\`` |
| `@devvit/reddit/mocks/LinksAndCommentsMock.js:205-208` | `Comment()` throws copy-pasted `"Users.Friend is not implemented"` | Fix error message and implement basic in-memory comment creation |
| `@devvit/reddit/mocks/LinksAndCommentsMock.js:213-218, 374, 458` | `addPost` sets `name: post.title`; `SubmitCustomPost`/`EditCustomPost` accept 50 KB `postData` | Set `name: fullId`; enforce live 2,000B envelope limit |
| `@devvit/reddit/mocks/UserMock.js:7, 15` | Case-sensitive `Map.get(username)` | Normalize keys via `.toLowerCase()` |
| `@devvit/realtime/server/mocks/RealtimeMock.js:32, 39, 119` | Drops channels after `channels[0]`; duplicate `Subscribe` double-counts; `reset()` leaks `_subjects` | Loop all `request.channels`, deduplicate listener, clear & complete `_subjects` in `reset()` |
| `@devvit/settings/mocks/SettingsMock.js:6-12` | Hardcodes empty `installationSettings` / `instanceSettings` | Allow seeding both `appSettings` and `installationSettings` |
| `@devvit/scheduler/mocks/SchedulerMock.js:9-13` | Accepts `"not a cron"` without validation | Validate cron syntax on `Schedule()` |
| `@devvit/notifications/mocks/NotificationsMock.js:13, 137` | `OptInCurrentUser` succeeds with no user metadata; badge never expires | Reject when `userId` missing; enforce `expiresAt` |
| `@devvit/analytics/server/reddit/mocks/TelemetryMock.js:12-48` | Always returns `VALID` & allows `JourneyProgress` after `EndJourney` | Track `ended` flag and support configurable receipt modes |
| `@devvit/media/test/mocks/MediaMock.js:5-20` & `HTTPMock.js:1-15` | `MediaMock` accepts HTML URLs; `HTTPMock` throws unconditionally | Validate URL/MIME in `MediaMock`; allow stubbing rules in `HTTPMock` |

### P1-7. Server, SDK & Dec 7 `0.15.7` Docs Cluster
| Target | Root Cause | Minimal Fix |
|---|---|---|
| `developers.reddit.com/docs/changelog` (`0.15.7`) | Links `Redis storage metrics` to `/docs/guides/best-practices/redis-storage-metrics` (**404**) | Update link to `/docs/capabilities/analytics/redis-storage-metrics` |
| `docs/guides/best-practices/game-score-comments` (Dec 7) | All 3 TypeScript snippets type `postId: string` / `pinnedCommentId: string`, failing `tsc --strict` (`TS2322`) | Type IDs as `T3` / `T1` (imported from `@devvit/web/shared` or `@devvit/reddit`) |
| `@devvit/settings/SettingsClient.js:58-59` | `Boolean(value.stringValue)` turns `"false"` and `"0"` into `true` live | Parse `value.stringValue.trim().toLowerCase() === 'true'` |
| `@devvit/cache/PromiseCache.js:31, 77, 106` | `ttl` is in seconds (5s floor), while JSDoc passes `24 * 60 * 60 * 1000` (1,000-day TTL) | Fix JSDoc to `24 * 60 * 60` (`86400`) |
| `@devvit/build-pack/esbuild/templatizer/fetch-webbit.js:49` | Rejects chunked Node `http.createServer` responses missing `Content-Length` (live A/B verified) | Accept standard HTTP/1.1 chunked responses |
| `@devvit/server/create-server.js:22-27` | Uncaught `Context(req.headers)` error hangs sockets on missing `devvit-subreddit` | Wrap in `try/catch` and return HTTP `400`/`500` |
| `@devvit/notifications/NotificationsClient.js:61-63` | `listOptedInUsers()` crashes live on no args | Default `options = {}` |
| `@devvit/analytics` (`router.js:1,127`, `telemetry.js:17,111-153`, `TelemetryClient.js:20-37`) | Hard Express dependency; 100ms start timeout drops `endJourney()`; `appReady()` logs server uptime; misleading `JOURNEY_RECEIPT_DENIED_PLAYTEST` enum | Export Fetch/Hono handler, await pending start properly, accept client startup time, add dry-run schema check |
| `AppTriggersConfig` (`config-file.v1.d.ts:112-133`) | No account-deletion trigger despite Devvit Rules deletion requirement | Add trigger or document exact deletion pattern |
| Docs CI & CLI UX | Testing Guide `{ redis }`, Forms `{ form, data }`, README Node 22 / missing `type-check`, `devvit view --json` stdout warning, `devvit logs --json` missing `requestId`/`appVersion` | Contract-test snippets + links in CI; add `requestId`/`appVersion` to JSON logs and pending-domain warning on upload |

---

## Appendix — Additional Verified Edge Cases (Kept Out of Survey)

- `@devvit/shared-types/src/fetch-domains.ts:22-50`: `normalizeDomains()` runs `TOP_LEVEL_DOMAIN_REGEX` before URL parsing (rejects `https://api.example.com/`, accepts `http://localhost/foo.com` -> `['localhost']`).
- `@devvit/server/src/context.ts:49-62`: `context` Proxy omits `has` trap (`'subredditId' in context === false`, `Object.hasOwn(context, 'doesNotExist') === true` live).
- `@devvit/reddit/src/models/{Flair,Subreddit,WikiPage,Comment,User}.ts`: `FlairTemplate.delete()` swaps `(id, subredditName)`; `Subreddit.aboutLocation()` spreads `...options` after `...fetchOptions`; `inviteModerator()` passes `permissions ?? []`; `WikiPageRevision` omits `* 1000`; `getCommentsByUser`/`getOverview`/`getPostsByUser` drop `sort`/`timeframe`.
- `@devvit/cli/src/{util/commands/DevvitCommand,util/project,commands/playtest,util/AssetUploader}.ts`: `inferAppNameAndVersion` keeps leading `@` (`devvit view @0.0.33` crashes); `validateConfig` checks paths against `process.cwd()` (`cd src && devvit view` fails); `playtest.ts:615` appends `'..'` to `server.dir`; `AssetUploader.ts:246-261` missing `else` rejects 20–40 MB `.gif`s.
- `@devvit/client` & `@devvit/payments`: `web-view-mode.js:88` click-only check throws `"Untrusted event"` on trusted `<canvas>` `pointerup` (stub Chromium); `run-as-user.js:53-55` never populates `grantedScopes` (redundant effect round-trip; real host modal UI unverified); `payments.purchase(string[])` contradicts server `Multi-product orders not supported`.
