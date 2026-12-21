# Agent instructions

## Project and scope

This is a minimal, private TypeScript CLI/package starter. Keep the greeting, argument parsing and public module fixtures small and replaceable. Product-specific code belongs in generated projects, not the starter.

- `src/index.ts` is the public library fixture; `src/index.test.ts` verifies it.
- `src/cli/index.ts` is the CLI entrypoint; `src/cli/_*.ts` is its private implementation.
- `package.json` owns supported Node versions, package-manager version, scripts, package-local `#/` imports and package exports.
- `vite.config.ts` composes `tooling/format.ts`, `lint.ts`, `patterns.ts`, `tasks.ts` and `test.ts`.
- `.github/` owns CI, issue forms and the PR template.

Keep the existing exports (`.`, `./cli`, `./package.json`) and private package status unless a real project explicitly changes its public shape. Earlier template guidance against adding speculative exports does not mean these configured exports should be removed. Add or change `bin`, `files`, `types`, publishing metadata or declaration generation only when the real package contract requires them; `types` must correspond to generated declarations.

Do not introduce CLI frameworks, interactive prompt frameworks, logging frameworks, config formats, runtime schema-validation dependencies, styled terminal output, shell completion, install scripts, telemetry, auth, release/changelog automation, Changesets or npm publication into the starter without explicit scope. Keep the Node built-in `parseArgs`, `process.argv`, `console.log` and `tsx` fixture replaceable. Add command routing only once a generated project needs multiple real commands.

## Shared guidance

Read relevant files from [Skills at the reviewed revision](https://github.com/blazeshomida/skills/tree/fd5b3a903756d6b0b769b248ded59d2a6dff287a/skills), not the entire catalog. Each skill starts at `skills/<name>/SKILL.md`; follow only pertinent local references. For ChatGPT and other connector-based agents, reading these files is sufficient familiarization, not native activation. For filesystem agents, use a verified installed copy of that revision or read the source directly. No skill installer, additional package or network access is mandatory for ordinary local work.

| Task                                             | Relevant skills                              |
| ------------------------------------------------ | -------------------------------------------- |
| Planning and decisions                           | grilling, linear-planning                    |
| Architecture, interfaces and naming              | software-design                              |
| Runtime behavior, type modeling, safety          | javascript, typescript, code-safety          |
| Comments, JSDoc and examples                     | code-documentation                           |
| Behavior changes, defects and review             | testing, refactoring, debugging, code-review |
| Project setup, dependency changes and automation | project-setup, dependency-management, ci-cd  |
| Git, worktrees, PRs                              | git-commit, git-worktree, pull-request       |

Skills is the canonical reusable reference for the [reference-policy scope](https://github.com/blazeshomida/skills-private/blob/1268008a2dbf7adb23b33672825ab3c1d9b71afe/docs/migration/2026-12-14-authority-transition.md) approved on December 14, 2026. The pinned document records the reviewed proposal; the owner subsequently approved its first sixteen dispositions. Local requirements, explicit exceptions, existing release engines and actual verification/authorization gates retain precedence. Do not introduce or change commit parsers, release automation or publication behavior merely to adopt reference guidance. If shared guidance is unavailable, follow the local essentials and report material gaps. Reference reading is familiarization, not proof of native activation or improved agent behavior. Keep private resources within authorized access.

## Local engineering rules

- Prefer cohesive verticals, `index.ts` public boundaries, and `_`-prefixed private files/directories. Do not deep-import another vertical's private implementation. Keep types and tests near their owner. For shared extraction, require at least two real callers with a common contract and reason to change; occurrence count alone is insufficient. Keep shared ownership and names meaningful.
- Preserve strict TypeScript and all current checks in `tsconfig.base.json`, including `verbatimModuleSyntax`, the ES2022 target/lib and the extra correctness and unused checks. Raise the target/lib only for supported runtime changes or suitable polyfills. Keep aliases package-local.
- Do not use `any` or broad assertions to bypass errors. Fix source types, validate/narrow untrusted boundaries, and use type-only imports/exports when appropriate. Prefer interfaces for object contracts, named public types, explicit exported return types and `satisfies` for config/lookup maps. Do not suppress actual type or lint failures.
- Preserve existing package manager, Vite+ workflow and intentional version choices. Inspect existing utilities before adding dependencies; explain real needs and update lockfiles consistently. Keep the starter's dependencies minimal.
- Preserve the local lint configuration: Node environment, correctness/suspicious errors, performance warnings, type-aware linting/type checking and Vitest rules for tests. Formatting owns the `#/` import group and sorted package scripts. Actual config, not duplicated option lists here, defines the effective settings.
- Use `src/**/*.test.ts` for colocated, behavior-focused tests. Use the smallest reliable check and verify broader readiness for meaningful changes.
- Generated files and output are owned by their commands. Preserve `dist`, `.output`, `coverage`, `.vite` and `.vite-temp` exclusions. When changing generated outputs, review `tooling/patterns.ts` and task outputs; exclude both output directories and their contents from relevant task inputs. Keep formatting uncached. Do not manually edit or commit generated output unless explicitly required.
- Do not revert user changes, add unrelated work, expose credentials, commit private `.env` files or print sensitive values. Use nonsecret `.env.example` values when needed.

## Worktree and Git workflow

Use sibling worktrees at `{repo}.worktrees/{slugified-branch}` (replace branch-name slashes with hyphens). Keep the main checkout at the repo root, never nest worktrees within it, and verify branch/path ownership before editing, committing or rebasing. Do not force changes over another checkout.

Use cohesive PRs and meaningful commits, with scoped titles `tag(scope): gitmoji title` and intent-matched Gitmoji bullets for substantive commit bodies. Follow the accepted Skills commit/PR reference rules and local overrides. Prefer rebase integration; no unauthorized commit, push, merge, publication, history rewrite or branch/worktree cleanup. Run the applicable checks and inspect `git status --short` before staging specific authorized files. Include sample CLI output when behavior changes and report actual verification, risks and required follow-ups.

## Commands and verification

Use Vite+ and existing package scripts; `vpr` is shorthand for `vp run`.

| Task                   | Command                   |
| ---------------------- | ------------------------- |
| Install                | `vp install`              |
| Run fixture            | `vpr dev`                 |
| Run with arguments     | `vpr dev -- --name Blaze` |
| Format                 | `vpr fmt`                 |
| Lint                   | `vpr lint`                |
| Format/lint/type check | `vpr check`               |
| Tests                  | `vpr test`                |
| Package                | `vpr pack`                |
| Full readiness         | `vpr ready`               |

For most changes run `vpr fmt` and `vpr ready`; for source behavior run focused `vpr test` as appropriate before readiness. For type/lint, package task or CI changes run readiness. For documentation-only changes run `vpr fmt` and inspect the diff. Do not claim a check passed if it was skipped, unavailable or blocked.

The Ready workflow runs `vp run task:ready` on Node 24. It restores `node_modules/.vite`, `node_modules/.vite-temp`, `dist` and `.output`; do not split or change CI steps/cache ownership without a demonstrated need. Preserve the intended package output and consumer imports.

Report what changed, exact checks/results, missing evidence and follow-up before merge or release.
