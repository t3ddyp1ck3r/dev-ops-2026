# Meeting 4 — Student activity sheet

**Topic:** Compose networking, DB failure diagnosis and restore

**Time:** 180-minute meeting including a 10-minute break. Follow the facilitator's staged instructions; do not attempt later meetings early.

**Files to use now:** `lab/compose.yaml`, `lab/.env.example`, `lab/app.py`, `lab/README.md`

**Do not use yet:** files assigned to subsequent meetings in `LAB-ROADMAP.md`. Work from the `lab/` directory unless the workbook explicitly says **Ubuntu VM** or **GitHub UI**.

## Your task

1. Start Compose and verify /db-time returns database_time. 2. Predict what DB_HOST=localhost means inside the web container; temporarily set it, recreate only web and compare /health versus /db-time. 3. Restore DB_HOST=db. 4. Add a test row inside MySQL; recreate db without deleting the volume. 5. Make a logical dump and restore it to a separate restore_exercise database. 6. Read the restored row.

## Submit this evidence

both endpoint results in failed configuration; recovered DB result; row retained after recreate; successful query in restore_exercise. Label each item with the step it proves. A screenshot of a green check without the relevant artifact or behaviour is insufficient.

## Completion criteria (visible to students)

10 points: healthy DB route 2; localhost diagnosis 2; repair 1; volume persistence 2; row restored in separate database 3. Passing ≥8/10; a dump alone does not count as restore.

## When stuck

Record the command or action, expected result, actual result, and your next discriminating check. Do not conceal failures; a well-diagnosed fault can demonstrate more understanding than an unexplained success.
