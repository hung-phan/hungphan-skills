# Finding patterns

What to look for when mapping across sources. Ordered by how often they carry the argument,
not by how hard they are to spot.

Each pattern has a worked example. The examples use one invented scenario throughout, so the
mechanics stay visible without standing in for your subject: a company with several documents
about adding demand forecasting to an order-fulfilment stack. `Tidewater` is the request
orchestrator, `Harbour` is the platform architecture document, `Switchyard` is a runnable
prototype. The examples are concrete on purpose, because these patterns are easy to nod along
to and hard to actually apply.

## 1. The same finding in a different vocabulary

**Shape.** 2 groups have independently hit the same wall and described it in their own
terms, so neither recognises the other's version. One side's one-line table row is the other
side's whole investigation.

**Why it is the most valuable pattern.** It converts "here is my idea" into "here is the
measurement behind work that is already agreed", which needs no persuasion and gives the work
an owner and a schedule.

**Example.** A code-level finding that no forecasting job uses declined supplier offers as
negative examples, traced through 4 models. In Harbour's gap table, the same fact is 4
words: *"declines filtered, never learned."* They had the conclusion. The memo had the
evidence.

**How to spot it.** Read the current-state and gap tables of any architecture document in
full, including rows that look irrelevant. They are compressed to near-uselessness, which is
exactly why nobody reads them, and why the overlap goes unnoticed.

## 2. N placements of one capability

**Shape.** A named capability appears in several documents, each placing it in a different and
mutually incompatible part of the system. No document cites another.

**Why it matters.** Nobody has seen the placements side by side, so the disagreement has never
been had. A table of them is frequently the single most useful object in the memo.

**Example.**

| Doc | Where it puts forecasting |
|---|---|
| RFC | a data source on the request path, behind the existing orchestrator |
| Pitch | a processor in the event pipeline, at event time |
| Prototype | a scoring function in a low-latency loop |
| Architecture | the planner inside a new policy component |

**Then look for the reconciliation.** Often one of the N is not a rival but a frame the others
fit inside. "Central planning, local execution" can turn 2 of 4 into readers of the
third. Say so, because it turns an N-way ownership fight into one question.

**How to spot it.** Search every source for the capability name, including the ones that are
"not about" it. The placement is usually one sentence in a list.

## 3. Design versus implementation

**Shape.** A design document states that a step happens. The code, README or test names say
that step is a stub, a counter, or deferred.

**Why it matters.** Usually the highest-value single finding available, because it is
unarguable and it locates the gap precisely.

**Example.** Design: the archiver should *"keep entries that outlive the run."* Implementation
note: *"archival at `RunFinished` only counts entries."* So everything the prototype carefully
recorded died when the run ended, and the deferred half was exactly the half the memo was
about.

**How to spot it.** For every capability the design claims, find the thing that implements it.
Read "stubbed versus real" tables, "known limitations", "next steps", "out of scope", phase
plans, and feature flags. Authors are usually honest in these sections and nobody reads them.

## 4. A repeated reduction

**Shape.** The same kind of information flattened the same way by unrelated systems. A
sequence becomes a count. An event becomes a rate. A distribution becomes a constant. A
probability is computed and dropped.

**Why it matters.** One instance is a bug report. 4 instances in unrelated components is a
pattern, and a pattern is a thesis.

**Example.** 4, which became the spine of the memo:

- a per-offer record surviving only as a rate on a dashboard
- 6 provenance tiers collapsed to one weight
- a sampler whose selection probabilities are computed and thrown away
- a state store that cannot represent a negation

**How to spot it.** Once you have one, go looking for the others deliberately. Ask of every
component: what does it know that it does not pass on?

## 5. The number nobody has

**Shape.** A target exists. The gap is agreed. Nobody has measured the baseline.

**Why it matters.** The cheapest useful contribution available, a fact rather than an opinion,
and it needs no argument. It also makes a good first step in a plan, because everything else
can be made to depend on it.

**Example.** A phase-zero list of "baselines missing today" included the exact field fill rate
that capped every claim in the memo. Both teams wanted it. Neither had run the query.

**How to spot it.** Look for target numbers (100%, "under 5 seconds", a percentage goal) and
then ask what the current value is. Look explicitly for lists named "baselines", "TBD", "to be
measured".

## 6. Computed and then discarded

**Shape.** The system already derives the value you need, then drops it before anything can
read it.

**Why it matters.** Cheapest class of fix there is, and it reframes a proposal from "build
this" to "stop deleting this".

**Example.** 3 in one memo: a field read out of a source event and dropped before the
table is written; a sampler's probabilities computed and not logged; a component that logs
nothing where a sibling component logs everything, switchable in a config file.

**How to spot it.** Read the write path, not the read path. Publish lists, column allowlists,
serializers and DTO mappers are where fields get dropped.

## 7. Configured versus serving

**Shape.** A value in a config file proves the configured default, not what production traffic
sees. Experiments, overrides and region-specific config can all diverge from it.

**Why it matters.** Not flagging this is how a memo gets one fact wrong and loses the room.

**How to handle it.** State which one you checked, in the memo, as a caveat near the claim.
"A component named in a config file proves the configured default, not what is serving."

## 8. Unanswered questions in threads

**Shape.** Someone senior asked a question in a comment and the thread moved on, or the author
said they did not understand it.

**Why it matters.** It is an opening, and usually the question you are best placed to answer.
It also tells you the subject is live rather than settled.

**Example.** One commenter asked how a per-run state model relates to a training-time decision
log. The author replied that they could not understand the question. That seam was precisely
what the memo was about, which made it a contribution rather than an intrusion.

**How to spot it.** Read every thread to its last reply. Note threads where the last message
is a question, and threads marked resolved whose question was never actually answered.

## 9. Live disagreements

**Shape.** 2 people disagree in the comments about something structural, and the document
body shows no sign of it.

**Why it matters.** Writing a memo that assumes a settled position when it is contested makes
you look like you only read the body. Naming the disagreement, both sides, and your lean is
much stronger.

**Example.** On whether a proposed component should exist at all: *"We already have the
planner. What is the motivation for the additional layer?"* and then *"That is handled by the
existing scheduler. We don't need yet another layer of abstraction."* Against the author's
*"[it] is for what carries across teams and runs."* The memo took a side, gave the reason, and
said the objection was reasonable and unresolved.

## 10. Status staleness and contradictions within one source

**Shape.** One document gives a capability 3 different statuses in 3 sections. Or a
plan is written from a vantage point months before you are reading it, with milestones that
have since passed.

**Why it matters.** Cheap to find, and it tells you which document to trust on what.

**Example.** An evaluation method described as "not planned yet" in one section, as supported
in another, and as something to run on specific logs in a third. And a milestone dated 2
days out whose prerequisite was already a week overdue.

**How to spot it.** Note the date on every source and compare it to today. Search for the same
capability name within a single document and read every hit.

## 11. The arrow that is a claim

**Shape.** A diagram shows data flowing from A to B, or a cylinder implying a durable store, or
a box with no outbound arrow. None of it is load-bearing until something implements it.

**Why it matters.** Diagrams are what people build from, so an arrow drawn as though it already
carries is the most consequential kind of unverified claim. It is also the cheapest to check.

**Example.** A feed diagram showed `impressions: shown, order, position` flowing from the
clients into the compute plane. Rows with exactly those fields did exist, 13 months deep, and
were then aggregated to a rate per widget, with the identifier that would tie one row to a
decision carrying an unmeasured fill rate. The arrow was the work, drawn as the status quo. In
the same diagram a `Context store` cylinder implied persistence, while the store that actually
existed was per-run and in memory, and a `Journey Intelligence` box had no outbound arrow at
all, so whatever it computed did not leave.

**How to spot it.** For each arrow, name the thing that moves the data and read it. For each
cylinder, find the TTL. For each box, check that something consumes its output.

## 12. What the diagram omits

**Shape.** A capability that should appear in a design and simply is not drawn.

**Why it matters.** An omission is invisible if you only read what is on the page, and it
propagates into every implementation that treats the diagram as the spec.

**Example.** A full serving-and-compute diagram contained no decision log, no sampling
probability, and no exposure record anywhere, even though those were the subject of a ranked
gap in the platform architecture document. Nobody drawing it was hiding anything. The concept
simply was not in frame.

**How to spot it.** Keep a fixed checklist and run it against every diagram: where does the
data land, what records the decision, what writes state back out, who owns each box, what
happens on failure. Omissions show up as checklist rows you cannot fill.

## Recording the map

Before writing, you should be able to fill this in. If a row is empty, you have not finished
reading.

| | |
|---|---|
| The question | |
| My hypothesis | |
| Evidence for | |
| Evidence against | |
| Same finding elsewhere | which source, which vocabulary |
| Placements of the capability | N, in a table |
| Design/implementation gaps | |
| Repeated reductions | |
| The number nobody has | |
| Live disagreements | who, both sides |
| Arrows that are claims | which, and what is underneath |
| Omissions | checklist rows nobody filled |
| Unanswered questions | who asked, where |
| Not read | |
