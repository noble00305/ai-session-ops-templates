# Decision ledger

One line per instruction or decision. Append only; correct with a new line that points to the old one.

| # | Date | Decision (what will be done) | Responsible session | Judge on (date) | Judge by (what number, from where) | Evidence path | Status | Result |
|---|---|---|---|---|---|---|---|---|
| 1 | YYYY-MM-DD | | | YYYY-MM-DD | | | open | |

## Rules
- Every line has a judge date and a measurable pass line written **before** the work starts.
- "Done" needs an evidence path that exists. A document saying it will be done is not evidence.
- A daily check lists: instructions missing from the ledger, lines with no evidence file, lines past their judge date with an empty result.
- Corrections are new lines ("line 42 was wrong because ..."), so the history of mistakes stays readable.

<!-- Why this exists: instructions given in chat got lost after compactions, and some were "done" only in a planning document. -->
