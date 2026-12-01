# Process log

How this site was built, as it happened. Every time comes from a record: the session transcript
(per-message `timestamp`), git, or the agent log. Durations are computed from those records,
never estimated. Times are UTC-3.

| Time | Phase | Event |
|---|---|---|
| 2026-12-01 12:35:13 | Define | **T0, the first prompt.** The brief: a portfolio proving skill and efficiency with AI, real and demonstrable on request. Deadline 2026-12-02 08:00, a budget of 19 h 25 m. Mode `/overseer`: the session decides, dispatches agents and judges their work, and writes no application code. |
| 12:37:05 | Define | Requirement: a Process tab documenting the build with times. This file is its source. |
| 12:38 | Define | Baseline measured: 12 local projects (15 dirs minus 2 worktrees and 1 scratch dir); 43 GitHub repos (10 public); agent-foundation repo with 259 commits since 2026-08-23 and 14 skills; existing portfolio from 2023 on GitHub Pages. |
| 12:40:04 | Define | Requirement: prove three pillars, namely extreme quality, speed, and automation with minimal supervision. |
| 12:41:14 | Define | Context: the owner is a senior programmer, so the public repo's code, history and CI are judged too. |
| 12:43:15 | Define | Repo created. Decisions taken without owner input: a fresh repo (its clean history is the proof), commit identity pinned to the GitHub noreply address, GitHub Pages, and times sourced only from records. |
| 12:43 | Define | Question round sent: audience, content, agent-system exposure, outward authorization, owner-only inputs, language and visual, availability. |
| 12:56:28 | Define | Owner answers: audience = recruiters for senior roles + direct clients; work = 5 projects, 3 featured; the agent system stays private (described, never published); full outward authorization; 5 languages (EN, FR, ES, DE, PT); the owner iterates on the Hero until 01:00. New ask: AI features for visitors. |
| 13:02:51 | Research | 4 read-only analysts dispatched in parallel to inventory the 5 projects for case studies: facts with evidence only, no writes. |
| 13:03:57 | Ship | Public repo created on GitHub. Its `created_at` is the first third-party timestamp of this build. |
| 13:04 | Define | AI features proposal sent: live build-telemetry Hero, fit check, MCP server + llms.txt, ask-your-AI links. |
| 13:04:14–13:05:43 | Research | The 4 analysts reported: lawyer, tools, the agent system, and the bot plus the-defense. Their facts went to a private, gitignored file; only VERIFIED facts may reach the site. |
| 13:12:31 | Ship | GitHub Pages switched from branch builds to CI deploys. |
| 13:14:43 | Plan | Protocol (stack, 5 gates, traps) and order 1 committed. Run opened: dispatch until 06:30, outward = push, at most 2 writing lanes. 7 calls taken without the owner were logged for the owner to revert. Featured work chosen by the overseer: lawyer, the-defense, the agent system. |
| 13:15:04 | Build | Lane 1 dispatched: site skeleton, quality gates, CI and deploy. |
| 13:18:01 | Define | The owner sets a 5-phase process: define, research, foundation and configuration, plan, implement. The owner also answers: a free LLM provider, a DonWeb domain later, a public email, and that the bot's "serious version" is about how it looks. |
| 13:20:56 | Define | Lane 1 stopped before landing: it was phase-3 work dispatched early. Its WIP stays on an unmerged branch. |
| 13:21 | Define | Definition of record written (`.plans/definition.md`). Two open points are left for the owner. |
| 13:22:45 | Define | Lane 1 confirmed stopped before its first write: no code was produced. Its ticket is parked, and its measurements go to phase 3. |
| 13:25:30 | Define | The owner proposes Vercel instead of Cloudflare. The bot's serious version becomes a clone in a new repo, with the current bot left untouched. |
| 13:28 | Define | Measured: Vercel CLI 59.23 is installed and 2 projects are already linked on this host. The earlier assumption that Vercel needed a new login was wrong. Working decision: Vercel for the site and the functions, pending research on Hobby terms, free rate limiting and CI-gated deploys. |
| 13:28:32 | Define | The owner asks that every change of direction be recorded and shown. `process/steering.md` was created and back-filled from the transcript: 8 calls, 5 of which replaced something the agents had proposed or were doing. |
| 14:35 | Define | Resumed after pause 1. Definition reviewed: 10 gaps were closed with defaults (done, the owner's time, case-study shape, voice, privacy and storage, analytics, browsers and WCAG level, efficiency metric, DNS responsibility, steering translation) and 4 stale lines were fixed. Closing phase 1 confirms them. |
