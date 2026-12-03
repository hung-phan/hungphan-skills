---
name: synthesis-memo
description: >
  Read a scattered set of related documents, specs, wikis, tickets and code, map where they
  agree, conflict and leave gaps, then write a first-person reasoning memo that lands on a
  position and a list of open questions. Use this whenever someone hands over several
  documents and asks what to make of them, how they fit together, whether efforts
  overlap, what is actually missing, or wants a "thoughts" / "food for thought" /
  "where we stand" / "mapping" doc written. Also use it when the ask starts small
  ("read this doc and tell me what you think") but the answer plainly depends on several
  other documents, on the comment threads, or on what the code actually does. Covers both
  the research method and the writing voice, because the voice only works if the research
  was gathered a particular way.
---

# Synthesis memo

A synthesis memo answers one question: *given everything we have on this subject, what is
actually true, what is contested, and what is missing?*

It is not a summary. Summaries compress each source separately and lose exactly the thing
that matters, which is how the sources relate. The value is in the seams: the same finding
in 2 vocabularies, one capability placed in 3 incompatible slots, a design sentence
contradicted by its own implementation note, a number everyone assumes exists.

The output is a first-person memo that reasons in the order the reasoning actually moved,
states a view, and ends with what is still open. It reads like one person thinking, not
like a report to a committee.

## Why This Exists

**Problem**: Handed a stack of related documents, the default output is a summary. Each source
gets compressed on its own, which loses the one thing that matters: how they relate.

**Key insight**: The value is in the seams. Comment threads carry the live disagreements the
bodies never state. Code states what shipped where the design stated intent.

**Reach for this when**: Several documents have to be made sense of together. How they fit,
whether efforts overlap, what is missing. This applies even when the ask starts small.

## The 4 phases

### 1. Gather exhaustively

**Read sources in full.** Not summaries, not the first screen, not search snippets. Partial
reads are where confident wrong claims come from. One wrong claim in a memo like this costs
more credibility than 10 missing ones. If a source is too large, read it in parts, but read
every part that bears on the question.

**Read the comment threads.** This is the highest-yield habit in the whole method and the
easiest to skip. Document bodies state settled positions. Comments carry the live disagreements, and those
are almost never reflected in the text. Expect a named objection to the central idea,
questions asked and never answered, and at least one "I don't think we're aligned on where
this lives." A memo that surfaces an unresolved objection beats one that restates 5
documents.

**Read the implementation, not just the design.** Design documents state intent. Code,
READMEs, config files and test names state what shipped. The gap between them is often the
single most useful finding available. A design says a step should happen. A note says that
step currently does nothing. Look for stubs, "not implemented", deferred phases, and feature
flags that are off.

**Follow the citations.** The source list of one document is the reading list for the next.
Footnotes, "prior art" lists and diagram credits point at the documents that actually
govern. Those are often not the ones you were handed.

**Keep a list of what you did not read.** Sources you could not access, things you ran out
of time for, claims you took from someone else's reading rather than verifying. Put it in
the memo. It separates a memo people trust from one they have to re-verify.

### 2. Map, looking for specific shapes

Do not map by topic. Map by looking for these shapes, which are the ones that turn out to
carry the argument. `references/finding-patterns.md` has the full list with worked examples;
the high-value ones:

- **The same finding in a different vocabulary.** One team's 4-word gap row is another
  team's whole investigation. Finding this pair converts "my idea" into "the measurement
  behind work that is already agreed", which is a much stronger position and a shorter
  argument.
- **N placements of one capability.** When a capability appears in several documents at
  mutually incompatible positions, count them and put them in a table. Nobody has seen those
  placements next to each other, which is what makes the table useful.
- **Design versus implementation.** A sentence of intent beside a note that the step is a
  stub.
- **A repeated reduction.** The same kind of information being flattened the same way by
  unrelated systems: a sequence reduced to a count, an event reduced to a rate, a
  distribution reduced to a constant. One instance is a bug. 4 instances is the finding.
- **The number nobody has.** A target exists, the gap is agreed, nobody measured the
  baseline. Usually the cheapest useful thing you can contribute, and a fact rather than an
  opinion, so it needs no arguing.
- **Computed and then discarded.** A value the system already derives and then drops before
  anything can use it. The cheapest class of fix there is.
- **Configured versus serving.** A value in a config file proves the configured default, not
  what traffic sees. Say which one you checked.

### 3. Write it as a chain of reasoning

**Order by the chain, not by topic.** The structural test: every section should open from the
one before it. If a section could move anywhere without breaking anything, you have written a
reference doc with headings, not reasoning. Topic-shaped headings ("Measurement",
"Ownership", "Latency") are the tell.

**Put the mechanism early.** Whatever explains *why the gap matters* belongs near the front,
right after the evidence that there is a gap. A common failure is burying it behind the
ownership and scoping arguments. The reader then spends half the memo not knowing why to
care.

**State your own view; cite sources as evidence.** Other documents are evidence, never
authorities. Never borrow someone else's judgment as your conclusion. Describe what a source
says, then say what you make of it.

**Mark your opinions.** A consistent marker (`My read:`, `My hypothesis:`) lets a reader
separate what you found from what you think, which is what makes the memo safe to act on.

**Dense material goes to appendices, with no cross-references from the body.** Formulas,
config inventories, API surfaces, per-component tables. The body should read straight
through. "See Appendix C" interrupts the read for everyone, and a reader who wants the detail
will find the appendix alone.

**End with what is still open.** Grouped questions, not a conclusion that pretends the
subject is closed. This is half the value of the memo.

### 4. Tighten

The first draft will be too audience-facing and too wordy. These are the specific patterns
to cut, in rough order of how often they appear. `references/voice.md` has before/after pairs
for each.

- **Self-correction narration.** "I thought I was raising something new. I was not."
  "I assumed that half was missing." Nobody needs your learning curve. State the current
  finding and move on.
- **Deference.** "the clearest description of X", "I think that is the more useful framing",
  "that is a cleaner answer than I had". Praising a source is not a finding.
- **Throat-clearing.** "One caveat I would not skip." "4 things about how it connects,
  which is what I actually wanted to know." "2 things I take from this." Replace each with
  a bold label and the content.
- **Reading-method narration.** "Put X next to Y and the same finding appears." "Reading that
  next to the question settles it." The reader does not need to watch you compare documents.
  Make the claim.
- **Paragraphs that are really lists.** If a paragraph contains 3 parallel claims, it is
  a list. Bold the claim, bullet it, and the reader can scan.

Then run a mechanical pass: sentence length, passive voice, semicolons, em dashes, hedge
stacking, marketing adjectives. If a controlled-language linter is available, use it and
report the number. Violations inside verbatim quotes stay as they are; say so rather than
silently editing a quote.

## What must survive every edit

These are the things that make the memo trustworthy, and compression is the usual way they
get lost.

- **Hedges.** "may", "appears to", "only when" carry your confidence, and confidence is
  content. A shorter sentence that upgrades a hedge to a fact makes a different claim.
- **Quotes, verbatim.** If you cannot reproduce it exactly, paraphrase it without quote marks
  and say you are paraphrasing. Attributing a paraphrase to a named person as a quote is the
  worst error available in this format.
- **Numbers with their scope.** "p95 went 180 ms to 240 ms on one surface" is useful.
  "Latency got worse" is not.
- **Attribution and pronouns.** Name who said what. Where someone's pronouns are not stated,
  use they/them.
- **Every reference.** A memo like this gets forwarded, and every claim needs to be
  traceable. Group the source list if it runs long.

## Expect to iterate, and expect these notes

The first version will get told it reads like a report, and the second will get told it
rambles. That is normal and it is cheaper to pre-empt. Before handing over a draft, check it
yourself against phase 4, and check whether every section still opens from the previous one.

When a reader corrects a fact, take it and re-derive. A correction frequently makes the
argument stronger rather than weaker. "the data is not captured" becoming "the data is captured
and then dropped" turns an expensive build into a cheap fix. Do not defend the original
framing, and do not narrate the revision in the memo.

## Shape of the finished memo

Section titles should be specific to the subject, not these labels. The skeleton:

```
Title
one line on what this is and who wrote it
one line on what it covers, and a pointer to the sources

The question               what prompted this, in one or 2 lines
What I think               the hypothesis, stated plainly, with its consequences
What exists today          the evidence, as bulleted claims with bold leads
Why the gap matters        the mechanism, early
What is already built      how far others got, and where they stopped
How others frame it        the same hole in another vocabulary, with its targets
[subject sections]         each opening from the one before
What it adds up to         the thread, the instances, the convergence table
What I would do next        numbered, cheapest first, each tied to existing work
Still unanswered           grouped questions

Appendices                 formulas, inventories, per-component detail
Sources                    grouped, with what each one supports, and what you did not read
```
