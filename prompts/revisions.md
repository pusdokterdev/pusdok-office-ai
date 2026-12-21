# Scheduled task: Revisions

Use the Notion connector, in the AI Office workspace. Follow `docs/status-flow.md`.

Find tasks with Status **Revise**, and tasks of Type **Weekly brief** with Status **Go**. Work on at most 3 per run.

For a Weekly brief at **Go** (the Boss has just decided Gate 1 or the name gate), do not wait for next Thursday: follow `prompts/weekly-brief.md`, section "Status = Go", steps 4 to 8, then continue with the next task.

For a task at **Revise**:

1. Read `Boss feedback` and the notes at the bottom of the page body ("Boss feedback (date): ...").
2. Load only the skill of the role that wrote the deliverable (for a weekly brief: editorial-feature).
3. Apply the feedback to the content under the heading **Final**. Change what the feedback asks for and leave the rest as it is. Replace the content under Final; do not add a second Final section.
4. Respect the rules that already apply: `Name permission`, `Gate 1`, Data Level. If the feedback asks for names and `Name permission` is not `Allowed`, set Status to **Name gate** instead and stop.
5. Below Final, add a heading whose text is exactly **Changelog** (any heading level) with one line: what you changed. The relay stops copying at that heading, so never put brief text under it, and never put the Changelog above Final.
6. Final self-check before you change the status: the page has exactly one heading that starts with "Final"; the brief sits directly under it and is not empty; there are no tables; no "Boss feedback" or "Changelog" text is inside the brief. Fix anything that fails.
7. Set Status to **Awaiting Boss**.

Add one **Agent Log** row per task. The relay has already saved the feedback as a proposed lesson: do not edit Lessons. Never set Approved or Archived. Never delete anything.
