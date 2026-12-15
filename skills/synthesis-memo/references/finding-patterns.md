# Finding patterns

The shapes worth looking for across sources, most valuable first. The examples use 1 invented
scenario: a company adding demand forecasting to its order system. `Harbour` is the platform
architecture doc and `Switchyard` is a prototype.

## 1. The same finding in a different vocabulary

2 groups hit the same wall and describe it in their own words, so neither sees the other.

- **Why it matters:** it turns "my idea" into "evidence for work already agreed", which already
  has an owner.
- **Example:** a code trace across 4 models shows declined offers are never used to learn. In
  Harbour's gap table the same fact is 4 words: *"declines filtered, never learned."*
- **How to spot it:** read every row of the gap and current-state tables, including the dull ones.

## 2. One capability, N placements

Several docs name the same capability and put it in different, incompatible places. None cites
the others.

| Doc | Where it puts forecasting |
|---|---|
| RFC | a data source on the request path |
| Pitch | a processor in the event pipeline |
| Prototype | a scoring function in a fast loop |

- **Why it matters:** nobody has seen them side by side, so the disagreement never happened.
- **Then look for the frame:** often 1 placement contains the others. "Plan centrally, execute
  locally" turns a 3-way fight into 1 question.
- **How to spot it:** search every source for the name, including the ones "not about" it.

## 3. Design versus what shipped

The design says a step happens. The code, README, config or test names say it is a stub, a
counter, deferred, or off.

- **Why it matters:** it is hard to argue with, and it locates the gap exactly.
- **Example:** design says *"keep entries that outlive the run"*. The implementation note says
  *"archival only counts entries."*
- **How to spot it:** read "known limitations", "next steps", "out of scope", phase plans and
  feature flags.
- **Configured is not serving.** A config value shows the default, not what production runs.
  Say which one you checked.

## 4. The same reduction, many times

Unrelated systems flatten the same kind of information. A sequence becomes a count, an event
becomes a rate, a probability is computed and dropped.

- **Why it matters:** 1 instance is a bug. 4 in unrelated parts is a thesis.
- **How to spot it:** once you find 1, ask of every component: what does it know that it does
  not pass on?

## 5. Computed, then thrown away

The system already derives the value you need, then drops it before anything stores it.

- **Why it matters:** the cheapest fix there is. "Build this" becomes "stop deleting this".
- **How to spot it:** read the write path. Serializers, column allowlists and mappers drop fields.

## 6. The number nobody has

A target exists and the gap is agreed, but nobody measured the current value.

- **Why it matters:** a fact, not an opinion, and a natural first step for any plan.
- **How to spot it:** find every target (100%, "under 5 seconds") and ask for today's value.
  Look for lists called "baselines" or "TBD".

## 7. What the comments say

The body shows a settled position. The comments show what is not settled.

- **Unanswered questions:** a thread that ends in a question, or is resolved without an answer.
  It is often the one you are best placed to answer.
- **Live disagreements:** 2 people disagree on something structural, and the body shows no
  sign of it. Name both sides and your lean.

## 8. Stale or self-contradicting sources

1 doc gives a capability 3 statuses in 3 sections, or a plan has milestones that already passed.
Note the date on every source. Search each doc for the same name and read every hit.

## 9. Diagrams: the arrow and the gap

- **An arrow is a claim.** For each arrow, find what moves the data. For each store, find how
  long it keeps data. For each box, find what reads its output.
- **An omission is invisible** unless you check for it. Run 1 checklist on every diagram: where
  does the data land, what records the decision, what writes state back, who owns each box,
  what happens on failure.

## Before you write

You are ready when you can fill each row. An empty row means you have not finished reading.

| Row | Holds |
|---|---|
| Question and hypothesis | what you set out to answer, and your current answer |
| Evidence for and against | both, graded |
| Patterns found | which of the 9, with the source |
| Live disagreements | who, both sides |
| Unanswered questions | who asked, where |
| Not read | what, and why |
