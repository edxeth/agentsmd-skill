# Changelog

Notable changes to the `agentsmd` skill. Pending entries sit under `## [Unreleased]`; each released section carries its tag date.

## [Unreleased]

## [1.2.0] - 2026-12-28

### Changed

- Changed the always-loaded description from a required final step of every coding task to two conditions: before a create, update or prune of an `AGENTS.md` or `CLAUDE.md`, and at the end of a coding task when the session showed a line of a loaded `AGENTS.md` to be false or the user asks to record a lesson. Observations from 21 days of sessions under the old description: the skill was opened in 156 of 531 parent sessions; the sessions of one repository made 207 `AGENTS.md` edit calls in 101 sessions; and one nested file there was 22 KB on a feature branch against 7 KB on the main branch.
- Changed the form of a Conditional rule. A new rule is a direct instruction that names its scope (`- Never edit a committed migration in packages/db/migrations.`), not a bullet that opens with its condition (`- When touching packages/db/migrations: ...`), and the rules for one kind of work go under a plain heading. An existing condition-first bullet stays until its file is rewritten for another reason. Tsuchida et al. (arXiv 2611.04367) found that agents followed a condition-first policy less often than a direct one: 64.2% against 78.0% on Claude Code with claude-opus-5, with one policy and one text per wording. See [ADR 0001](skills/agentsmd/docs/adr/0001-conditional-relevance-blocks.md).
- Changed the budgets to two ceilings: a root file at most 1,000 words and a nested file at most 1,500. Before, a nested file had 300 words against a root prune signal of 1,000. The two sources that state a size for each level give the nested file the same limit as the root or a higher one (Anthropic: under 200 lines per file; vLLM: 200 lines for the root and 300 for each nested guide), and no controlled study establishes a threshold (one vendor benchmark reports that gains reversed above about 150 lines). A file over its budget is pruned or split, and the wording is not compressed to fit; a file that allows neither stays over its budget and is reported. A limit that a check of the repository enforces replaces the two ceilings. The ceilings are hard: before, the wrap-up added a line to an over-budget file when nothing could be pruned; now it makes no edit and names the lesson as a candidate for the user.
- Changed the file-shape template: it has no "Project map" section. A file keeps the placement and boundary facts that a listing does not show, and the first worked example no longer keeps a directory list. Gloaguen et al. (arXiv 2602.11988) found that repository overviews did not bring agents to the relevant files sooner, and the Write Gate already rejected a plain listing.
- Changed the description and the wrap-up's falsification step to cover a convention that the existing code does not follow. Such a line is a conflict, not a false line: the agent edits it only when the user says that the line is outdated. Otherwise it makes no edit, and it reports the conflict in one sentence unless the line itself calls the code outdated. Xu and Wu (arXiv 2610.30571) found that agents followed an outdated instruction file over the existing code in 90.1% of choices.
- Changed the sentence on length and adherence in the Write Gate: it now names what the one controlled study of adherence and file length tested (files up to 500 lines).
- Changed the audit: a new wording, heading, or file keeps the scope of a rule, and a scope is narrowed or widened only on repo evidence that the report names.
- Changed Reporting into the one list of what the final answer says about context files: one sentence for each changed file, with the repo evidence when the scope of a rule changed, and one sentence for each thing that the skill tells the agent to report or to name for the user (a candidate, a conflict or contradiction, a blocker, a file left over its budget).

### Fixed

- Fixed two outdated runtime facts. The skill said that a nested `AGENTS.md` is injected when the agent reads a file, and that a file over 32 KB is truncated. The loader injects a nested file when any tool call names a path below the session root, including a path inside a shell command, and it delivers the file whole. Delivery is best-effort: the text arrives after the tool ran, and the loader examines a limited number of paths per call. Placement now weighs the cost of a late rule: a rule goes nested only when every trigger file sits in that subtree and a late arrival costs one corrective step, stays in root when a trigger file sits outside the subtree or when the first action can do damage that the next step cannot repair (a command with side effects, a secret read or printed), and gets a check when it must never be missed. The first worked example names the check that guards its migration ban, and its notes say on what evidence each rule keeps its scope.

### Removed

- Removed `<important if="...">` blocks from the skill, its first worked example, its README and its glossary. The form was an unmeasured hypothesis whose eval was never run, and it joins a condition to an emphasis word. ADR 0001 records the retirement.
- Removed the runtime fact about a "may or may not be relevant" caveat. It only supported the block form.
- Removed the pointer to `/writing-for-agents` for full rewrites, and that skill from the README's recommended companions. With pi-better-skills set to inject referenced skills (`PI_BETTER_SKILLS_INJECT_REFERENCES=1`), every load of this skill also loaded that skill's body, about 1,800 words, including the end-of-task check that rarely rewrites a file. Its rules on coined terms and metaphors also clash with the `technical-writing` and `unslop` skills. A full rewrite now follows this skill's own Writing style rules.

## [1.1.0] - 2026-10-21

### New Features

- **Falsify before you add**: context files now shrink as well as grow. The wrap-up re-checks every line about something the session touched, and a bundled reference scan flags paths that no longer exist. See [Wrap-up check](skills/agentsmd/SKILL.md#wrap-up-check).

### Added

- Added `skills/agentsmd/scripts/check-refs.sh`, a candidate scan the wrap-up runs on every edited context file. It lists each backticked span with a slash or an extension that exists neither from the repository root nor from the file's directory; commands pass when their first word exists, and placeholders, globs, URLs, and variables are skipped. Exit 0 means a clean scan, 1 hits, 2 usage error or unreadable input. See [Reference check](skills/agentsmd/SKILL.md#reference-check).
- Added a second worked example to [EXAMPLE.md](skills/agentsmd/EXAMPLE.md): an accreted nested file (module map, timings, an unverifiable "kept in sync" claim, a planned directory, an operator step, a stale command) pruned to three checkable lines, each removal naming the gate criterion it failed.
- Added **Trigger file** and **Checkable** to [GLOSSARY.md](skills/agentsmd/GLOSSARY.md).

### Changed

- Changed the Write Gate's six criteria without adding a seventh: Durable now rejects plans, paths nothing yet creates, and numbers that drift with hardware or time, while keeping generated, ignored, or secret files that a generator, configuration, or ignore rule accounts for; Repo-specific rejects directory listings without a placement fact, module and class inventories, dependency lists, and restated docstrings; Right-homed states that a sentence enforces nothing and an invariant gets a check the line names; Single-sourced spans READMEs, docs, docstrings, and test names, so a fact that already lives there gets a pointer or nothing; Evidence-backed becomes "Evidence-backed and checkable", so an unverifiable claim is not written.
- Changed file budgets from lines to words (`wc -w`), because a long bullet hid as one line: root near 20 bullets and 500 words, nested 1 to 10 bullets under 300 words, over 1,000 root words a prune signal, over 2,500 documentation. An over-budget file takes an addition only with a pruning pass; when nothing can go, the addition is made and reported. The full audit now has triggers: over budget, additions-only history, or a line that proved false in the session.
- Changed the audit's verification step to cover paths, tests, and identifiers, not only commands, and to grep the test suite for sentences a test pins verbatim: a pinned sentence is kept as it is or reported as a blocker, editing the test is outside the skill's scope, and no new prose pin is added on a context file.
- Changed the file-shape template: the project map lists top-level directories with the placement or boundary fact a listing does not show, not a bare listing.
- Changed the Placement table's one-off row to include the progress notes and prompts of an automation run, which are never cited as evidence.
- Changed the always-loaded description to name the new branch: a line in AGENTS.md that the session showed false.
- Renamed `skills/agentsmd/CONTEXT.md` to `GLOSSARY.md`; README updated.

### Fixed

- Fixed the end-of-task check only ever adding lines. Before, the wrap-up compared command lines with the commands that ran and listed new lessons, so dead paths, rules for directories that were only planned, drifted measurements, and paraphrases of docs stayed in context files for as long as the repository lived. Now the first wrap-up step falsifies: every line about a path, command, test, directory, or setting the session touched is confirmed against what the agent saw, a contradicted line is corrected or deleted, a line that can be neither confirmed nor refuted stays, and one false line triggers the reference scan on its file. Completion now counts a false line left standing as a miss.
- Fixed rules landing in a nested file that is never injected for the file that triggers them. Placement now starts from the trigger file (the file an agent edits or runs when the rule applies): the rule lives in the lowest context file that is in context before that edit, so a rule triggered by a root-level file goes to root under a condition even when the lesson was learned inside a subtree.
- Fixed context files written for a human reader. Agents copied the user's explanations into instructions (keyboard shortcuts, GUI actions, "ask the operator"). The writing-style rule now states that the reader is never a person: no operator steps unless the agent runs them, no tool identities or workflow narration it cannot act on, the user appearing only as decision-maker, one rule per bullet. Founder language is allowed only while it steers a product decision code cannot yet express.

## [1.0.2] - 2026-09-29

### Added

- Added a **Project scope** section. The project is the git repository containing the session start directory (`git rev-parse --show-toplevel`); the skill edits only `AGENTS.md` or `CLAUDE.md` files at or below that root. Every context file outside it is read-only unless the user's current request names it by path or name; a request to remember a fact names no file, so the agent asks which file to use and edits only after the user names one; outside any repository, the skill edits nothing. Conflict precedence and the Placement table work inside this boundary and never widen it.
- Added a **Reporting** section. The final answer mentions context files only after an edit (one sentence per changed file) or for a lesson with no home inside the project (named as a candidate for the user). With no edit and no candidate it says nothing, except when the user invoked the skill or asked for a context-file change, where one sentence explains why nothing changed. This replaces the mandatory trailing `AGENTS.md: ...` line of 1.0.1.

### Changed

- Changed the Placement row "Personal preference across repos → user-level agent config" to "Machine, tool, or personal fact that is true outside this project → no file; name it as a candidate for the user".
- Changed the audit to discover the project's context files and to report, not edit, a contradiction with a file outside the project. The wrap-up compares the project's AGENTS.md files, not every loaded file.
- Changed the runtime facts: startup loading is described as the session's start directory, every parent directory up to the filesystem root, and user-level scopes, with the note that the `<project_instructions>` tag does not show whether a file is in the project. The earlier wording named the global file `~/.pi/agent/AGENTS.md` as one of three scopes.
- Removed the writing-style allowance for first-person voice, humor, and taste in personal and global files, which the skill no longer edits.

### Fixed

- Fixed agents editing the user's global AGENTS.md without being asked. Reading the skill for a "remember this" request, agents followed the placement row that routed personal preferences to user-level configuration and wrote there; sessions started outside any repository had no boundary at all. Now the Project scope boundary applies, the uncertain-edit rule names the lesson as a candidate instead of placing it, and an explicit request that names the global file still succeeds.

## [1.0.1] - 2026-09-28

### Added

- Added a **Wrap-up check** section: at the end of a coding task the agent lists lesson candidates (command lines that differ word for word from the command that worked, a new app or package, a generated file, secret, or migration with special rules, a trap worked around, a wrong turn taken twice), runs each through the Write Gate and Placement, makes the smallest edit, and ends the final answer with one `AGENTS.md: <file>: <change and reason>` or `AGENTS.md: no change (<reason>)` line.
- Added **Manifest** to the glossary: any file at a repository or package root that names runnable commands, in any ecosystem.

### Changed

- Changed the command rule. Before, commands were the one exception to the Write Gate ("an agent cannot guess a command it has never seen; keep every command"). Now commands pass the same gate: a command that a manifest (`package.json` or `deno.json` scripts, `Makefile`, `justfile`, `Taskfile.yml`, `pyproject.toml`, `Cargo.toml`, `composer.json`, `mix.exs`, `build.gradle`) or a toolchain default (`cargo test`, `go test ./...`) already names gets no line; a command is recorded only for a fact the manifest does not show (which one to run before handoff, a required wrapper, environment variable, or service, a slow or dangerous run, no manifest entry), and that fact is its What-it-does cell. Existing command lines are kept and corrected, never deleted for brevity. The Placement root row, the Condition section, and the worked example follow the rule: `bun run dev` and plain `bun run test` left the example's command table, `bun run check` stayed with its handoff fact.
- Changed the completion criterion to cross-check every trap and every misstated command from the session, instead of every command executed.

### Fixed

- Fixed the skill not being read at wrap-up, or AGENTS.md being edited from the description alone. The description now makes the skill a required final step of every coding task, including a one-line fix, to be read before the final answer and before any AGENTS.md or CLAUDE.md edit, and states that the description is not enough to edit them correctly. The earlier description listed the lesson types and asked the agent to "invoke this skill to place it".

## [1.0.0] - 2026-08-25

First release of the `agentsmd` skill, installed with `npx skills add edxeth/agentsmd-skill`.

### Added

- Added the skill body ([SKILL.md](skills/agentsmd/SKILL.md)): `AGENTS.md` hierarchies for Pi coding agents are designed on two axes, Placement (root, nested, doc, skill, or executable check) and Condition (foundational rules bare, conditional rules behind a narrow trigger). `CLAUDE.md` is treated as the per-directory fallback name.
- Added the six-point **Write Gate** (Durable, Repo-specific, Behavior-changing, Right-homed, Single-sourced, Evidence-backed) with "no edit" as the default, commands kept as the one exception, no secret-bearing or one-off destructive command ever recorded, and package-only commands kept in the package's nested file.
- Added the **Placement** table (root, nested at the lowest directory whose descendants all need it, docs with a pointer, skill, executable check, conversation, user-level config, nowhere), the root-versus-nested rule built on on-read injection, and the one-file, one-task negative case.
- Added **Condition** forms: trigger-prefixed bullets as the portable default and `<important if>` blocks as an unvalidated hypothesis recorded in [ADR 0001](skills/agentsmd/docs/adr/0001-conditional-relevance-blocks.md), with a falsification path.
- Added the layered **file shape** template (identity, project map, commands table, conditional bullets), with no self-path in the body and no root pointer to a nested file while on-read injection is active.
- Added the **Audit and update** procedure (discover the active first-match file, classify each line, resolve contradictions, smallest coherent edit, verify commands), line budgets (root near 20 content lines, over 40 a prune signal, over 100 documentation), a completion criterion, and the pointer to `/writing-for-agents` for full rewrites with a no-search guard when it is absent; [EXAMPLE.md](skills/agentsmd/EXAMPLE.md) walks one rewrite end to end.
- Added writing style, conflict precedence (user request, nearest nested, root, default behavior), and the three tiers of uncertain edits.
- Added the verified **Pi runtime facts**: startup scopes, on-read injection of nested files (closest first, once per session, exact filename, 32 KB truncation), the first-match chain `AGENTS.override.md`, `AGENTS.md`, `AGENTS.MD`, `CLAUDE.md`, `CLAUDE.MD`, worktree shadowing, and `--no-context-files`.
- Added the glossary (Placement, Condition, Foundational, Conditional, Durable, Command), the README, and the MIT license.
