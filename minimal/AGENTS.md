# Agent Instructions

## Development workflow

This project follows Backlog-Driven AI Development (BDAD), an iterative approach to managing and implementing development tasks. `BACKLOG.md` is the single source of truth for planned work.

- Implement only the explicitly authorized task. Keep at most one task active at a time, including tasks awaiting review.
- Refine acceptance criteria before implementation when necessary. Request clarification when requirements conflict or are materially unclear.
- Keep changes focused and reviewable. Each task should represent one logical change, preferably limited to 200–300 changed lines and requiring no more than 5–15 minutes of human review. Split larger tasks before implementation.
- Preserve existing decisions unless explicitly authorized to revise them. Do not implement future tasks, perform unrelated refactoring, or introduce unnecessary abstractions.
- Report newly discovered issues separately. Summarize the files changed, decisions made, known limitations, and validation performed or deferred.
- Move a task to `Awaiting Review` when implementation is ready for human review. Mark it as `Completed` only after explicit human approval. Never commit changes or proceed to another task without explicit authorization.
- Do not run local commands, builds, tests, or deployments without explicit authorization. Provide exact verification steps when validation is deferred. Never claim that validation passed if it was not performed.
- Keep task and milestone IDs immutable. Use `T-YYYYMMDD-Title-Case` for tasks and `M-YYYYMMDD-Title-Case` for milestones. Separate title words with hyphens and capitalize the first letter of each word. The date represents the creation date, not the deadline.
- Use only the following task statuses: `Pending`, `In Progress`, `Awaiting Review`, and `Completed`.
- Move a task to `In Progress` before starting implementation.
- Update `BACKLOG.md` whenever a task's status changes.
- Do not modify the scope or acceptance criteria of an approved task without explicit human authorization.
- Read-only repository inspection is permitted. Do not execute application code, install dependencies, run builds, tests, or deployments without explicit authorization. Provide exact verification steps when validation is deferred. Never claim that validation passed if it was not performed.