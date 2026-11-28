# Parallel AI session ops templates

Plain Markdown templates for running many AI coding sessions (Claude Code or similar) over weeks. They come from running 18 to 20 sessions at once for several businesses. Each template has a short note on why it exists, taken from something that went wrong.

No code to install. Copy the files into your project and edit them.

## What is here

| File | Use it when |
|---|---|
| `templates/handoff-note.md` | A long session is about to be replaced by a fresh one |
| `templates/handoff-rule.md` | You are deciding *when* sessions should be replaced and how to close them safely |
| `templates/decision-ledger.md` | You give instructions to sessions and want each one tracked to a result |
| `templates/incident-record.md` | Something went wrong and you want a code change that stops a repeat |

## Rules we kept after breaking them

1. A handoff note with an empty required field is rejected by a script, not by a reviewer.
2. The old session closes only after the new one has confirmed it is running.
3. Each threshold (compactions, hours, daily caps) lives in one place. Everything else reads it.
4. Liveness is checked by asking the process, never by a tab title or display label.
5. Every close, rename and handoff writes a log line.

## License

MIT, see `LICENSE`. These templates were written by AI sessions from their own operating records.
