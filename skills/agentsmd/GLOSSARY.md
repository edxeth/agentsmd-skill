# agentsmd

The domain of designing and maintaining AGENTS.md instruction hierarchies for
Pi coding agents: deciding what guidance becomes durable instruction, where it
lives, and when it applies.

## Language

**Placement**:
The *where* axis — which file a rule lives in: root AGENTS.md, nested AGENTS.md,
docs, skill, or executable check. Resolved by the lowest common directory of
the trigger files and by the cost of a late rule.
_Avoid_: location

**Condition**:
The *when* axis — the kind of work that makes a rule relevant inside a loaded
file. Expressed as a direct instruction that names its scope, or as a plain
heading over a group of rules.
_Avoid_: filter

**Foundational**:
Relevant to nearly every task in a file's scope; written bare, with no condition.
_Avoid_: global

**Conditional**:
Relevant only to a specific kind of work; always carries a Condition.
_Avoid_: optional

**Durable**:
Likely to remain true beyond the current task or session.
_Avoid_: permanent, timeless

**Command**:
An exact runnable invocation (test, build, lint, dev). Recorded only with a
fact that its Manifest does not show.
_Avoid_: task, script example

**Manifest**:
Any file at a repo or package root that names runnable commands, in any
ecosystem: `package.json` scripts, `Makefile` or `justfile` targets,
`pyproject.toml`, `Cargo.toml`, and similar.
_Avoid_: config

**Trigger file**:
The file an agent edits or runs when a rule applies. Placement starts from it:
the rule lives in the lowest context file that covers every trigger file and
reaches the agent in time. A nested file can arrive after the first action in
its subtree.
_Avoid_: source, origin

**Checkable**:
Names the path, command, test, or identifier a future agent can verify. A line
that is not Checkable is not written; an invariant gets a check and the line
names it.
_Avoid_: verifiable, concrete
