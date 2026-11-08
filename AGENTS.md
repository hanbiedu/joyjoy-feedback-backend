# JoyJoy curriculum workspace

The command **커리큘럼 작성** invokes `.agents/skills/joyjoy-curriculum/SKILL.md`.

Work only in `feedback-backend` and `feedback-front`. Missing runtime JSON is a normal creation case. Runtime targets are `feedback-front/parents/text/{year}/lessonN.json` and `feedback-backend/items/itemN.json`; use the lesson file in the explicitly requested year folder.

Run validator preflight before authoring and strict validation after both target files exist. Use the actual taxonomy and obtain an independent read-only AI review. Never publish after a failed validation or incomplete/failed review.

Lesson JSON is local output only: never commit, push, or upload it. Only the verified target item JSON may be published, through `npm run publish-curriculum-item -- --month N --review-pass`, after a matching local AI review receipt is present in the OS temp directory. The publisher verifies the receipt against the current item hash, revalidates, then uses a temporary branch and worktree based on fetched `origin/main`; it commits and pushes only the target item. Preserve local main and all local changes. Stop on ambiguous ownership, GitHub permission/protection issues, remote target changes, extra files, conflicts, or push rejection. Never force, reset, rebase, or change Git structure.


## Curriculum authoring rules

- Requests that name a month, week, program, or topic for a curriculum must result in creating or editing the actual JSON files.
- Inspect the existing JSON schema and a neighboring week's example before authoring.
- Write `lessonN.json` `todayLesson.default` as a parent-facing Korean past-tense activity summary.
- Write the introduction, development, and closing lesson script in `scriptHtml`.
- Teacher dialogue addresses one child, Joy, informally in Korean.
- Preserve the existing HTML structure and line-break conventions.
- Write observation items in `itemN.json` based on actions present in the lesson activities.
- Observation domains may only be `cognition`, `social`, `sensory`, or `motor`.
- Usually write five observation items, with eight choices per item; follow a stricter existing validator schema when it requires a different item count.
- Use the existing validator and independent AI review process.
- Save lesson files locally only; never upload them automatically.
- Publish only the item file, and only after validation and AI review PASS.
- Do not change other weeks or Cheokcheok Joy data.
- If an error occurs, do not report success.

## Git automation rules

Apply these rules to every Git task in this repository:

- At the start, inspect `git status` and run `git fetch origin`; confirm the actual repository root with `git rev-parse --show-toplevel`.
- Protect all pre-existing uncommitted changes, stashes, untracked files, and separate worktrees. Do not overwrite or remove them.
- If local commits are absent from the remote, do not merge them automatically.
- Never commit or push directly from the existing local `main`. Create a separate worktree based on the latest `origin/main` for changes that will be published.
- Limit changes and commits to files explicitly requested. Stage paths individually; never use `git add .` or `git add -A`.
- Never use `git push --force`, `git reset --hard`, or `git clean`.
- Fetch immediately before pushing. If the remote commit changed since the work was based on it, stop automatic push and report the change.
- On conflicts, preserve both sides and stop for review; never overwrite a conflicted file by assumption.

### Curriculum Git workflow

- Keep `lessonN.json` local; never commit, push, or upload it.
- Publish `itemN.json` only after the strict JSON validator and an independent AI review both PASS.
- Verify existing curriculum data is preserved and no non-target file is included in the commit.
- Run the project's strict validator and verify that the SHA-256 reviewed by AI matches the exact item file being published.

### GitHub publication and local main

1. Confirm the latest `origin/main` before starting.
2. Make requested changes in a separate worktree based on that revision.
3. Validate the change and commit only requested files.
4. Run `git fetch origin` immediately before push.
5. Push normally only if `origin/main` has not changed; never force push.
6. After a successful push, verify the remote commit.
7. If Codex network policy blocks push, preserve the validated commit and provide the exact PowerShell commands for the user to push it.
8. After push, check whether existing local `main` is synchronized with `origin/main`. Do not automatically synchronize local `main` when it is unsafe; report why and any manual step needed.

### Git task reporting

Report the files changed, tests and validation, commit hash when applicable, push result, local `main` versus `origin/main` status, and remaining manual steps. If this request explicitly prohibits commit or push, do neither and state that clearly.

## Short curriculum command activation

Treat a concise request in the form `M-W [program] [topic] 커리큘럼 작성` (for example, `11-3 해피조이 가을 숲 놀이 커리큘럼 작성`) as a complete instruction to start the curriculum automation workflow. Do not require the user to repeat the phrase `커리큘럼 작성`, provide a separate source-script document, or restate information already present in the request.

- Parse `M-W` as month `M`, week `W`, and use the current calendar year when no year is specified. Do not infer a different year from stale files or Git history.
- Treat the program and topic in the command as the source brief. Develop the lesson content from that brief, the requested program's established conventions, and neighboring complete curriculum examples; do not stop solely because a separate script was not attached.
- Immediately run the established workflow: inspect target paths/schema and neighboring examples, preserve existing data, run validator preflight, create or update the actual lesson and item JSON, run strict validation, and obtain independent read-only AI review. Keep lesson JSON local. Publish only the verified item JSON under the existing Git safeguards.
- Ask a focused clarification only when the month/week, program/topic, or required runtime target cannot be determined from the request and repository context. A short command by itself is not a reason to stop.
- If the user explicitly limits the task to checking rules or forbids curriculum authoring, perform only that requested check and do not create curriculum JSON.
