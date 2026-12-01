# Clock — net working time

The speed claim is measured in NET working time, not calendar time (the owner's rule).

- **T0:** 2026-12-01 12:35:13 UTC-3, the first prompt.
- **Budget:** 24 h net. Proposed by the overseer; the owner has not confirmed it yet.
- **When the clock runs:**
  - The clock runs while anyone works, the owner or any agent. It stops only when everything is still.
  - A pause starts at the owner's pause message and ends at the owner's resume message, both taken from the
    transcript timestamps.
  - If lanes are running when a pause is called, they are stopped first. Otherwise the clock keeps running until
    they finish.
  - Agents working alone while the owner rests count as working time. That is the minimal-supervision proof.
- **Nothing inside a pause counts:** no time, no owner messages and no commits enter the metrics. The clock itself
  is configured only inside a pause.
- **Net time = (latest record − T0) − Σ pauses.** The pauses are published below, so anyone can recompute it from
  the repo's timestamps.

## Pauses (UTC-3)
| # | Start | End | Net time used before it | Note |
|---|---|---|---|---|
| 1 | 2026-12-01 13:31:56 | — | 0 h 56 m 43 s | Owner's break. The clock rule was configured inside it. |
