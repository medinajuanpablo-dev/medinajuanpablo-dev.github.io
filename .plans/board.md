# Portfolio live within 24 h of NET working time (pausable, `process/clock.md`), proving extreme quality, speed and minimal-supervision AI automation, each with a number anyone can re-check

## Decided
- Process (owner, 13:18): 1 define → 2 deep research → 3 foundation + full config → 4 full plan → 5 implement.
  - Nothing is implemented before phase 5.
  - Net budgets (mine): define ≤1 h 15 · research 1 h 30 · foundation 1 h 30 · plan 0 h 45 · implement ≤16 h · QA 1 h 30 · slack ~1 h.
- Definition of record: `.plans/definition.md`, the owner-facing decisions. This board holds state and the order of attention.
- T0 = 2026-12-01 12:35:13 UTC-3 (session 8eff0445).
  - Budget (owner confirmed): 24 h NET, of which at most 6 h of the owner's attention. Both are computed by the rules in `process/clock.md`.
  - The clock runs while the owner or any agent works. Its rule and the pauses live in `process/clock.md`.
  - The run's wall-clock deadline is set at each resume, to the net time left.
- Owner contact:
  - public email medinajp95@gmail.com, replaced by a domain email once the domain exists;
  - the domain comes from DonWeb; the owner buys it later.
- Budget: free services only (hosting, backend, LLM). The domain is the owner's only spend.
- AI features: all 4 approved ("todo el resto lo veo bien"). The fit check runs on a FREE provider, behind a free function that holds the key and rate-limits.
- Host (working decision, owner's proposal 13:25): Vercel for the site and the functions.
  - R2/R3 check the conditions; the fallback is Cloudflare Workers.
  - If Vercel holds, phase 3 reverts the GitHub Pages setting.
- Bot (owner 13:25): a clone in a new public repo, same features, professional face. The current bot stays as it is.
- Steering (owner 13:28): every change of direction goes into `process/steering.md`, in the same turn, and is shown on the Process tab. Phase 4 joins it to the owner messages in draft order 2.
- Work order, languages, style, proofs, stack and outward steps are all recorded in `.plans/definition.md`.

## In flight
- (none). 1-site-foundation is parked: it stopped before its first write (no branch, no commit).

## Next
- Owner: definition.md § 10, which covers:
  - the profile for About and the fit check (needed before phase 5);
  - the 2023 portfolio;
  - the bot's name;
  - the bot's public instance.
- Phase 2: research orders for read-only agents, R1–R5 (definition.md § 11).
- Draft order `2-process-data` stays uncommitted until phase 4 re-measures it.
- Phase 3 inherits lane 1's measurements:
  - `.npmrc` gets `min-release-age=7` and `ignore-scripts=true` (npm 11.11);
  - `node --test` with an empty glob exits 0;
  - robots.txt is derived from `site`;
  - technical-seo wants an h2, ≥200 words and internal links on the home.
