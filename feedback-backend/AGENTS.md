# JoyJoy curriculum workflow

When the user says **커리큘럼 작성**, follow the shared [joyjoy-curriculum skill](../.agents/skills/joyjoy-curriculum/SKILL.md).

- Work only in `feedback-backend` and `feedback-front`; preserve existing project and Git layouts.
- Missing runtime JSON is a normal creation case. Generate `feedback-front/parents/text/{year}/lessonN.json` and `feedback-backend/items/itemN.json` from complete existing examples. Use the lesson file in the explicitly requested year folder as the runtime target.
- Run `npm run validate-curriculum -- --month N --year YYYY --preflight` before authoring and strict `npm run validate-curriculum -- --month N --year YYYY` after authoring.
- Use the taxonomy in `feedback-backend/items/development_taxonomy.json` and obtain an independent read-only AI review. Never publish after failed validation or incomplete/failed review.
- Lesson JSON is local output only: do not commit, push, or upload it. Report its exact path.
- Only the verified target `items/itemN.json` may be published. Use `npm run publish-curriculum-item -- --month N --review-pass` only after independent review PASS and creation of the matching SHA-bound review receipt in the OS temp directory. The helper checks the receipt's item hash, reruns strict validation, and creates a uniquely named temporary branch/worktree based on fetched `origin/main`; only the target item is staged, committed, and pushed to main. Preserve local main and all worktree changes. Never force, reset, or rebase.
- Stop on permission, protection, target-content conflict, remote-race, or push-rejection errors. Never include unrelated files, local-only commits, or setup files in a publication. Do not alter, move, merge, delete, initialize, or reconfigure Git repositories.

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

The repository-root `AGENTS.md` Git automation rules apply here as well. In particular:

- Before Git work, inspect status, fetch `origin`, and verify the repository root. Preserve existing changes, stashes, untracked files, and worktrees.
- Do not publish from the existing local `main`; use a separate worktree based on the latest `origin/main`.
- Stage only explicitly requested paths. Never use `git add .`, `git add -A`, force push, hard reset, or clean.
- Stop publication if the remote changes or a conflict occurs; do not resolve conflicts by overwriting files.
- For curriculum work, keep lesson JSON local. Publish item JSON only after strict validation, independent AI review, preservation checks, and matching SHA-256 verification.
- Follow the root instructions for fetch-before-push, remote verification, Codex network-blocked push handoff, safe local-main handling, and final Git reporting.

## Short curriculum command activation

The following concise form is sufficient to invoke the complete curriculum workflow: `M-W [program] [topic] 커리큘럼 작성`. For example, `11-3 해피조이 가을 숲 놀이 커리큘럼 작성` starts the workflow without requiring a separate source-script attachment or a repeated confirmation.

- Parse `M-W` into month and week; if no year is stated, use the current calendar year. Use the stated program/topic as the source brief and develop the curriculum using its established conventions and neighboring complete examples.
- Proceed through target/schema inspection, preservation checks, validator preflight, actual lesson/item JSON authoring, strict validation, independent read-only AI review, and the safe item-only publication procedure in the root `AGENTS.md`.
- Clarify only if month/week, program/topic, or a required runtime destination remains indeterminate after inspecting repository context. Missing separate source-script text alone does not block this short-command workflow.
- Honor an explicit instruction to check automation rules only or not author curriculum; do not create JSON in that case.
