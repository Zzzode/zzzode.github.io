# dsh-superagent Codebase Deep-Dive Research Ledger

## Intent and owned scope

Produce a Scenario-First, Philosophy-First general-audience Chinese distilled technical article (`kind: 'distilled'`, canvas register) as a sister post to `src/content/posts/zh/2026-10-31-deepseek-super-agent.mdx`. Anchored around 5 continuous workday scenarios (14:00 noisy Feishu thread -> 14:20 concurrent race/handoff/stop -> 15:05 network timeout + sleep/restart -> 15:40 person priority slot + preview retention + KV-cache prompt placement -> Day-30 AI evolution + malicious `AGENTS.md` PR probe -> overall synthesis), the article puts readers directly inside real engineering problems to contrast naive alternatives, explain `dsh-superagent-prototype`'s design solutions, and weigh concrete pros and cons, treating code/mechanics as supporting evidence.

Also persisted both **Philosophy-First** and **Scenario-Driven Immersion** rules into `.agents/skills/distill/SKILL.md`, `.agents/skills/distill/references/visual-checklist.md`, `docs/prompts/site-curator.md`, and Persona/repo memories.

Owned files:
- `src/content/posts/zh/2026-12-07-dsh-superagent-codebase.mdx` (6-section Scenario-First arc)
- `src/assets/dsh-superagent-codebase/*.svg` (10 editorial SVGs; removed `layer-boundary.svg` & `source-loops.svg`, redesigned `cover.svg` around the 4 core disagreements)
- `docs/research/dsh-superagent-codebase.md` (this ledger)
- Policy updates requested by user: `.agents/skills/distill/SKILL.md`, `.agents/skills/distill/references/visual-checklist.md`, `docs/prompts/site-curator.md`

Unchanged / out of scope:
- Existing `src/content/posts/zh/2026-10-31-deepseek-super-agent.mdx`, `src/assets/deepseek-superagent/`, `docs/research/deepseek-superagent.md`, and pre-existing untracked `docs/research/async-subagents.md`
- All shared site components, styles, layouts, `src/lib/topics.ts`, `HomePage.astro`, and `package.json`
- No `git commit` or `git push` without explicit user approval after visual preview review

## Retrieval and provenance

Checked 2026-12-07. Cloned `https://github.com/deepseek-ai/dsh-superagent-prototype` read-only (`--depth 1`) to scratch workspace at commit `8c32a9dc5d72c033816c6a8110b37f40cf94fba4` (authored `2026-10-31T12:05:39Z`, committed `2026-10-31T12:06:31Z`, repo pushed `2026-11-03T09:29:14Z`). Verified its Git tree (`3efbb036e5a56183c6bf642e2e1856a1f64e7be3`) matches the `6337fc82` commit audited in the earlier essay article, with no subsequent upstream code commits, PRs, or releases.

Read all architectural and code modules across four parallel read-only workstreams:
- Core engine & policy: all 15 files in `src/core/`, `src/policy.ts`, `src/admission.ts`, `src/limits.ts`, `src/kv.ts`, `src/navigation.ts`, `docs/001`, `002`, `003`, `007`
- App runtime, SQLite store, effects/outbox, resources & tools: `src/app/runtime.ts`, `passes.ts`, `store.ts`, `store-read.ts`, `migration.ts`, `versions.ts`, `cache.ts`, `effects.ts`, `outbox.ts`, `delivery.ts`, `notices.ts`, `cards.ts`, `links.ts`, `resources.ts`, `assessment.ts`, `retry-health.ts`, `role-models.ts`, `execution-environment.ts`, `tools/*`
- Cordis/DSH executor, background jobs, sources & ops: `cordis.patch.yml`, `src/index.ts`, `src/deployment.ts`, `src/setup.ts`, `src/executor/*`, `src/infra/*`, all 16 files in `src/sources/*`, `docs/006`, `008`, `scripts/dsh-superagent`, `skills/*`
- Prompts, HTTP/views/panel & test harness: all 15 `prompts/` files, `src/app/{prompts,context,skill-files,http,api,settings,settings-history}.ts`, `src/app/views/*`, `src/client/*`, `docs/004`, `005`, `vitest.config.ts`, `tests/fixtures/*`, and key invariant test suites across all 65 test files

All 30 external citation URLs (25 pinned GitHub blob URLs at `8c32a9dc` + 5 context references: DeepSeek Harness, Alistair Cockburn Hexagonal Architecture, Microservices.io Transactional Outbox, Node.js `node:sqlite`, SQLite Generated Columns) returned HTTP 200.

## Number & constant ledger

- Repository size (`git ls-files` + `wc -l` at `8c32a9dc`): 216 tracked files, 37,068 lines total (`src/*.ts(x)`: 110 files, 15,205 lines; `tests/*.ts(x)`: 65 files [59 `.spec.{ts,tsx}` + 6 shared fixtures], 14,960 lines / 1,066,322 B = 1,041.3 KB). Note: static repo inventory only; `pnpm test` was not executed.
- Pure core (`src/core/`): 15 files, 129,915 B (126.9 KB); `Engine` (`src/core/engine.ts`) 270 lines; `DomainEvents` has 13 event types in `src/core/ports.ts` (note: `docs/007-architecture.md` lists 12 and omits `trigger.followup`).
- Core & Policy limits (`src/limits.ts`, `src/policy.ts`, `src/core/evals.ts`): `evalTimeoutSeconds` default `120` s (`30..600`), `REQUEUES = 2` (3rd timeout -> `unavailable/timeout`), `maxWorkers` default `3` (`1..16`), `IM_WORDS = 100` (`Intl.Segmenter('zh')`), `NOTE_WORDS = 30`, `POLICY_REVISION = 'mandate-v3'`, `key()` 32-char SHA-256 hex prefix.
- SQLite & Effects (`src/app/store.ts`, `migration.ts`, `effects.ts`, `passes.ts`): `SCHEMA_VERSION = 11` (`OLDEST_SCHEMA = 10`), 9 tables, `stateDir` mode `0o700`, SQLite file mode `0o600`, `PRAGMA journal_mode=WAL; PRAGMA synchronous=FULL`, `proper-lockfile` `stale: 30_000`, `Passes` 2,000 ms interval, `FAILURES_BEFORE_ERROR = 3`, `relay`/`notice` `ordered: true` (`limit = 1`), `assessment`/`delivery` retry `[2000, 60_000]` ms, `launch`/`reply` retry `[5000, 300_000]` ms.
- Executor & Background (`src/executor/dsh.ts`, `background.ts`, `sessions.ts`): `PREPARE_TIMEOUT_MS = 10 * 60_000` ms, `TRANSIENT_TRIES = 3` (`15s, 30s, 60s` backoff), `BACKGROUND_LIMIT_MS = 30 * 60_000` ms, `KILL_WAIT_MS = 10_000` ms, `DRAIN_LIMIT_MS = 10_000` ms, `COLLECT_WAIT_MS = 10 * 60_000` ms, `SHUTDOWN_STOP_MS = 10_000` ms, `noWait` `bash` limit `30_000` ms & `job_output` wait `5_000` ms, `limitSubagent` depth `< 8`.
- Context & Sources (`src/app/resources.ts`, `assessment.ts`, `links.ts`, `runtime.ts`, `sources/*`): 26 URI schemes (12 Main-only, 14 shared), `textPage` default `4,000` / max `8,000` UTF-16 code units, `list` default `20` / max `50`, `TextCache` `4,000,000` (`resources.pages`) & `200,000` (`sourceLinks`), `POLL_HORIZON_MS = 14` days, `cursorAt` `-5,000` ms, GitHub notification retry window `24h`, Feishu NDJSON line cap `1,048,576` B, `backfillLoop`/`chatNamesLoop` `60,000` ms, `policySync` retry `60,000` ms doubling to `3,600,000` ms.
- Tests & Security (`tests/model-surface.spec.ts`, `runtime-concurrency.spec.ts`, `policy.spec.ts`, `migration.spec.ts`, `store.spec.ts`): character budgets `orchestrator <= 59,000` & `worker <= 40,500`; `runtime-concurrency.spec.ts` 943 lines; `policy.spec.ts` 486 lines (288-case Cartesian `it.each`); `migration.spec.ts` 539 lines; `store.spec.ts` 264 lines; `dsh-agent-instructions` `maxBytes: 65536`.

## Key editorial boundaries

- Explicitly distinguishes design/essay concepts (linked to `/posts/2026-10-31-deepseek-super-agent/`) from verified source-code reality in `8c32a9dc`.
- Clarifies `src/client/draft.tsx` is a settings/prompt form-draft reducer (no PR/reply draft-approval workflow exists), `ConfigHistory` is read-only audit (only Prompts have `Restore` to draft), and `scripts/dsh-superagent` exposes `start/stop/restart/status` (no `health` subcommand).
- Documents concrete limitations transparently: unbounded SQLite history table growth, 8 remaining GitHub/Feishu hardcodings in `docs/007-architecture.md`, `danger-full-access` without OS sandboxing, `origin === 'panel'` reachable via loopback `curl` from bash sessions, and untrusted PR `AGENTS.md` injection into workers.

## Humanize pass and verification

- Executed `humanize-text` and `technical-writing-no-metaphor-nicknames` checks across `2026-12-07-dsh-superagent-codebase.mdx` and all 10 SVGs (zero hits across banned buzzwords, scaffold phrases, metaphor nicknames, `**`, `——`, or repeated `不是……而是……` frames). Preserved all verified symbols, numbers, tables, SVG labels, and 30 pinned/external URLs untouched.
- XML & Build gates (post-final edit): all 10 SVGs parse cleanly as XML; `npm run check` passed (`107` files, `0` errors/warnings/hints); `npm run build` built `309` pages and Pagefind indexed `82` pages (`85,839` words) cleanly; `npm run test` passed (`23/23`); `npm run test:search` passed.
- Compiled HTML checks: `/posts/2026-12-07-dsh-superagent-codebase/` has `0` duplicate IDs, `0` literal `**`, `7` H2 headings (`6` numbered scenario sections + `Sources · 来源`), disabled EN language toggle, appears on `/` and `/posts/`, and is excluded from `/en/posts/`. Zero site layout/CSS/component files changed.
- Headless Microsoft Edge CDP visual checks (post-final edit): verified `SETTLED_STATS_1280` (`["15","2","14,960","8"]`), `SVG_AUDIT` (`{"svgCount":10,"issues":[]}`), `TOC_AUDIT_1680` (`gap: 18px`, active highlight `"断网重启"`), `METRICS_1180` (`1165===1165`), `METRICS_768` (`753===753`), `OVERFLOW_390` (`docScrollW===390`, `nonChartWideEls: []`, `chartScrollLeft: 120`), `REDUCED_MOTION_AUDIT` (`hiddenCount: 0`, final stat values rendered), and inspected rendered PNG screenshots (`final-1280-hero`, `stats`, `seq-0/1`, `dualcompare`, `security-fig`, `summary`, `768-top`, `390-top`). Preview server managed cleanly via `astro preview`.
- Not performed: no DSH service startup, no `pnpm test` execution inside the upstream prototype repo, no authenticated GitHub/Feishu runs, and no real-device touch or screen-reader testing.
- Scope & git hygiene: no shared Astro UI/layout/style/topic modules or public contracts changed; no `git commit` or `git push` executed.
