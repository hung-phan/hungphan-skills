# Memo shape

## The skeleton

Section titles should be specific to the subject, never these labels. The labels name the job
each section does.

```
Title
one line on what this is and who wrote it
one line on what it covers, and a pointer to the sources

The question               what prompted this, in 1 or 2 lines
What I think               the hypothesis, plainly, with its consequences
What exists today          the evidence, as bulleted claims with bold leads
Why the gap matters        the mechanism, early
What is already built      how far others got, and where they stopped
How others frame it        the same hole in another vocabulary, with its targets
[subject sections]         each opening from the one before
What it adds up to         the thread, the instances, the convergence table
What I would do next       numbered, cheapest first, each tied to existing work
Still unanswered           grouped questions

Appendices                 formulas, inventories, per-component detail, diagrams
Sources                    grouped, with what each supports, its self-declared status
                           such as draft or WIP or a stale date, and what you did not read
```

## The appendix rule

Dense material goes to an appendix, and the body does not reference it. Formulas, config
inventories, API surfaces, per-component tables, diagrams.

"See Appendix C" interrupts the read for everybody. A reader who wants the detail will find the
appendix on their own. The body has 1 job, which is to read straight through.

## When a diagram earns its space

A diagram earns it by showing a relationship the prose cannot. A mindmap of a flat list does
not. 30 leaf nodes in 6 branches is a bulleted list that got harder to read, and a table beats
it every time.

So reach for a diagram only when there is a path, a cycle or a boundary to show.

When you draw one, draw the components and encode the grade as styling. A 4-class `classDef`
carries it: verified, drawn but unverified, broken, undecided. The payoff is that the reader
sees the argument in the colours, because the broken nodes sit exactly where the claim says they
are.

Two views usually cover a subject:

1. The components with their real edges.
2. The loop as drawn, against the loop that actually closes.

Anything that is a disagreement rather than a component belongs in a table beside the diagram,
not inside it. Contested calls, unmeasured numbers, and your own inferences are not boxes.

## When the memo needs a companion

A memo is a chain of reasoning, which means it carries 1 line of argument well and everything
else badly. When the material outgrows that, split it rather than bloating the memo.

A companion inventory holds what the memo reasoned over: the graded fact base, and the open
decisions with their options and costs. It also holds each unknown paired with the specific
thing that would settle it, and the places sources directly conflict.

The split works because the 2 documents answer different questions. The memo answers "what do I
think and why". The inventory answers "what do we know, and what are the choices". So a reader
who disagrees with the memo can re-reason from the inventory, without redoing the research.
