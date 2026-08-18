# Task handoff — how to execute

This directory holds **one brief per task** (`T01.md` … `T29.md`).
The full spec lives in [`../PRD.md`](../PRD.md). Each brief is a **self-contained
work order** for one AI: read it, build it, verify it, mark it Done.

## Rules for the executing AI
1. Do **exactly one** task (the file you were given). Don't do others.
2. Read `../PRD.md` §5 (architecture), §12 (DoD) first; the brief points to the exact region.
3. Build **only inside `index.html`** (and `README.md` for T28). Touch the named region only.
4. The file must **open & run with no console errors** when you finish.
5. Run the brief's **acceptance criteria** + the generic DoD in PRD §12.
6. Update `../PRD.md` §13 table: move your task to **Done** and fill the **Verification note**.
7. Commit (if git) with an atomic message: `T## <verb> — <object>`.

## Order
Execute in numeric order T01 → T29. Each leaves the file working so any later AI
starts from a runnable base.
