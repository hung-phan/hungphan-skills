# hungphan-skills

A plugin of general-purpose research and writing skills for Claude Code and Codex. The repo is flat: one
directory per skill under `skills/`, each triggered independently by its own description.

**Author**: [hung-phan](https://github.com/hung-phan)

## Install

### Claude Code

Register as a plugin marketplace, then install:

```
/plugin marketplace add hung-phan/hungphan-skills
/plugin install hungphan-skills@hungphan-skills
```

### Local install (for development)

```bash
claude plugin marketplace add ./
claude plugin install hungphan-skills@hungphan-skills
```

### Codex

Codex reads the same `.claude-plugin/marketplace.json`, so no extra files are needed:

```bash
codex plugin marketplace add hung-phan/hungphan-skills
codex plugin add hungphan-skills@hungphan-skills
```

For development, use `codex plugin marketplace add ./` instead. To update, run
`codex plugin marketplace upgrade hungphan-skills`, then the `codex plugin add` command again.

## How to Use

Each skill triggers on its own from the description in its `SKILL.md`, so usually you just
describe the task. You can also invoke one by name.

```
/synthesis-memo here are 6 docs on the ingestion rewrite — what do we actually know?
/synthesis-memo read this RFC and tell me what you think
/synthesis-memo do these two roadmaps overlap, and what is missing from both?
/build-product I want to build an app that turns voice notes into meeting minutes — what is the MVP?
/build-product review this PRD: which gate is it really at?
```

`synthesis-memo` reads every source in full — including the comment threads and the code,
not just the design docs — maps where the sources agree, conflict and leave gaps, then
writes a first-person memo that states a position and ends with the open questions. It
loads `references/` on demand rather than preloading them, so the per-session token cost
stays small.

## Repository Layout

```
.claude-plugin/
  plugin.json                        # plugin manifest (lists each skill directory)
  marketplace.json                   # marketplace manifest, so the repo installs directly
skills/
  synthesis-memo/
    SKILL.md                         # research, grade, think critically, write the simple version
    references/                      # read on demand by the skill, not preloaded
      voice.md                       # the memo voice, with before/after pairs
      finding-patterns.md            # the finding shapes to map for, with worked examples
      memo-shape.md                  # section skeleton, appendix rule, diagrams, companions
  build-product/
    SKILL.md                         # the 4 gates: memo, proof of concept, harden, memorable
    references/
      templates.md                   # memo, scope-cut list, behavior sheet, time-to-magic
  delegate-and-verify/
    SKILL.md                         # divide, brief, verify, merge, clean up
  backlog-tasks/
    SKILL.md                         # Backlog.md commands for each delegate-and-verify step
  explain-then-try/
    SKILL.md                         # record a long search, explain all results, test the explanation
LICENSE
README.md
```

> The `references/` folder follows Claude's skill convention — files there are not
> auto-loaded into context, but the skill reads them with the Read tool when needed.

## Skills

| Skill | Description |
|-------|-------------|
| [`synthesis-memo`](skills/synthesis-memo/SKILL.md) | Read a scattered set of related documents, specs, wikis, tickets and code, map where they agree, conflict and leave gaps, then write a first-person reasoning memo that lands on a position and a list of open questions. |
| [`build-product`](skills/build-product/SKILL.md) | Take a product idea through 4 gates, each with one artifact and one exit test: a 5-question memo, a proof of concept in 1 to 2 weeks, a behavior sheet with an eval and 2 thresholds per row, and a short path to a shareable magic moment. |
| [`delegate-and-verify`](skills/delegate-and-verify/SKILL.md) | Divide work into independent tasks for agents and subagents, brief each one completely, treat each result as a claim, and verify the work with commands and exit codes before you merge or release it. |
| [`backlog-tasks`](skills/backlog-tasks/SKILL.md) | Use Backlog.md as the task queue and decision record for work divided across agents and worktrees: ready tasks, claims, acceptance criteria as the gate, decisions with evidence and rejected alternatives. |
| [`explain-then-try`](skills/explain-then-try/SKILL.md) | Keep one document for a long search: each path with its evidence, one explanation for all results, and the next test. Explain before you try more, so that the next session starts from what the last one learned. |

## Contributing

One directory per skill under `skills/`, named for the skill. Each needs a `SKILL.md` whose
frontmatter has exactly two fields, `name` then `description`, and nothing else — the
description is what makes the skill trigger, so write it as the set of asks it should fire
on. Put anything long or reference-shaped in that skill's `references/` so it is read on
demand instead of burning context on every session.

When you add a skill, also add it to the `skills` array in
[`.claude-plugin/plugin.json`](.claude-plugin/plugin.json) and to the table above.
