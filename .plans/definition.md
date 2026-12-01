# Definition — portfolio

The owner-facing decisions of record. The board points here, and research and the plan build on it. A change is
made here, in place, with its date.

## 1. Objective
A portfolio, live by 2026-12-02 08:00 (UTC-3), that proves three things about its owner. Each proof is a number
anyone can re-check.

| Pillar | Public proof |
|---|---|
| Extreme quality | Lighthouse 100 in all 4 categories and 0 axe violations on the live URL; 0 console errors; correct from 360 to 2560 px; green CI on a public repo whose code is itself part of the portfolio |
| Speed | From T0 (2026-12-01 12:35:13, the first prompt) to live, using GitHub's push and deploy timestamps as a third-party clock |
| Automation with minimal supervision | The owner's messages and words against wall-clock time; agents, orders, landings and rejections, from the run's own records |

The claim states the measured duration ("first prompt to production: X h Y m"), never a round "1 day".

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
- Domain: the owner buys it at DonWeb, later. Until then the site lives at https://medinajuanpablo-dev.github.io/.

## 4. Structure
- **Home:**
  - Hero: animated, with live build telemetry;
  - Work: 3 featured projects plus "see more";
  - Process teaser;
  - About;
  - Contact.
- **Work:** one page per case study (5 in total).
- **Process:** the build's timeline, metrics and log (`process/log.md`), with the board and the orders shown as artifacts.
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
   - A privacy note says where the visitor's text goes.
3. **The portfolio as an MCP server**, read-only: profile, projects, metrics and the fit check. It comes with `llms.txt` and JSON-LD.
4. **"Ask your AI" links:** they open Claude or ChatGPT with the question and `llms.txt` already loaded.

Rejected:
- a chat with an AI twin: a cliché, and it hallucinates in front of recruiters;
- a live agent editing the site: an abuse vector;
- a voice clone: impersonation.

Backend: a static site cannot keep a key secret, so a free serverless function holds the key and enforces the limits. Research picks the provider and the host from these candidates:
- Cloudflare Workers, with Workers AI or Gemini's free tier;
- Vercel or Netlify functions.

## 7. The bot's serious version
The features stay the same; what changes is how it looks:
- a neutral name;
- a one-page professional README;
- no in-joke or insult strings;
- the group's name and chat id removed.

The open points are in § 10.

## 8. Languages and style
- Languages: EN (default), ES, FR, DE and PT.
  - The Process log table stays in English; everything else is translated.
  - FR and DE get an independent back-translation review.
  - Layouts are tested in DE, the longest language.
- Style: sober, technical, animated and impressive. The Hero comes first, and the owner iterates on it on the real page until 01:00.

## 9. Constraints
- Free services only; the domain is the owner's only spend.
- The repo is public, so nothing private is ever committed. The facts stay in `.private/`.
- Outward steps the owner authorized: a public repo, a push per landing, and deploys.
- These are still asked each time:
  - anything about the 2023 portfolio;
  - any purchase;
  - any message;
  - the bot's repos.
- Process (owner's call):
  1. define;
  2. research;
  3. foundation and full configuration;
  4. full plan;
  5. implement.
  - Nothing is implemented before phase 5.

## 10. Open, for the owner
- **Bot repo:**
  - Option A: a new clean public repo with fresh history, and the current one made private.
  - Option B: clean the current repo in place. Its history keeps the group's name and chat id.
  - Default: A.
- **Bot replies in the group:**
  - Option A: they also turn serious, which the group's members will see.
  - Option B: only the public face changes.
  - Default: B, and the group keeps its own instance.

## 11. Research (phase 2): what it must settle
- **R1 References:** senior and AI-native portfolios, and animated technical heroes, worth beating (2025–26).
- **R2 AI backend:** compare free LLM providers against free serverless hosts.
  - Providers: limits, terms (including training on inputs), structured output, quality in all 5 languages, latency.
  - Hosts: secrets, rate limiting, CORS, MCP support.
- **R3 Stack check:**
  - Astro: current version, i18n, islands;
  - GitHub Pages with a custom domain at DonWeb;
  - Lighthouse CI, and Playwright + axe on Windows;
  - Hero animation tech that fits a Lighthouse-100 budget;
  - fonts.
- **R4 Records:** what the transcript, subagent files, git, agent log, run file and GitHub expose for the Process tab and the Hero.
- **R5 AI-readable site:** `llms.txt`, JSON-LD (Person, ProfilePage), MCP discovery, and "ask your AI" URL formats that work today.
