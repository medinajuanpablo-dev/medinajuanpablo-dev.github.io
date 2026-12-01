# 1-site-foundation     ·     SIZE: L

**Ticket:** 1-site-foundation: the site's skeleton, quality gates and deploy pipeline
**Problema:** `main` holds only the board, the process log and `.gitignore`. There is no site, no gate and nothing deployed.
**Progreso neto:** https://medinajuanpablo-dev.github.io/ serves the real home page, built from `main` by a CI that refuses to deploy unless format, types, tests, build, e2e (axe, console, overflow at 4 widths) and Lighthouse all pass.

Your slug is `1-site-foundation`. **Do not dispatch sub-agents.**
Read `.plans/how-we-work.md` and follow it — worktree, log, gates and checks are all there.
Branch `site-foundation`, from `main`. port 4401
Start at `.plans/how-we-work.md` → `## Stack`: every decision there is fixed, and this order builds them for the first time.

## Yours
- New config at the root:
  - `package.json` (new), `package-lock.json` (new), `.npmrc` (new);
  - `.gitattributes` (new), `.prettierrc` (new), `.prettierignore` (new);
  - `astro.config.mjs` (new), `tsconfig.json` (new);
  - `playwright.config.ts` (new), `lighthouserc.json` (new);
  - `README.md` (new).
- New directories: `src/**` (new), `public/**` (new), `tests/**` (new), `.github/**` (new).
- `.gitignore`: only the build-output and dependency lines.

## Not yours
`.plans/**` and `process/**` belong to the overseer. `.private/**` may be read, but nothing from it is committed.

## The items
- **1a — Supply chain first.** Write `.npmrc` from the `npm-safety` skill table (npm 11.11 on this host), BEFORE the first `npm install`.
  - STOP: if the cooldown or the blocked scripts break the Astro build (a native binary that needs its install script), report the package and the exact error. Never turn the protection off.
- **1b — Skeleton.** Astro static + TypeScript strict + Prettier with the Astro plugin.
  - Add the five npm scripts the gates name: `format:check`, `check`, `test`, `build`, `test:e2e`.
- **1c — i18n.** Use Astro's i18n with the protocol's 5 locales. `src/i18n/` holds the `en` dictionary only for now.
  - The dictionary type derives from `en`.
  - Export a typed `t()` and a `localizedPath()`.
  - `npm test` covers `localizedPath()` with `node --test`: the default locale (unprefixed) and one prefixed locale, with and without a trailing slash.
- **1d — Design baseline.** Follow the protocol's visual baseline:
  - a tokens file;
  - a base layout: header with name and nav, main, footer;
  - self-hosted variable fonts.
  - Both themes must pass contrast; the e2e suite runs axe in each one.
- **1e — Home page, real content only.** The hero holds:
  - "Juan Pablo Medina" and "Senior AI-Native Software Engineer";
  - the provisional tagline "Senior engineering judgment at AI-agent speed.";
  - links to https://www.linkedin.com/in/jpmdev/ and https://github.com/medinajuanpablo-dev.
  - No placeholder text and no empty section: Work, Process and About arrive in later orders.
- **1f — CI and deploy.** One workflow, on push to `main` and on PRs, running in this order:
  1. `npm ci`;
  2. the five gates;
  3. Lighthouse CI on the built site, with the protocol's thresholds;
  4. deploy to Pages with the official `actions/upload-pages-artifact` and `actions/deploy-pages`, only on `main` and only after everything passed.
  - Pin every action by SHA.
  - Pages is already set to deploy from Actions; the overseer did it.
  - STOP: if Lighthouse performance in CI stays below 0.95 on this near-empty page, report the score and its top 3 opportunities. Never lower the threshold.
- **1g — README.** One screen:
  - what the repo is: this portfolio, built in public by orchestrated AI agents, every step timestamped in `process/log.md`;
  - the stack;
  - the gates;
  - how to run it.
  - No claims about results: the Process tab will carry them.

## What this order adds that the protocol cannot know
- **No lockfile yet.** This is the first lane: there is no `package.json`, so the land's `npm ci` depends on the lockfile you commit.
- **Playwright's browser.** It comes from an explicit `npx playwright install chromium`, not from an install script. CI runs the same command with `--with-deps`.
- **e2e server.** `webServer` is `astro preview --port $PORT` over the built site, with `reuseExistingServer: false`. The land runs it without `PORT`, so default it to 4400.
- **Prettier.** `.prettierignore` must exclude `.plans/`, `process/` and `.private/`; the overseer's files are not formatted by lanes.

✅ If anything in this order does not match what you see, measure it yourself and say so in the report.

**Al terminar, reportá en una TABLA: una fila por ítem, con las columnas QUÉ SE PIDIÓ · CÓMO ESTABA ·
QUÉ SE HIZO · CÓMO RESULTÓ. Sólo los pedidos netos. Nada de progreso ni de controles técnicos.**

---
self-audit 7/7: nothing — fare: alone, nothing else open
re-measured at dispatch: `c788946..main` — only the orchestrator's commit adding this protocol and this order
