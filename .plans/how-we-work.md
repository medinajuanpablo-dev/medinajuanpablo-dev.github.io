# How we work — portfolio

The one protocol doc. Orders point here and repeat nothing of it. The overseer owns this file; a lane never edits it.

```gates
npm run format:check
npm run check
npm test
npm run build
npm run test:e2e
```
afk-land: local
afk-lane-timeout: 90
afk-install: npm ci

## Where the truth lives
- **`.plans/board.md`:** the objective, what is decided and what is next. The overseer owns it.
- **`.private/facts.md`:** every fact the site may state, marked VERIFIED or SUSPECTED.
  - It lives in the main checkout only and is gitignored.
  - Read it by absolute path: `~/theMatrix/Projects/portfolio/.private/facts.md`.
  - Nothing from it is committed verbatim.
- **`process/log.md`:** the timestamped build log behind the Process tab. The overseer owns it.

## What a wrong landing costs here: EXPENSIVE
`main` auto-deploys to the public site, and the repo itself is public and read by recruiters. A landing is not done
until the look passes. Only then does it merge and push.

## Stack (fixed)
- **Framework:** Astro with static output and TypeScript `strict`.
  - JavaScript ships only in islands, written in plain TypeScript.
  - No UI framework unless an order says so.
- **Package manager:** npm, with the lockfile committed and `npm ci` everywhere.
  - `.npmrc` sets a 7-day release cooldown and blocks dependency lifecycle scripts.
  - Take both keys from the `npm-safety` skill table.
- **Hosting:** GitHub Pages, as a user site at the root (`https://medinajuanpablo-dev.github.io`, no `base`).
  - The site URL is ONE value in `astro.config.mjs`; a custom domain replaces it later.
- **Locales:** en (default, unprefixed), es, fr, de and pt (`/es/`…).
  - Every user-facing string comes from the dictionaries in `src/i18n/`.
  - The dictionaries are typed from `en`, so a missing key fails `npm run check`.
- **Tests:** `node --test` for logic (Node 24 runs the TypeScript directly) and Playwright for e2e.
  - `npm run test:e2e` covers every route at 360, 768, 1280 and 2560 px, in dark and light.
  - Each run must show no console error, no horizontal overflow and 0 axe violations on the WCAG 2.2 AA tags.
- **CI** (`.github/workflows/`) runs in this order:
  1. the gates above;
  2. Lighthouse CI on the built site: performance ≥ 0.95; accessibility, best practices and SEO = 1.0;
  3. deploy to Pages, only on `main` and only if everything before it passed.
  - Actions are pinned by commit SHA.
- **Visual baseline:** provisional; the owner iterates it in the Hero lanes.
  - Sober, technical and typography-led.
  - Dark first; light via `prefers-color-scheme`.
  - One variable sans and one variable mono, self-hosted, OFL.
  - Near-black and off-white plus one accent.
  - Tokens in one file.

## Sizes here
| | XS · S | M | L |
|---|---|---|---|
| checks | the gates | the gates + one targeted mutation of the line the new test guards | that, plus the callers |
| look | the one state or value the order names | the state, plus a look if it draws | running at 360 and 1280 px, dark and light, plus the edge case |

## How a lane works
1. **Worktree:** from the main checkout, run `git worktree add ../portfolio.wt/<branch> -b <branch> main`. Work only there.
2. **Agent log:** `LOG=~/theMatrix/Projects/portfolio/.claude/agentes`, the main checkout's and never the worktree's.
   - Read it before your first write; the commands are in your global instructions.
   - Your ficha already holds its `[ALTA]`.
   - One line per event, append-only.
3. **Port:** only the one in your order's header.
   - Dev server: `npx astro dev --port <port>`.
   - e2e: `PORT=<port> npm run test:e2e`.
4. **Commits:** small, in English and conventional (`feat:`, `fix:`, `chore:`, `docs:`, `test:`).
   - Each carries a `Co-Authored-By:` trailer naming your model; the trailers are evidence for the Process tab.
5. **Before reporting:** every gate green in your worktree, then `[CIERRO] ok`, or `falla` with the reason.
   The report table is the last thing you write.

## Traps that bite every lane
- **Public repo.** Never commit anything from `.private/`, nor an email, a username, a machine path, a client
  name, a chat id or a secret.
  - Commit identity is the repo's local config, a GitHub noreply address. Never touch git config.
- **Facts.** The site states only VERIFIED facts from `.private/facts.md`, each number with its unit.
  - Re-check a number at its source (git log, wc) before you land it.
  - Anonymize whatever that file says to anonymize.
- **Copy in components.** A string written inline in a component is a bug: it will not be translated.
- **`ignore-scripts`** also kills the project's own `pre*`/`post*` npm scripts, so never rely on them.
- **Ports.** Playwright's `webServer` runs with `reuseExistingServer: false`. A taken port must fail; never test
  someone else's build.
- **Motion.** Every animation honours `prefers-reduced-motion`, causes no layout shift and pauses off-screen.
- **Routes, metadata, sitemap, robots and headers:** apply the `technical-seo` skill.
- **Formatting.** Prettier covers code and config only. `.plans/`, `process/` and `.private/` are excluded.
- **Overseer files.** `.plans/**` and `process/**` belong to the overseer; a diff that touches them fails the land.
- **Windows host.** The shell is Git Bash; line endings are LF via `.gitattributes`.
