# Incident — [short name] ([YYYY-MM-DD])

## What happened
- One or two sentences. Times, which sessions or jobs, what was lost.

## Why (all causes, not the first one found)
1.
2.

## Recovered
- What was restored and how long it took.

## Stopped from happening again
- The change in code or config (not "be more careful").
- The test that reproduces the incident and now passes.
- The rollback switch.

## Same shape as
- Earlier incidents with the same pattern (for example: "stale record treated as current state").

<!-- Example pattern from our log: a cleanup job closed two live sessions because their tab titles looked like leftovers. Fix: closing now depends only on the process state, and every close is logged. -->
