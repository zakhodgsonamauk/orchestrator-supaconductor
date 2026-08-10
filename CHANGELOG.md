# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [3.8.5] - 2026-08-10

### Bug Fixes

- **Update check reported downgrades as updates** — `hooks/session-start.sh` compared the latest published GitHub Release against the local `plugin.json` version with `!=`, so any mismatch produced an "UPDATE AVAILABLE" banner, including a local build that was *ahead* of the last published release. Running 3.8.4 against a 3.8.3 release announced "SupaConductor v3.8.3 is available (you have v3.8.4)" and instructed the agent to tell the user to update. The check now compares dot-separated components numerically and warns only when the remote release is genuinely newer, ignoring any pre-release suffix, and stays silent when the local version cannot be determined.

## [3.8.4] - 2026-08-10

### Bug Fixes

- **Commands shadowed same-named skills, making 13 skills unreachable** — thirteen files in `commands/` shared a name with a skill, and the command won the name lookup, so `Skill` with any of those names loaded the command file instead. For six of them the entire body was `Invoke the orchestrator-supaconductor:<name> skill`, a self-reference that returned no usable instructions: `Skill(orchestrator-supaconductor:brainstorming)` reported success and delivered nothing. This also silently defeated the `FIRST ACTION — load your skill` blocks added in 3.8.3, because five of the nine agents told to call `Skill` with their own name (`loop-planner`, `loop-executor`, `loop-fixer`, `loop-plan-evaluator`, `loop-execution-evaluator`) resolved to a ~2KB command summary rather than the 6-10KB authoritative skill — the exact thin-and-diverged failure that fix was meant to end. The six shim commands are deleted (the non-colliding `brainstorm`, `execute-plan` and `write-plan` aliases remain). The other six had their unique content merged into the paired skill before deletion: each skill gains an "Invocation and Dispatch Authorization" section, the machine-readable `VERDICT:` output block and the `.message-bus/events/*.event` completion line, with `go` also gaining its no-arguments resume rule, full agentic / human-in-the-loop decision lists, end-to-end walkthrough and Related links, and `loop-execution-evaluator` gaining the `fix_cycle_count >= 5` completed-with-warnings rule. `commands/cto-advisor.md` is renamed to `commands/cto-plan-review.md` rather than merged, because it is a plan-review workflow invoking the `cto-plan-reviewer` skill while the same-named skill is a general CTO frameworks toolkit — two different documents. All twelve deleted commands were `model: inherit`, so no model override is lost.

### Notes

- The dispatch-authorization wording introduced in 3.8.3 said "the user invoked this command". In the merged skills it now covers both entry points, since a skill is reached through agent dispatch as well as direct invocation.

## [3.8.3] - 2026-08-03

### Bug Fixes

- **Stale Claude Code tool names** — skills, commands and agents told agents to call tools that no longer exist in Claude Code 2.1.x, so orchestration silently degraded to narration. `Task(...)` is now `Agent(...)` (33 call sites across 11 files; the `subagent_type` / `description` / `prompt` / `run_in_background` parameters are unchanged), and `TodoWrite` is now `TaskCreate` / `TaskUpdate` (14 sites, with graphviz node labels updated in both declarations and edges). Also fixed prose corrupted by an earlier find/replace (`read_file the following files`, `write_file a comprehensive spec`) and a `~/${CLAUDE_PLUGIN_ROOT}/skills` reference that expanded to a nonsense path.
- **`business-docs-sync` was never registered** — the skill had no YAML frontmatter, so Step 5.5 (`BUSINESS_DOC_SYNC`) never triggered on its own even though `loop-executor` and `loop-execution-evaluator` reference it. Added `name` and `description`.
- **Six agents could not invoke skills at all** — `board-meeting`, `ceo`, `cmo`, `cto`, `ux-designer` and `name-picker` have exhaustive `tools:` allowlists and none listed `Skill`. All six also listed `Task`, a name that no longer resolves, so their dispatch capability granted nothing either; `board-meeting` was allowlisted for `Read`/`Write` only while its body instructs it to dispatch five directors in parallel. `Task` is replaced with `Agent` and `Skill` is added. The allowlists are deliberately kept rather than dropped, because the four advisors advertise "Advisory only — does not modify code" and removing the allowlist would have granted them `Write`, `Edit` and `Bash`.
- **Agent definitions never loaded their paired skill** — only 2 of 15 referenced a skill at all. `agents/loop-planner.md` is 112 lines with no occurrence of "skill" while `skills/loop-planner/SKILL.md` is 337, so each loop agent ran a thin, diverged summary and never loaded the authoritative spec. Added a `FIRST ACTION — load your skill` block to the nine agents that have a corresponding skill.
- **Dispatch went through a nested CLI process** — the orchestrator mandated spawning `claude --print "/orchestrator-supaconductor:..."` via Bash. A nested CLI gets no shared context, re-authenticates, routinely exceeds the Bash timeout, and fails outright when the orchestrator is itself a subagent — while `skills/conductor-orchestrator/SKILL.md` dispatched in-process, leaving two contradictory mechanisms in one plugin. All 18 `claude --print` sites now use the `Agent` tool. `invoke_superpower` is split into `prepare_superpower` (build and validate only) and `validate_superpower` (runs on the dispatched agent's verdict). Model resolution via `scripts/resolve-model.sh` is unchanged; `inherit` now means omitting `Agent`'s `model` field.
- **Dispatch requests were never stated** — agents running under Claude Code's Opus 5 prompt bundle carry a standing instruction not to use the subagent tool unless the user requested it. That instruction is conditional, and a Conductor run satisfies its exemption, but nothing in this plugin said so, so agents read only the caution and quietly did the work themselves. Added a `Dispatch authorization` block to 31 user-invocable commands, 9 dispatching agents and 9 dispatching skills recording that the user's invocation is the request. The gate is also model-scoped, so steps resolved to a non-Opus model never see the instruction.

### Notes

- `.release-please-manifest.json` had been stranded at `3.8.0` while `plugin.json` moved to `3.8.2`; it is now back in sync.

## [3.8.0] - 2026-07-15

### Features

- **Configurable model selection** — models are no longer hardcoded per command. Set `models.planning` / `models.execution` and per-command `models.overrides` in `conductor/config.json`, or `/use-models <plan>+<exec>` for the session. Resolved by a new jq-free `scripts/resolve-model.sh` (precedence: command pin > session overlay > role default > `inherit`). All agent/command frontmatter now uses `model: inherit`, so interactive commands follow your session model (e.g. run on Fable without being forced to Opus). The orchestrator's dispatch resolves the model via the resolver instead of hardcoded `--model` flags. `scripts/setup.sh` now scaffolds `config.json` with a `models` block.
- **Model-availability fallback** — the resolver now probes a configured Claude model once per run and falls back to the running session model (`inherit`) when it can't be selected (e.g. an Ollama backend), instead of erroring. New `models.force_session_model` flag forces the session model and skips probing. Defaults changed to planning=`inherit` / execution=`sonnet`. `/use-models` gained persistent config subcommands (`set-default`, `pin`, `unpin`, `force`) and there is a new `/use-models-help` reference card. The orchestrator sets a per-run `CONDUCTOR_PROBE_CACHE` so probes re-run each orchestration.

## [3.7.0] - 2026-04-03

### Features

- **Board of Directors fast-path** — Routine tracks now use a single structured Opus call (`collapsedBoardEval`) that evaluates all 5 board perspectives (architecture, product, security, operations, UX) at ~1/10th the cost of the full multi-agent deliberation. Full 5-agent board is reserved for genuinely high-stakes decisions: production deploys, security architecture changes, breaking API changes, and data-loss migrations.
- **Plan revision loop guard** — Added `plan_revision_count` tracking with a configurable limit (default 3, set via `max_plan_revisions` in `conductor/config.json`). Prevents infinite PLAN→EVALUATE_PLAN cycles when a board or evaluator repeatedly rejects a plan. At the limit the track completes with warnings instead of looping forever.
- **Execution state reconciliation on resume** — New `reconcileProgress()` utility reconciles `plan.md` `[x]` checkboxes against `metadata.json` `tasks_completed` before resuming an interrupted execution. Treats plan.md as the source of truth and uses file modification timestamps to skip the check when already in sync. Prevents completed tasks from being re-executed or skipped after a session crash.

### Bug Fixes

- **Atomic file lock for message bus** — `acquire_lock` previously used a non-atomic check-then-write pattern (TOCTOU race). Replaced with `fcntl.flock(LOCK_EX | LOCK_NB)` on a dedicated `.lock_mutex` file (opened in append mode to avoid truncation). Two parallel workers can no longer simultaneously acquire the same lock. `init-bus.py` now creates the mutex file during bus initialization.
- **Bounded knowledge injection** — Knowledge Manager now scores each pattern and error entry by keyword overlap with the track spec, returns only the top-3 highest-scoring matches, and caps total output at 500 tokens. Prevents unbounded context growth as the `conductor/knowledge/` base accumulates across many completed tracks.

### Maintenance

- Remove redundant "Red Flags", "Common Rationalizations", and "Real-World Impact" sections from `systematic-debugging` skill. The procedural guidance in The Iron Law and the Four Phases already covers all cases. (297 → 246 lines)
- Correct the Evaluate-Loop table in README: the Fix step allows up to 5 fix cycles and up to 3 plan revisions (not "max 3 cycles" as previously stated).

## [3.6.0] - 2026-03-27

### Features

- **New `/plan-sprint` command** — Takes a list of features and creates fully planned tracks in parallel. Spawns one agent per track for concurrent spec + plan generation. Analyzes inter-track dependencies and priority ordering.
- **`/new-track` now generates plan.md** — Tracks are created with spec, plan, AND metadata in one step. Calls loop-planner internally so tracks are immediately ready for execution.
- **TDD bite-sized task format in loop-planner** — Plans now include exact file paths, complete code, failing test → implement → verify → commit steps. Inspired by the writing-plans skill.

### Refactoring

- **Unified planning system around conductor tracks** — All superpowers skills (`writing-plans`, `brainstorming`, `subagent-driven-development`, `requesting-code-review`) now save artifacts to `conductor/tracks/{track_id}/` instead of the old `docs/plans/` path. Eliminates the two-system fragmentation.
- **`writing-plans` no longer auto-executes** — Saves plan to track dir and HALTs. Execution is a separate user action via `/implement` or `/go`.

## [3.5.0] - 2026-03-27

### Features

- **New `/close-track` command** — Single command to finalize a track: runs quality gate, updates metadata.json/tracks.md/index.md, commits conductor state, and delegates git branch handling. Supports `--force` flag for abandoned tracks.

### Bug Fixes

- **Prevent `/setup` from auto-executing tracks** — Setup command now has explicit HALT boundary and scope constraint so it stops after scaffolding and planning instead of proceeding to execute tracks

## [3.4.0] - 2026-03-27

### Features

- **Rewrite /setup as full interactive project initialization** — /setup now analyzes the project, generates a PRD, and populates a full development sprint automatically
- **Configurable mode — agentic vs human-in-the-loop** — Users can switch between fully autonomous operation and step-by-step collaboration
- **Fully agentic plugin** — All commands now run autonomously without prompting the user for questions mid-execution
- **Explicit model declarations on all 32 commands** — Opus for planning, Sonnet for execution to optimize token usage and cost
- **Version detection on session start** — Claude now detects the running SupaConductor version and checks for available updates via GitHub

### Bug Fixes

- **Mode-aware executing-plans and finishing-a-development-branch** — These skills now respect the configured agentic/human-in-the-loop mode
- **Add missing name: fields and create 2 missing command wrappers** — Fixed registration gaps found during testing
- **Resolve 6 dead endpoints found during pressure testing** — Eliminated broken references across the plugin

### Documentation

- Rewrite README for non-tech users with clearer onboarding
- Add changelog automation via release-please and GitHub Actions config

## [3.3.1] - 2026-03-12

### Features

- Rebrand to SupaConductor and standardize tool/command structure

### Bug Fixes

- Flatten command structure and fix slash command registration
- Rename marketplace to avoid recursive cache on Windows
- Remove reddit replies from repo, update outdated README diagrams

### Documentation

- Update install command with new marketplace name

## [3.3.0] - 2026-02-19

### Bug Fixes

- **Board decisions now persist to files** — Board meetings write `resolution.md` and `session-{timestamp}.json` to the message bus after every deliberation. Decisions survive across sessions instead of disappearing after the conversation ends.
- **Superpowers skills aligned with Conductor paths** — `writing-plans` and `executing-plans` skills now have explicit Conductor Integration sections. When the orchestrator invokes them with `--output-dir`, `--spec`, `--plan` parameters, they write to the correct track directory instead of `docs/plans/`. Standalone usage still works as before.
- **Executing-plans autonomous mode** — When invoked by the Conductor orchestrator, `executing-plans` now runs all tasks continuously without stopping for human feedback between batches of 3. The batch-and-review workflow remains available for standalone use.
- **Context flooding mitigation** — Added "Concise Agent Returns" rule to the orchestrator: all dispatched agents must write detailed output to files and return only a one-line JSON verdict. Added Output Protocol sections to `loop-execution-evaluator`, `loop-executor`, `task-worker`, and `parallel-dispatcher` agents.
- **task-worker can now spawn sub-agents** — Added `Task` tool to task-worker's toolset and a Parallel Decomposition section for complex tasks with 3+ independent sub-components.
- **Context-loader enforcement rules** — Added mandatory size checks (>500KB partial read, >1MB skip entirely), tier limits (stop after Tier 1-3), no loading completed tracks, and a 15-file maximum per context load.
- marketplace.json author field must be object, not string
- Remove unrecognized bundledDependencies from plugin.json
- Restructure commands to flat format for proper Claude Code plugin standard

### Features

- **Knowledge layer documentation** — Added `docs/parameter-schema.md` (superpower invocation parameters) and `docs/checkpoint-protocol.md` (how superpowers update metadata.json for state tracking and resumption).
- **Retrospective dispatch at track completion** — Orchestrator now runs a retrospective agent after completing a track, extracting reusable patterns to `conductor/knowledge/patterns.md` and error fixes to `conductor/knowledge/errors.json`.

### Documentation

- Redesign README with generated diagrams and visual architecture
- Add FAQ section covering token usage, tool compatibility, and cost
- Add marketplace install option, fix command names to /conductor:subcommand format

## [3.1.0] - 2026-02-17

### Features

- Initial Conductor Superpowers plugin
- Bundle superpowers v4.3.0 (MIT) — fully self-contained plugin

### Documentation

- Add README, LICENSE, and .gitignore for public release
