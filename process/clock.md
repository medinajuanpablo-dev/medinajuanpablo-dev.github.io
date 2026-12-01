# Clock — net working time

The speed claim is measured in NET working time, not calendar time (the owner's rule).

- **T0:** 2026-12-01 12:35:13 UTC-3, the first prompt.
- **Budgets, confirmed by the owner:**
  - 24 h of net working time;
  - at most 6 h of it may be the owner's attention.
- **When the clock runs:**
  - The clock runs while anyone works, the owner or any agent. It stops only when everything is still.
  - A pause starts at the owner's pause message and ends at the owner's resume message, both taken from the
    transcript timestamps.
  - If lanes are running when a pause is called, they are stopped first. Otherwise the clock keeps running until
    they finish.
  - Agents working alone while the owner rests count as working time. That is the minimal-supervision proof.
- **Nothing inside a pause counts:** no time, no owner messages and no commits enter the metrics. The clock itself
  is configured only inside a pause.
- **Net time = (latest record − T0) − Σ pauses.**
- **Owner attention:**
  - For each owner message, count the time since the later of two moments: the owner's previous message, or the
    overseer's last visible message. Cap it at 30 min.
  - The cap counts against the claim: beyond 30 min the owner is assumed away, yet 30 min are still counted.
  - Pauses are excluded.
  - The writing time of the first prompt is not on record, so it is not counted.
- The pauses are published below, so anyone can recompute both numbers from the transcript and the repo's
  timestamps.

## Pauses (UTC-3)
| # | Start | End | Net time used before it | Owner attention before it | Note |
|---|---|---|---|---|---|
| 1 | 2026-12-01 13:31:56 | 2026-12-01 14:32:57 | 0 h 56 m 43 s | 0 h 31 m 28 s | Owner's break (1 h 01 m 01 s). The clock and both budgets were configured inside it. |
| 2 | 2026-12-01 14:45:09 | — | 1 h 08 m 55 s | 0 h 41 m 11 s | Owner's break. The owner's closing of phase 1 is pending. |
