# Definition — portfolio

The owner-facing decisions of record. The board points here, and research and the plan build on it. A change is
made here, in place, with its date.

## 1. Objective
A portfolio, live within a budget of 24 h of NET working time from T0 (owner confirmed), that proves three things about its owner.
The clock can be paused; its rule and the pauses are in `process/clock.md`. Each proof is a number anyone can
re-check.

| Pillar | Public proof |
|---|---|
| Extreme quality | Lighthouse 100 in all 4 categories and 0 axe violations (WCAG 2.2 AA) on the live URL; 0 console errors; correct from 360 to 2560 px on current Chrome, Edge, Firefox and Safari (desktop and iOS); green CI on a public repo whose code is itself part of the portfolio |
| Speed | Net working time from T0 (2026-12-01 12:35:13, the first prompt) to live: wall clock minus the published pauses, cross-checked against GitHub's push and deploy timestamps |
| Automation with minimal supervision | The owner's attention against net time (budget: at most 6 h of the 24 h), computed by the published rule in `process/clock.md`; the owner's messages and words; agents, orders, landings and rejections, from the run's own records; tokens and agent-minutes per phase, as the efficiency measure |

The claim states the measured net time ("X h Y m of net work, Z h W m of it the owner's"), never a round "1 day".

Minimal supervision is not absence of judgment (owner, 13:28): the owner's time goes to decisions, never to
execution. The Process tab shows every change of direction (`process/steering.md`): what it replaced, and what it
changed. That includes the overseer's mistakes the owner caught.

**Done** (default, confirmed when the owner closes phase 1):
- the production URL serves every page in 5 languages;
- every proof is measured on the live URL and published on the Process tab;
- CI is green;
- the owner's final review passes.

The clock stops at the owner's final OK. A domain that arrives before that is part of done; a switch to it afterwards
is not counted.

**The owner's time** (default) goes only to closing each phase, approving the plan, iterating on the Hero, the final
review, and inputs only the owner has. Everything else runs without the owner.

## 2. Audience and what they should do
- Recruiters hiring for senior roles: contact, LinkedIn, CV.
- Direct clients: contact about a project.
- The fit check (§ 6) serves both.

## 3. Owner
- Juan Pablo Medina, Senior AI-Native Software Engineer. The overseer chose the title; the owner delegated it.
- Links:
  - LinkedIn: https://www.linkedin.com/in/jpmdev/
  - GitHub: https://github.com/medinajuanpablo-dev
  - Email: medinajp95@gmail.com, replaced by a domain email once the domain exists.
- CV: a placeholder PDF until the owner sends the real one.
- Domain: the owner buys it at DonWeb, later. Until then the site lives at the host's free subdomain (§ 6).

## 4. Structure
- **Home:**
  - Hero: animated, with live build telemetry;
  - Work: 3 featured projects plus "see more";
  - Process teaser;
  - About;
  - Contact.
- **Work:** one page per case study, 5 in total. Default shape:
  1. problem;
  2. constraints;
  3. key decisions, each with its measured reason;
  4. outcome, in verified numbers;
  5. stack;
  6. the AI's role;
  7. links or a demo.
- **Process** shows:
  - the build's timeline, metrics and log (`process/log.md`);
  - the owner's steering (`process/steering.md`);
  - the clock, with its budgets and pauses (`process/clock.md`);
  - the board and the orders, as artifacts.
- **Fit check:** its own page or a home section; the plan decides.
- Every page in 5 languages.

## 5. Work
| | Project | Angle | Constraint |
|---|---|---|---|
| Featured 1 | lawyer | A law practice's website and in-house backoffice, in production through a local → staging → prod flow | Anonymized ("a law practice in Argentina"): no client permission is on record |
| Featured 2 | the-defense | A 116k-line Phaser/TypeScript game shipped continuously by agent lanes | Private repo and pre-release; never claim green CI |
| Featured 3 | global-foundation | The agent-orchestration system: a runner that refuses instead of reminding. It built this site | Private; curated excerpts only (owner's call) |
| See more | tools (sumi + pendientes) | Two local-first tools whose failure modes were decided up front; sumi is live and anyone can use it | pendientes is private, behind a login |
| See more | bot | A deliberately small Telegram media bot: engineering by constraint | Linked only once its serious version exists (§ 7) |

The facts are in `.private/facts.md`, which is gitignored. The site states only VERIFIED facts, and every number carries its unit.

## 6. AI features (approved)
1. **Hero as live build telemetry:** the animation is drawn from this build's real records.
2. **Fit check:** a recruiter pastes a job post, or a client describes a project. The visitor gets a structured analysis requirement by requirement, with evidence links, honest gaps and a next step, in their own language.
   - It runs on a FREE provider.
   - Guardrails:
     - limits per IP and per day;
     - structured output;
     - no prices and no commitments.
   - When the quota runs out, it falls back to feature 4.
   - Nothing a visitor types is stored; only counters for the limits are kept. A privacy note says where the text goes.
3. **The portfolio as an MCP server**, read-only: profile, projects, metrics and the fit check. It comes with `llms.txt` and JSON-LD.
4. **"Ask your AI" links:** they open Claude or ChatGPT with the question and `llms.txt` already loaded.

Rejected:
- a chat with an AI twin: a cliché, and it hallucinates in front of recruiters;
- a live agent editing the site: an abuse vector;
- a voice clone: impersonation.

Backend: a static site cannot keep a key secret, so a free serverless function holds the key and enforces the limits.
- **Host, working decision (2026-12-01 13:25, owner's proposal):** Vercel, for the static site and the functions (key, limits, MCP).
  - It is already in use on this host: CLI 59.23, with 2 projects linked.
  - Each branch gets a preview URL, so the owner reviews Hero variants before production.
- **Research R2/R3 must confirm:**
  - the Hobby terms allow a portfolio that also seeks clients;
  - rate limiting is free;
  - production deploys can be gated on CI;
  - a free LLM is reachable from a function (Vercel AI Gateway's free credit, Gemini's free tier, others).
- **Fallback:** Cloudflare Workers for the function only.

## 7. The bot's serious version (owner, 2026-12-01 13:25)
A clone in a NEW public repo, with fresh history. It works exactly like the current bot; only its face changes:
- a neutral name (proposed: **Unfurl**, because it turns a link into the media itself);
- a professional README in English;
- neutral user-facing strings, with no in-jokes or insult replies;
- no trace of the group's name or chat id.

The current bot and its repo stay exactly as they are.
No public instance (default): a media downloader open to anyone invites abuse and copyright trouble. The case study shows the real flow instead.

## 8. Languages, style and voice
- Languages: EN (default), ES, FR, DE and PT.
  - The Process log table stays in English. The steering table and everything else are translated.
  - FR and DE get an independent back-translation review.
  - Layouts are tested in DE, the longest language.
- Style: sober, technical, animated and impressive.
  - The Hero comes first.
  - The owner iterates on it on preview URLs, within the owner's 6 h.
- Voice (default):
  - first person, plain and technical;
  - numbers over adjectives;
  - no hype words;
  - every claim links to its evidence.

## 9. Constraints
- Free services only; the domain is the owner's only spend.
- The repo is public, so nothing private is ever committed. The facts stay in `.private/`.
- Privacy:
  - no tracking cookies;
  - analytics only if cookieless. Default: Vercel Web Analytics; the owner may veto it.
- The domain: the owner buys it and adds the DNS records the overseer provides. A domain email comes after.
- Outward steps the owner authorized:
  - a public repo, a push per landing, a Vercel project and its deploys;
  - a new public repo for the bot's clone (13:25).
- These are still asked each time:
  - anything about the 2023 portfolio;
  - any purchase;
  - any message;
  - the current bot's repo.
- Process (owner's call):
  1. define;
  2. research;
  3. foundation and full configuration;
  4. full plan;
  5. implement.
  - Nothing is implemented before phase 5.

## 10. Open, for the owner
- **Pending input: the profile**, due before phase 5.
  - The CV or the LinkedIn text.
  - Plus what neither has:
    - years of experience;
    - main stack;
    - roles and employers that can be named;
    - location and time zone;
    - languages;
    - work mode (remote, full-time, contract, freelance).
  - Without it, About is empty and the fit check can only reason over the 5 projects.
- **Defaults that the owner confirms by closing phase 1:**
  - The 2023 portfolio is archived as `portfolio-2023`, with a notice linking to the new site, and the new repo takes the name `portfolio`.
  - The bot clone is named Unfurl and has no public instance.
  - Done, the owner's time, the case-study shape, voice, privacy, analytics and browsers, as written above.

## 11. Research (phase 2): what it must settle
- **R1 References:** senior and AI-native portfolios, and animated technical heroes, worth beating (2025–26).
- **R2 AI backend, Vercel first:**
  - Hobby terms for a portfolio that also seeks clients;
  - free rate limiting;
  - production deploys gated on CI;
  - functions for the key and for MCP.
  - The free LLM it can call (AI Gateway credit, Gemini free tier, others): limits, terms (training on inputs), structured output, quality in all 5 languages, latency.
  - Fallback host: Cloudflare Workers.
- **R3 Stack check:**
  - Astro: current version, i18n, islands;
  - Vercel with a custom domain at DonWeb;
  - Lighthouse CI, and Playwright + axe on Windows;
  - Hero animation tech that fits a Lighthouse-100 budget;
  - fonts.
- **R4 Records:** what the transcript, subagent files, git, agent log, run file and GitHub expose for the Process tab and the Hero.
- **R5 AI-readable site:** `llms.txt`, JSON-LD (Person, ProfilePage), MCP discovery, and "ask your AI" URL formats that work today.
