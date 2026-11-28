# JoyJoy curriculum workspace

The command **커리큘럼 작성** invokes `.agents/skills/joyjoy-curriculum/SKILL.md`.

Work only in `feedback-backend` and `feedback-front`. Missing runtime JSON is a normal creation case. Runtime targets are `feedback-front/parents/text/{year}/lessonN.json` and `feedback-backend/items/itemN.json`; use the lesson file in the explicitly requested year folder.

Run validator preflight before authoring and strict validation after both target files exist. Use the actual taxonomy and obtain an independent read-only AI review. Never publish after a failed validation or incomplete/failed review.

Lesson JSON is local output only: never commit, push, or upload it. Generate and strictly validate the requested item JSON, obtain an independent AI review PASS, and verify that its OS-temp review receipt matches the item JSON SHA-256. This repository has no `publish-curriculum-item` npm command or Git publication helper. After those checks pass, provide the item path and exact manual Git commands; the user performs the commit and push from `main`, staging only the requested item JSON. Never force-push, reset, or clean the repository.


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

- The canonical working path is `E:/한비에듀/feedback-clean`. Do not modify the existing `E:/한비에듀/feedback` folder.
- Use the `main` branch only. Do not create or use another branch, worktree, or temporary repository.
- At the start of work, run `git pull --ff-only origin main`. If synchronization fails, stop the task without making changes.
- Limit changes and commits to files explicitly requested. Stage each requested path individually; never use `git add .` or `git add -A`.
- Never force-push. Do not reset or clean the repository.
- After a successful push, verify that local `HEAD` and `origin/main` point to the same commit.

### Curriculum Git workflow

- Keep `lessonN.json` local; never commit, push, or upload it.
- For a request to push `itemN.json`, commit and push only that requested item file.
- Publish `itemN.json` only after the strict JSON validator and an independent AI review both PASS.
- Verify existing curriculum data is preserved and no non-target file is included in the commit.
- Run the project's strict validator and verify that the SHA-256 reviewed by AI matches the exact item file being published.

### Git task reporting

Report the files changed, validation result, commit hash when applicable, push result, and whether local `HEAD` matches `origin/main`. If this request explicitly prohibits commit or push, do neither and state that clearly.

## Short curriculum command activation

Treat a concise request in the form `M-W [program] [topic] 커리큘럼 작성` (for example, `11-3 해피조이 가을 숲 놀이 커리큘럼 작성`) as a complete instruction to start the curriculum automation workflow. Do not require the user to repeat the phrase `커리큘럼 작성`, provide a separate source-script document, or restate information already present in the request.

- Parse `M-W` as month `M`, week `W`, and use the current calendar year when no year is specified. Do not infer a different year from stale files or Git history.
- Treat the program and topic in the command as the source brief. Develop the lesson content from that brief, the requested program's established conventions, and neighboring complete curriculum examples; do not stop solely because a separate script was not attached.
- Immediately run the established workflow: inspect target paths/schema and neighboring examples, preserve existing data, run validator preflight, create or update the actual lesson and item JSON, run strict validation, and obtain independent read-only AI review. Keep lesson JSON local. Publish only the verified item JSON under the existing Git safeguards.
- Ask a focused clarification only when the month/week, program/topic, or required runtime target cannot be determined from the request and repository context. A short command by itself is not a reason to stop.
- If the user explicitly limits the task to checking rules or forbids curriculum authoring, perform only that requested check and do not create curriculum JSON.
