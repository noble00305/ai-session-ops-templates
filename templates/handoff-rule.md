# Handoff rule

## When to hand off
- Threshold: <N> compactions **or** <H> hours of conversation, whichever comes first. (Ours: 3 compactions or 48 hours, tightened from 5 / 72.)
- Store these numbers in one config. The compaction hook, the periodic watcher and any reports must read the same values.

## Who gets the instruction
- Idle sessions: immediately.
- Busy sessions: at the end of their current turn. Do not interrupt a turn.
- Sessions waiting on a permission prompt or a question: skip until answered.
- Two live sessions in one folder: handle the one further over the threshold first, one at a time. Do not skip the folder.

## Limits
- Per folder: <n> handoffs per day. (Ours: 2.)
- Across all folders: <m> per day as a runaway stop. (Ours: 20.) A single global cap blocked sessions that needed a handoff.

## Closing the old session
1. The old session writes the handoff note. A script checks the required fields.
2. A new session opens in the same folder and reads the note.
3. The new session registers (name, previous name, folder, one-line job, note path).
4. Only after registration is confirmed, close the old session.
5. If any step fails, leave the old session open and write one line to an alert file.

## Never
- Never decide a session is finished from its tab title or any other display label. Check the process.
- Never close anything in a folder where the number of live sessions is higher than what your dashboard shows.

## Rollback
- Each rule change has a switch (for example an environment variable) that restores the previous behavior.
