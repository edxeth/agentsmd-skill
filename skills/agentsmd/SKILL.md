---
name: agentsmd
description: >-
  Read this SKILL.md before you create, update, or prune any AGENTS.md or
  CLAUDE.md, root or nested: this description is not enough to edit them
  correctly. Also read it at the end of a coding task when the session showed
  a line of a loaded AGENTS.md to be false, such as an option that the tool
  rejects or a path that does not exist, or showed a convention there that the
  existing code does not follow, and when the user asks to record a lesson.
---

# agentsmd

Design and maintain `AGENTS.md` instruction hierarchies for Pi coding agents.

Every instruction has two axes:

- **Placement** — where it lives: root `AGENTS.md`, nested `AGENTS.md`, doc, skill, or executable check.
- **Condition** — when it applies: Foundational rules (nearly every task in scope) stay bare; Conditional rules name their scope.

Treat `AGENTS.md` as a versioned operating contract for future agents: exact commands, validation gates, directory boundaries, generated-file and secret rules, package-manager facts, known traps. Use the smallest durable instruction that prevents a future mistake. Notice durable lessons while you work; record only what stays true. The reader is always an agent: a sentence an agent cannot act on does not belong.

Per directory, Pi treats `CLAUDE.md` as a fallback when no `AGENTS.md` exists. Apply the same discipline to whichever name a repo uses.

## Project scope

The project is the git repository that contains the session start directory. Find its root with `git rev-parse --show-toplevel`. This skill edits only `AGENTS.md` or `CLAUDE.md` files at or below that root. When the start directory is in no git repository, there is no project, and this skill edits no file.

Every context file outside the project is read-only, whatever its tag in the system prompt says. It changes only when the user's current request names that file by path or by name. A request to remember a fact, or to make future sessions know it, names no file: ask the user which file to use, and edit only after the user names one. Your own recommendation in that question is not the user's answer. When no answer comes, for example because the question tool is unavailable, make no edit.

This boundary is fixed. Conflict precedence and the Placement table work inside it and never widen it. When a lesson has no home inside the project, make no edit and name it as a candidate, as Reporting describes.

## Wrap-up check

When you read this skill at the end of a coding task:

1. Falsify before you add: for each line of a loaded or injected context file that names a path, command, test, directory, or setting you touched or ran, confirm it against what you saw. A contradicted line is a candidate for correction or deletion; a line you can neither confirm nor refute stays. A convention that the existing code does not follow is a conflict, not a false line: edit the line only when the user says that it is outdated; otherwise make no edit, and report the conflict unless the line itself calls the code outdated. One false line rarely travels alone: run the Reference check on that file.
2. List the lesson candidates: a command line that differs, word for word, from the command that worked; a new app or package; a generated file, secret, or migration with special rules; a trap you worked around; a wrong turn you took twice.
3. Run each candidate, and each AGENTS.md edit you already made this session, through the Write Gate and Placement below.
4. For each candidate that passes, make the smallest edit that "Audit and update" describes. A new line must leave the file within its budget: prune or split first, and when neither is possible, make no edit and name the lesson as a candidate for the user.
5. Run the Reference check on every file you edited.
6. Report as Reporting describes.

The check is complete when every candidate is recorded, rejected, or named for the user, and every edited file has no unresolved Reference check hit.

## Reference check

From the repo root, `sh "$PI_SKILL_DIR/scripts/check-refs.sh" <file>...` (without `PI_SKILL_DIR`: the `scripts/` directory beside this SKILL.md) prints every backticked span with a slash or an extension that exists neither from the root nor from the file's directory; placeholders, globs, URLs, and commands whose first word exists are skipped. Dismiss package names and runtime-created files; a path hit is a stale line to fix or delete. Check by eye what the scan cannot see: names without a slash or extension, test names, functions, flags, manifest entries.

## Reporting

The final answer covers context files only when there is something to tell:

- After an edit: one sentence per changed file, with the change and its reason, and with the repo evidence when the edit changed the scope of a rule.
- For each thing that this skill tells you to report or to name for the user (a candidate, a conflict or contradiction, a blocker, a file left over its budget): one sentence that names it.
- With neither: say nothing about context files. The exception is a session where the user invoked this skill (a `<skill name="agentsmd">` block in a user message) or asked for a context-file change. Then say in one sentence why nothing changed.

## Write Gate

Default to no edit. A candidate line passes only when it is:

1. **Durable** — true now and beyond this task and session. Not durable: a plan or target layout, a path that nothing yet creates (a generated, ignored, or secret file with a generator, configuration, or ignore rule behind it is fine), a number that drifts with hardware or time (duration, size, percentage, measurement date). A limit that code enforces may be named with its enforcing file.
2. **Repo-specific** — a generic coding agent would not already know it, and a fresh agent cannot get it from one listing, manifest, `--help`, or the file's own header comment: a directory listing that carries no placement or boundary fact, module and class inventories, dependency lists, and restated docstrings fail.
3. **Behavior-changing** — it alters which files, commands, tools, or patterns the agent chooses.
4. **Right-homed** — when a linter, formatter, test, or CI rule can enforce it, prefer that home and implement it only within the task's scope; when the agent can imitate it from consistent existing code, it needs no line. A sentence enforces nothing: an invariant the repo depends on gets a check, and the line names that check.
5. **Single-sourced** — stated once across everything the agent reads (context files, READMEs, docs, docstrings, test names): a fact that already lives there gets a pointer or nothing, never a paraphrase; it contradicts neither parent nor nested instructions.
6. **Evidence-backed and checkable** — inferred from repo files, commands, or errors observed this session, not assumption, and naming the path, command, test, or identifier a future agent can verify. An unverifiable claim ("the two copies are kept in sync") is not written.

Commands pass the same gate. A manifest is any file at a repo or package root that names runnable commands, in any ecosystem: `package.json` or `deno.json` scripts, `Makefile`, `justfile`, or `Taskfile.yml` targets, `pyproject.toml`, `Cargo.toml`, `composer.json`, `mix.exs`, `build.gradle`. A command that a manifest already names fails criterion 2: agents read those files before they run anything. So does the default command of a toolchain (`cargo test`, `go test ./...`). Add a command only for a fact the manifest does not show: which one to run before handoff, a required wrapper, environment variable, or service, a slow or dangerous run, or a command with no manifest entry. Its What-it-does cell states that fact (`Full check. Run before handoff`), not a restatement of the name (`Runs the check suite`). Keep existing command lines: correct a stale one to the working command, deduplicate it, or scope it, but do not delete it for brevity. Never record a secret-bearing command (token, connection string, production endpoint) or a one-off destructive invocation — record the safe wrapper, or the fact without the secret. Keep package-only commands in that package's nested file so root stays bounded.

Every line costs tokens on every request and is maintenance surface forever. The one controlled study of adherence and file length found no difference up to 500 lines — prune for cost and maintenance, not for obedience. Prefer replacing, moving, or deleting stale guidance over appending; a good diff often reduces line count.

## Placement

Resolve the *where* axis before the *when* axis, starting from the trigger file: the file an agent edits or runs when the rule applies. The rule lives in the lowest context file that covers every trigger file and reaches the agent in time (below), not nearest to where you learned the lesson.

| Candidate guidance | Home |
| --- | --- |
| Always-relevant repo facts, and commands with a fact their manifest does not show | root `AGENTS.md` |
| Rules whose trigger files all sit below one directory | nested `AGENTS.md` at the lowest directory whose descendants all need it; root when a late rule cannot be repaired (below) |
| Long architecture explanation | docs, with a short pointer in `AGENTS.md` if needed |
| Reusable multi-step agent workflow | skill |
| Mechanical invariant | script, test, linter, typecheck, CI, or Pi extension |
| One-off task state, including the progress notes and prompts of an automation run | conversation or task list; never cited as evidence |
| Machine, tool, or personal fact that is true outside this project | no file: name it as a candidate for the user |
| Generic advice | nowhere |

Root vs nested turns on one Pi fact: nested files never load at startup, but this setup injects them, best-effort, when a tool call names a path below their directory (see "Pi runtime facts"), so a nested rule can reach the agent after its first action there. Put rules in a nested file when every trigger file sits in that subtree and a late rule costs one corrective step, as with a convention, a command, or a ban on an edit that can be reverted. Keep a rule in root, with its scope named, when a trigger file sits outside the subtree, or when the first action can do damage that the next step cannot repair: a command with side effects, a secret read or printed. A rule that must never be missed gets a check (Write Gate 4); neither file guarantees it.

Nested files scale by size: a 5-bullet nested file beats a full template. Create one when a subtree has rules that would pollute root (`apps/web/AGENTS.md` for frontend conventions, `packages/db/AGENTS.md` for migration rules).

If a rule applies to only one file or one current task, do not create an `AGENTS.md` for it.

## Condition

Inside the chosen file:

- Foundational content (project identity, boundary facts, commands that pass the Write Gate) sits bare near the top — relevant to ~90 percent of tasks or more.
- A Conditional rule is a direct instruction that names its scope: `- Do not edit a committed migration in packages/db/migrations; add a new migration there instead.` Do not open a new rule with its condition (`- When touching ...: ...`). In such a rule a second sentence does not inherit the scope: repeat the scope or join the sentences.
- Rules for one kind of work go under a plain heading that names it (`## UI in apps/web`), never inside an emphasis or condition tag such as `<important if="...">`.
- An existing condition-first bullet stays until its file is rewritten for another reason. `$PI_SKILL_DIR/docs/adr/0001-conditional-relevance-blocks.md` records the evidence.

Make each scope narrow — a scope matching most work adds no signal. `in any code you write` is worthless; `in import statements` carries information.

Keep scoped guidance inline: a separate doc costs a search before it helps. Cut embedded code snippets — point at a file (`see src/server/db.ts for the access pattern`) — but keep short do/do-not pairs that prevent a known mistake.

## File shape

Order multi-concern files in layers: foundational bare content first, then scoped sections. The loader states the file path at injection time, so the body never restates its own location; a nested file's heading may carry its own path to help humans tell equal-named files apart. With nested injection active, do not point at a nested AGENTS.md from root: injection normally delivers it with the first tool call that names a path in its subtree, and a pointer invites a second, explicit read of content already in context. A root pointer is the delivery mechanism only when nested injection is absent. Write no project map: an agent lists directories itself.

```md
# AGENTS.md

[one-line project identity]

- [placement or boundary fact a listing does not show]
- [single rule that names its scope]

## Commands

| Command | What it does |
| --- | --- |
| `...` | ... |

## [kind of work, with its directory]

- [rule]
```

Use only layers with real content.

## Audit and update

1. Discover the project's context files (`AGENTS.override.md` / `AGENTS.md` / `CLAUDE.md` variants). Read root first, then relevant nested files. Establish structure, package manager, and commands from repo files, not assumptions. Edit the active first-match file per directory — writing `AGENTS.md` beside a shadowing `AGENTS.override.md` or `CLAUDE.md` changes nothing.
2. Classify each line: keep / sharpen / add Condition / move nested / move to doc, skill, or check / delete. A new wording, heading, or file keeps the scope of the rule: narrow or widen it only on repo evidence, and name that evidence in the report.
3. Resolve parent/nested contradictions by editing the narrower or staler project file. Report a contradiction with a file outside the project.
4. Apply the smallest coherent edit — delete stale and generic lines, replace weak prose with exact commands, merge overlapping bullets, then add.
5. Verify every path, command, test, and identifier you keep or add against the repo (the Reference check), and every command against its manifest or script. Before changing a sentence, grep the test suite for the file's path: a test may pin a sentence verbatim. Keep a pinned sentence as it is, or report the pin as a blocker; editing the test is outside this skill's scope. Never add a prose pin on a context file.

Budgets are in words (`wc -w`; a long bullet hides as one line): a root file at most 1,000 words, a nested file at most 1,500. They are ceilings for cost and upkeep, not targets. A limit that a check of the repository enforces replaces them. Over budget: prune, or split rules into a nested file or a doc. Do not compress the wording to fit. When neither is possible, leave the file over its budget and report it (Reporting). Run this audit, not only the wrap-up, when a file is over budget, has only grown over its last several commits, or held a line that proved false this session. A new bullet per new mistake, instead of fixing the underlying command or check, is a prune signal.

Completion criterion: cross-check every trap and every misstated command from this session against the file. A durable trap you ran into but did not write down is a miss, and a false line you read but left standing is a miss. A lesson named as a candidate for the user is not a miss, and a convention conflict is never a false line.

Report as Reporting describes.

For a full rewrite of a bloated file, use `/writing-for-agents` if it is installed and apply its pruning and hierarchy rules to the rewrite; if absent, do not search for it — apply the Writing style rules below. `$PI_SKILL_DIR/EXAMPLE.md` walks a full rewrite and the pruning of an accreted nested file end to end.

## Writing style

Write for the agent that will act on the line, under context pressure: short bullets, exact command names, concrete file paths, scoped headings, do/do-not pairs that prevent a known mistake. One rule per bullet; a bullet that needs a paragraph is several rules or a pointer. The reader is never a person: no keyboard shortcuts, GUI actions, or operator steps unless the agent runs them, no tool identities or workflow narration it cannot act on; the user appears only as decision-maker (an approval, a dated decision, an action only a person can perform). Copy the user's words when they state a decision; restate the rest machine-first.

Match register to scope. Repo and nested files stay machine-first. A greenfield file may keep founder language only while it steers a product decision code cannot yet express; the user's authored text is its evidence. Delete performed personality that changes nothing — when user-authored voice is ambiguous, keep it or ask rather than deciding silently.

- Bad: `Run the appropriate tests.` Good: `Run bun test parser after every parser change.`
- Bad: `Make sure to follow best practices and keep things clean.` Good: `Use src/server/db.ts for database access; do not create new Prisma clients in route handlers.`
- Bad: `Click Run in the IDE, or ask the maintainer to start the server.` Good: `Start the server with make run; it prints the port it listens on.`

## Conflict precedence

1. The user's current explicit request
2. The nearest nested `AGENTS.md`
3. Parent/root `AGENTS.md`
4. General Pi/default behavior

This list gives session authority — which instruction wins when several are loaded. It does not choose the edit target, and it never widens Project scope: send each fix to the file the Placement section picks. Prefer a sharp scoped statement (`Use pnpm in legacy-app/. The repo root uses bun elsewhere.`) over hedged prose (`Usually use bun, except sometimes pnpm may be needed…`). When both instructions are defensible at their scopes, leave both. Report when the resolution is not obvious.

## Handling uncertain edits

- Small and clearly safe (correcting a command after package scripts changed, moving a local rule nested after confirming delivery — a parent pointer or nested injection — deleting a line falsified by repo evidence): make it and explain briefly.
- Project policy (broad architecture rules, directory edit bans, validation expectations that cost significant time, creating several nested files at once): ask first.
- Uncertain: name it as a candidate for the user.

## Pi runtime facts

Verified facts driving the rules above:

- Context files load at startup from the session's start directory, from every parent directory up to the filesystem root, and from user-level scopes. All concatenate into the system prompt inside `<project_instructions path="...">` tags, so the tag does not show that a file is in the project. `/reload` re-reads them; the startup set is fixed for the session.
- Nested `AGENTS.md` files below the session root never load at startup. This setup injects them (nested injection): when a tool call names a path below root, including a path inside a shell command, each `AGENTS.md` between that path and the root is delivered, closest first, once per session (eligible again after compaction). Delivery is best-effort: the text arrives after the tool ran, so the first write in a subtree can precede that subtree's rules, and the loader examines a limited number of paths per call, so a call that names many can leave a file undelivered. Injection matches the exact filename `AGENTS.md` only and delivers each file whole, whatever its size.
- Per directory, Pi loads the first match of `AGENTS.override.md`, `AGENTS.md`, `AGENTS.MD`, `CLAUDE.md`, `CLAUDE.MD`. This chain governs startup loading; nested injection matches `AGENTS.md` exactly.
- In a linked git worktree, the worktree's context file shadows the main checkout's file for that directory.
- `--no-context-files` (`-nc`) disables startup loading and nested injection.
