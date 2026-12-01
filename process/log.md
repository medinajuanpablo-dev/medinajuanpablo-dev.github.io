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
