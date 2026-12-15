---
name: build-product
description: >
  Take a product or feature from idea to launch in 4 gates: write the memo, build the proof of
  concept fast, harden it with evals, make it memorable. Use this when someone starts a product,
  asks what the MVP should be, whether something is worth building, how to cut scope, or whether
  it is ready to launch. Also use it to review a plan or PRD and find the gate it skipped. Each
  gate ends in one test, and the work does not move on until the test passes.
---

# Build a product

A product fails in 4 places. Nobody agreed what it was. Nobody learned early that the core idea
did not work. It broke for real users. Nobody shared it. Each gate closes one of those, in order.

First ask: **which barrier does this remove, and for whom?** Time, skill or cost. If it removes
none for a real person, stop here.

| Gate | Answers | Test to pass |
|---|---|---|
| 1. Memo | What are we building? | A stranger can say what it is not |
| 2. Proof of concept | Does the core idea work? | A real user gets the core value once |
| 3. Harden | Does it work every time? | Every launch-blocking behavior passes its eval |
| 4. Memorable | Will people share it? | The result makes sense as a screenshot |

Do not skip a gate because the next one is more fun.

## 1. Write the memo

Answer 5 questions before any code. Ask them in dependency order, because the later answers
depend on the earlier ones:

1. **Who is it for?** A real person, not "users".
2. **What is it?** The core concept, with no adjectives that claim quality.
3. **What does done look like?** An end state someone can check.
4. **What is it not?** The boundaries. Name the features people will ask for, and say no to each.
5. **What is the smallest version?** The minimum that proves the idea. This is the gate 2 scope.

Look up the facts yourself. Ask the person only for decisions, and recommend an answer to each.
If the problem is unclear or the sources disagree, research it first with `synthesis-memo`.

## 2. Build the proof of concept fast

- **Keep the core value. Cut the rest.** One more feature never saves a weak idea.
- **Time-box it to 1 to 2 weeks.** If it does not fit, cut the scope, not the deadline.
- **Use existing tools for standard parts.** Build only the part that is the product.
- **Ask "do I need to build this?" every day.** Work that feels productive often changes nothing.

If no real user gets the core value, go back to gate 1, not forward to gate 3.

## 3. Harden it

1. **List every behavior** the product must have, 1 per row. "Handles a typo in the city name" is a
   row. "Is accurate" is not.
2. **Give every row an eval.** A row without an eval is a hope.
3. **Give every row 2 thresholds.** Launch-blocking is the floor. Go-live ready is a good experience.
4. **Fix the worst row, not the whole system.** The sheet is the roadmap.
5. **Remove what works only 80% of the time.** One bad experience in 5 breaks trust in the rest.

Set the bar per row by the cost of failure. A draft the user edits anyway can ship lower. An
action the user cannot undo needs to be far higher. The thresholds are decisions, so ask for them.

## 4. Make it memorable

- **Shorten time to magic.** Count the steps from first open to the unique value, then remove
  steps.
- **Pass the screenshot test.** If the result cannot go into a group chat as 1 image, it will not
  spread on its own.

## Reviewing a plan

Find the gate the work is really at. Plans often do gate 3 work while gate 1 is open. Then name
what is missing: a vague memo answer, a standard part being built from scratch, a behavior with
no eval, or no magic moment. Cheapest fix first.

`references/templates.md` has the memo, scope-cut, behavior-sheet and time-to-magic templates.
