# Explicit Exclusions, Retractions & Evidence Boundaries

Honest platform feedback separates real Devvit defects from documented platform behavior, browser/OS quirks, harness limitations, and app-owned decisions. During self-audit and source verification, every claim that did not hold up against shipped code or raw logs was retracted or narrowed below.

## Retracted or Narrowed Claims

| Earlier Observation | Action Taken | Why |
|---|---|---|
| `Comment.getComments({ depth: 2 })` "off-by-one bug" (`Comment.js:735`) | **Retracted** | Live output showed `depth: 1` = 1 level, `depth: 2` = 2 levels, `depth: 3` = 3 levels — consistent "number of levels" semantics matching Reddit's API. Removed. |
| HTTP allowlist (`example.org` denied while undeclared `example.com` returns 200) framed as contradiction | **Reframed** | Live docs place `example.com` on the global allowlist and require admin approval for custom domains. Narrowed strictly to: `devvit upload` emits no pending-approval warning. |
| Journeys `JOURNEY_RECEIPT_DENIED_PLAYTEST` on unpublished upload framed as broken gate | **Reframed** | Live docs document that events emit only for approved/allowlisted apps. Narrowed strictly to: misleading `PLAYTEST` enum name on normal `devvit upload` + `install`, plus Express lock-in, 100ms drop, and no dry-run validator. |
| Redis "5 MB string limit contradicted by `5,000,000B` failure" | **Reframed** | Live docs specify a **5 MB request size limit**, so a `5,000,000B` value + gRPC envelope exceeding 5 MB is expected (`4.75 MiB` passes). Narrowed to: document the ~4.75 MiB safe value budget. |
| `TxClient.get()` returning `this` framed as an SDK runtime bug | **Reframed** | `RedisClient.d.ts` intentionally types `TxClient` methods as `Promise<this>` (queue semantics). Reframed around the actual bug: the live Redis guide's `deductBalance` snippet breaks (`TS2345` / `NaN`). |
| `requestExpandedMode` "breaks Phaser/Canvas/Three.js touch games" | **Reframed + control added** | Adding a `<canvas>` `click` control showed `click` succeeds while trusted `pointerup` throws `"Untrusted event"`. Moved to Appendix (stub-only). |
| `devvit.v1.min.js` `Bearer undefined` & `token.js` 60s throw | **Narrowed to Appendix** | Only reproduced in a stub iframe's `no-token` state; real Reddit injects a token. |
| `web-view-mode.js:98` JWT in `?token=` query string | **Retracted** | Navigations cannot carry HTTP headers, so `?token=` is expected for `/api/` entrypoints. Removed. |
| `canRunAsUser` "re-prompts consent UI every time" | **Reframed** | `run-as-user.js:53-54` never populates `grantedScopes`, but a stub parent only proves a redundant effect round-trip — real Reddit host modal UI is unverified. Moved to Appendix. |
| `connectRealtime` `.endsWith` framed as security leak | **Reframed** | Misrouting occurs strictly between sibling listeners inside the **same client** — a real functional bug, not a cross-user security leak. |
| Sourcemaps "9.25x player bloat" and "public CDN exposure" | **Reframed** | Players do not download `.map` files and public CDN reachability was not tested. Narrowed strictly to: uploaded by default (`10.72 MB` delta in Phaser, burning asset quota) with no `--dry-run` manifest, and skipped by `0.15.7`'s server-only 32 MiB check. |
| 50 sequential `watch()` handles contradicting 20/30 concurrency docs | **Replaced with cross-request probe** | Single-request sequential `watch()` does not test cross-request concurrency. Replaced with `N=30`/`40` parallel workers plus `N=35` distinct-key and `N=30` no-sleep controls. |
| `PaymentsClient.getOrders()` no-arg crash | **Retracted** | `PaymentsClient.d.ts:19` declares `filters` as required (out-of-contract usage). Removed. |
| Counting `0.15.6` and `0.15.7-next` as two separate repros | **Corrected** | Confirmed 0 JS diff across checked `@devvit/*` packages — treated as one codebase verification. |

## Excluded from Devvit Criticism & Scope Boundaries

| Observation | Actual Ownership / Boundary | Why Excluded / Disclosed |
|---|---|---|
| Live `devvit.net` Quirks Mode vs. other client WebView checks | **Split boundary** | Live `devvit.net` HTML bytes (`hasDoctype: false`) and Chromium `BackCompat` were verified directly against live `r/vineswingg_dev` (`vineswingg-l4l3uo-0-4-10-webview.devvit.net/splash.html` & `game.html`) on Dec 8, 2026. Other client WebView bridge checks (`PR #310`, `connectRealtime`, `requestExpandedMode`, `canRunAsUser`) ran in local headless Chromium against a stub parent page, not the authenticated Reddit host UI. |
| `redis.global.watch()` cross-scope write | **Single live run (`N=1`)** | Verified once live on `r/breaklab_probe_dev` (`v0.0.34`) plus root-cause confirmed in shipped `RedisClient.js:281-283`; explicitly noted as seen in one run. |
| `redis.set(k, v, { expiration: pastDate })` keeping key alive for 1s | Intentional SDK clock-skew clamp (`RedisClient.js:319-321`) | Verified in source and live; not reported as a bug. |
| Vineswing's iOS `WKWebView` frame drops, Firefox `DrawTargetWebgl` animated vector fallback, custom esbuild script, and Redis lock style | Browser rendering engines + app-owned choices | Explicitly separated from Devvit platform issues. |
| Discord / r/Devvit support speed & quality | Unobserved firsthand | No support thread filed during this build; scored at neutral `3/5`. |
| Credentials, tokens, and private community messages | Privacy & security hygiene | Zero tokens, cookies, signed request contexts, or raw Discord messages included. |
