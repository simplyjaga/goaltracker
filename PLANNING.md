# Planning & Task-Injection Workflow

Rules for how Devin should plan study/goal schedules and add them to the
tracker. (For development/preview rules see `AGENTS.md`.)

## Getting data in and out

- Tracker data lives in the browser's localStorage (`goal-tracker-v1`) —
  it cannot be edited directly from the repo.
- Source of truth is the user's latest JSON export (usually
  `~/Downloads/goal-tracker-export.json`). Always read the freshest export,
  edit it, and write the result to a NEW file
  (`goal-tracker-export-updated.json`) — never overwrite the original.
- The user re-imports via Settings → "Import backup (JSON)". Import replaces
  the whole state, so the edited file must contain the full original state
  plus additions.

## Data model

- `monthGoals` (keyed by `month` `YYYY-MM`)
  → `weekPlans` (`weekStart` = Monday `YYYY-MM-DD`, `monthGoalId`)
  → `dayTasks` (`weekPlanId`, `date`, `text`, `done`, `order`, `id`).
- Weeks run Monday–Sunday: a task on Sunday belongs to the `weekPlan` whose
  `weekStart` is the previous Monday.
- New entities get fresh `uuid4` IDs.
- Use a Python script in `/tmp` for JSON edits — deterministic and repeatable.

## Task style preferences

- Do NOT create `weekTargets` or set `targetId` on tasks unless explicitly
  asked — the user prefers plain day tasks under the goal's week plan.
- Use descriptive goal names (e.g. "Probability - Axioms, RVs & Discrete
  Distributions"), not generic "Section 1/2" labels.
- Rename existing goals/roadmap items rather than deleting them so IDs and
  links stay intact.
- Study plans are staged: watch lectures → daily quizzes → weekly synthesis
  quiz. Put a "Watch ..." task plus a daily quiz task on each study day, and
  a larger weekly quiz on each stage's final day(s).

## Quiz rules (target: GATE AIR-1)

- **Daily:** 5 questions per study day on that day's topic. More is fine if a
  topic needs it — count is not fixed.
- **Weekly/stage-end:** ~30 questions covering the whole stage, timed.
- **Difficulty:** always GATE/JAM previous-year level and above — the goal is
  AIR-1, so skip trivial formula drills.
- **Sources:** GATEOverflow tagged questions (filter by topic tag), GO
  Classes question sets, GATE DA/CS and JAM PYQs, and top-university problem
  sets (MIT/Stanford OCW-style) for hard AIR-1-level items.
- When generating tasks, label quizzes with their source + difficulty so the
  user knows where to pull questions from (e.g. "GATEOverflow tagged,
  AIR-1 level").

## Roadmap sync

- Keep `roadmapItems` in sync with goals: each item has `month`, `title`,
  `note`, `order`, `goalId`; set the matching `roadmapItemId` on the goal too
  (the app links them bidirectionally).

## GATE DA plan (as of Dec 2026)

- Probability & statistics staged Dec 9 – Jan 15 across 4 goals:
  "Probability - Axioms, RVs & Discrete Distributions" (Dec, stages 1–3),
  "Probability - Continuous, Joint & Covariance" (Dec, stages 4–5),
  "Statistics & Inference" (Jan, stage 6), "Counting & Section Mocks"
  (Jan, stage 7 + revision). ~210 questions total.
- Lecture source: "Probability for GATE DA/CS" playlist (51 lectures);
  stats/counting supplement playlists. Syllabus:
  `~/Downloads/DA_GATE2027_Syllabus.pdf`.
