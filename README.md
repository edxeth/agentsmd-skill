# agentsmd-skill

A public `skills` package repo for the `agentsmd` skill.

`agentsmd` maintains AGENTS.md instruction files for AI coding agents. It answers three questions for every candidate rule:

- **Does it belong in a file at all?** A six-point Write Gate filters out generic advice, linter territory, patterns the agent can imitate from code, one-off task notes, and rules without evidence.
- **Where does it live?** Root AGENTS.md, nested AGENTS.md, docs, a skill, an executable check — or nowhere.
- **When does it apply?** Foundational rules stay bare. A task-specific rule names its scope in a direct instruction, or sits under a heading that names the work.

The default action is "no edit". A command gets a line only when it carries a fact that its manifest does not show. A manifest is any root file that names runnable commands, in any ecosystem: `package.json`, `Makefile`, `justfile`, `pyproject.toml`, `Cargo.toml`, and similar.

Built and verified for the Pi coding agent. The runtime-facts section documents both context-file regimes: the startup upward walk and the injection of nested files with tool results. The general doctrine transfers to any harness that loads AGENTS.md or CLAUDE.md.

## Install

```bash
npx skills add edxeth/agentsmd-skill
```

## Included skill

### agentsmd

Create, update, audit, split, and prune AGENTS.md files, root or nested. The description makes the agent read the body before it creates, updates or prunes an `AGENTS.md` or `CLAUDE.md`. It also makes the agent read the body at the end of a coding task when the session showed a line of a loaded `AGENTS.md` to be false or showed a convention there that the existing code does not follow, or when the user asks to record a lesson; in that case the agent runs the wrap-up check. It edits only context files inside the git repository of the session. Its final answer mentions context files as the skill's Reporting section says: after an edit, and for each thing that the skill tells the agent to report or to name for the user. The agent also reads it before any AGENTS.md or CLAUDE.md edit.

Field-tested in live sessions on production codebases (vuejs/core, Effect-TS): manual invocation produced near-textbook output with evidence-based refusals. A live Pi benchmark with low-cost models like GLM-5.3-Flash and GPT-6-Luna (10 runs per scenario) measured autonomous firing on four coding tasks and a read-only question. The final AGENTS.md was correct in 100 of 100 runs. The agent read the skill in 78 of 80 coding runs and in 0 of 20 question runs.

Pairs with Matt Pocock's writing-for-agents — see [Recommended companions](#recommended-companions).

## What's inside

- **Write Gate** — six criteria each instruction must pass before it is written; measurements, plans, listings, paraphrases of docs, and claims nothing can check fail it
- **Falsify before you add** — the wrap-up re-checks every line about a path or command the session touched, so files shrink as well as grow
- **Reference check** — `scripts/check-refs.sh`, a candidate scan that lists backticked paths in a context file that do not exist; patterns, commands, and runtime files are dismissed by eye
- **Project scope** — edits stay inside the session's git repository; other context files change only when the user names them
- **Placement table and algorithm** — where guidance belongs, starting from the trigger file, with the lowest-common-directory rule and the cost of a late nested rule
- **Layered template** — identity and boundary facts bare, commands in a table, scoped sections after
- **Update strategy** — delete, replace, move, and merge before you add
- **Pi runtime facts** — verified loader behavior: startup concatenation, `/reload`, the precedence chain, nested injection, worktree shadowing
- **Worked examples** — a messy root AGENTS.md rewritten end to end, and an accreted nested file pruned, with removed, moved, and kept accounting
- **GLOSSARY.md** — the skill's own glossary: Placement, Condition, Foundational, Conditional, Durable, Command, Manifest, Trigger file, Checkable
- **ADR 0001** — conditional-relevance blocks: adopted as a hypothesis, retired after a 2026 study of rule wording

## Recommended companions

### [writing-for-agents](https://github.com/mattpocock/skills/tree/main/skills/productivity/writing-for-agents)

The skill body references `/writing-for-agents` for full rewrites of bloated instruction files. With both installed, its full doctrine — pruning, information hierarchy, context pointers — arrives automatically. Without it, the skill falls back to its own Writing style rules and never searches for the missing skill.

### [pi-better-skills](https://github.com/edxeth/pi-better-skills)

Injects referenced skills' bodies whenever a skill loads, and resolves skill-bundled file paths. This is what turns the `/writing-for-agents` reference into the full doctrine instead of a bare name.

```bash
pi install git:github.com/edxeth/pi-better-skills
```

### [pi-ancestor-agentsmd](https://github.com/edxeth/pi-ancestor-agentsmd)

Injects nested AGENTS.md files into tool results, best-effort, when a tool call names a path below the session root. The skill's placement doctrine is calibrated to this loader: a nested file for rules whose trigger files all sit in one subtree and that can arrive one step late; root, with a named scope, for a rule with a trigger file outside the subtree or one whose first breach cannot be repaired; a check for an invariant.

```bash
pi install git:github.com/edxeth/pi-ancestor-agentsmd
```

Companions are optional. The skill degrades gracefully without each one.

## License

MIT
