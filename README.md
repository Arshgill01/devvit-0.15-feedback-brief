# Devvit 0.15.x Developer Feedback — Companion Evidence Brief

Companion technical notes for the Reddit Game of the Day Hackathon 2026 developer feedback survey (`u/BrightyBrainiac`, builder of **Vineswing** on `r/vineswingg_dev`).

- **Evidence cutoff:** 2026-12-08 UTC
- **Versions verified:** `devvit@0.15.6` and `devvit@0.15.7` (Dec 7, 2026 release), `reddit/devvit` `main`, live Reddit host (`r/breaklab_probe_dev` and `r/vineswingg_dev`), and local Chromium for client WebView checks.

## Contents

- [`MAINTAINER-TRIAGE-BRIEF.md`](MAINTAINER-TRIAGE-BRIEF.md) — strictly prioritized summary (**4 P0s**, P1s, and Appendix) with live reproductions and `0.15.7` checks.
- [`MAINTAINER-PATCH-MAP.md`](MAINTAINER-PATCH-MAP.md) — exact upstream file paths, line numbers, root causes, and minimal verified fixes.
- [`EXCLUSIONS-AND-BOUNDARIES.md`](EXCLUSIONS-AND-BOUNDARIES.md) — platform vs. app vs. browser ownership boundaries and retracted/narrowed claims.

## Upstream PRs & Issue Filed on `reddit/devvit`

| Item | Summary | Status at Cutoff |
|---|---|---|
| [PR #308](https://github.com/reddit/devvit/pull/308) | `fix(build-pack): cancel removed devvit.json cron tasks on upgrade` | Open (53/53 Vitest + live before/after verified) |
| [PR #305](https://github.com/reddit/devvit/pull/305) | `fix(cli): preserve copyPaste flag when storing and revoking copy-paste tokens` | Open (11/11 Vitest) |
| [PR #306](https://github.com/reddit/devvit/pull/306) | `fix(realtime): match channel suffix on colon boundary without mutating event` | Open (8/8 Vitest) |
| [PR #309](https://github.com/reddit/devvit/pull/309) | `fix(cli): preserve DOCTYPE when transforming HTML assets` | Open (19/19 Vitest + live `devvit.net` `BackCompat` verified) |
| [PR #310](https://github.com/reddit/devvit/pull/310) | `fix(web-view-scripts): guard empty post.author in contextFromRequestContext` | Open (52/52 Vitest) |
| [PR #311](https://github.com/reddit/devvit/pull/311) | `fix(build-pack): resolve server sourceMappingURL relative to server.dir` | Open (29/29 Vitest) |
| [Issue #307](https://github.com/reddit/devvit/issues/307) | `redis.expireTime() returns relative TTL seconds on live host instead of Unix timestamp seconds` | Open (live 2/2 repro) |
