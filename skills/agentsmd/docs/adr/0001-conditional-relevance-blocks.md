# Conditional-relevance blocks in AGENTS.md

Pi concatenates every context file into the system prompt at startup and on
`/reload`. To keep task-specific guidance findable and cheap to obey, we adopted
Dex Horthy's `<important if="condition">` convention (from humanlayer's
improve-claude-md, MIT) alongside trigger-prefixed bullets: foundational content
(project identity, map, commands) stays bare; task-specific guidance carries a
narrow condition.

Status: deprecated on 2026-11-10. The skill now writes a task-specific rule as a
direct instruction that names its scope, and groups the rules for one kind of
work under a plain heading.

The convention was adopted as a hypothesis and never measured. Its mechanism
originates in Claude Code, where it counters a system-reminder caveat that Pi
does not add, and its author disclaims a rigorous explanation. The eval named as
its falsification path (bare, trigger-prefixed, and important-if forms compared
in Pi) was not run. Three observations led to the retirement:

- Tsuchida et al. (arXiv 2611.04367, 2026-11) put one policy, in four wordings,
  into the context files of 86 benchmark tasks. Agents followed the conditional
  wording ("If you add or modify a function, ...") less often than the direct
  wording in each of the three harness and model pairs that showed a significant
  effect: 64.2% against 78.0% on Claude Code with claude-opus-5. The study used
  one policy and one text per wording.
- Anthropic's Claude Code best-practices page says that emphasis is no longer
  needed and makes the model over-apply a rule. The tag name is an emphasis word.
- In the repository where this skill ran most (15 tracked `AGENTS.md` files on
  2026-11-10), agents had written no `<important if>` block. 14 of the 111
  bullets opened with a condition word (When, If, For, Before, After).

Open question: the study tested neither a leading path scope ("When touching
X: ...") nor Pi. A Pi eval that compares the direct form with the
condition-first form would show whether existing condition-first bullets are
worth a rewrite. Until then the skill leaves them in place.
