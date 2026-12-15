---
name: synthesis-memo
description: >
  Research a pile of claims yourself, synthesize them, think critically about them, then write
  the simple version in your own words. Use this whenever several documents, specs, wikis,
  tickets or code have to be made sense of together. It answers what is actually true, what is
  contested, what is missing, and whether efforts overlap. Also use it when someone hands over
  1 doc and asks what you think, and the honest answer depends on the other docs, the comment
  threads, or what the code does. Also use it for a "thoughts", "food for thought", "where we
  stand" or "mapping" doc, and to research the problem before a product memo (see
  build-product). Covers the research method and the writing voice together, because the voice
  only works if the research was gathered this way.
---

# Synthesis memo

Someone hands you a stack of documents, each selling a position. You research the claims
yourself, put them side by side, work out which ones survive, and write the simple version in
your own words.

The simple version is the point. It is not a style preference and it is not a summary for
someone else. **Being able to state it simply is how you confirm you understood it.** If the
short version will not come out, you do not have it yet, and no amount of restating the sources
will fix that. The simplifying is also what strips the noise each source added to make its own
case look inevitable.

## The loop

1. **Research it yourself.** Go to the primary thing, not the summary of it.
2. **Grade what you find.** A design doc, a diagram, a comment and a line of code are not the same kind of fact.
3. **Think critically.** Find the seams, the absences, and the places your own thesis is weakest.
4. **Write the simple version.** First person, in the order the reasoning moved, ending in open questions.

The value is in the seams, never in the summaries. The same finding in 2 vocabularies. One
capability placed in 3 incompatible slots. A design sentence contradicted by its own
implementation note. A number everyone assumes exists.

## 1. Research it yourself

**Read sources in full.** Not summaries, not the first screen, not search snippets. Partial
reads are where confident wrong claims come from, and 1 wrong claim costs more credibility than
10 missing ones.

**Read the comment threads.** Highest-yield habit here and the easiest to skip. Bodies state
settled positions. Comments carry the live disagreements, and those are almost never in the
text. Expect a named objection to the central idea and at least 1 question nobody answered.

**Read the implementation.** Design docs state intent. Code, READMEs, configs and test names
state what shipped. The gap between them is often the most useful finding available. Look for
stubs, deferred phases, and flags that are off.

**Follow the citations.** One document's source list is the next document's reading list. The
docs that actually govern are often not the ones you were handed.

**Keep a list of what you did not read.** Could not access, ran out of time, took on someone
else's word. Put it in the memo. It separates a memo people trust from one they re-verify.

## 2. Grade what you find

Sources arrive with unequal standing and the format hides it. Treating them as 1 kind of fact is
the main way this goes wrong, and it goes wrong confidently.

| Grade | Means | How it earns the grade |
|---|---|---|
| Read it myself | I opened the implementation and saw it | file path, config value, test name |
| Drawn or asserted | A doc or diagram says so, I did not verify | cite it, mark it unverified |
| Contested | 2 people disagree in writing | quote both, say which way you lean |
| Unmeasured | A target exists, the current value does not | name who would own the number |
| Mine | My own inference | mark it, so a reader can discount it separately |

Carry the grade into the memo. A claim without its grade is worth less than no claim.

## 3. Think critically

**A diagram arrow is a claim, not an implementation.** Boxes and lines are the cheapest thing in
engineering to draw and the most expensive to build. When a diagram shows data moving from A to
B, go find the thing that moves it. Often the arrow is exactly the work nobody has done, and
saying so is the most useful sentence in the memo.

**Honour the author's own framing.** A doc that calls itself a work in progress or asks you to
challenge it is a thinking artifact. Citing it as a decision misrepresents it. A dated plan is
evidence about its moment, not about now. Quote the hedge when you cite it.

**Look for what is absent.** Run a checklist over each doc and diagram: where does the data
land, what records the decision, what writes state back, who owns each box. An omission in the
drawing people will build from is a finding, and it is invisible if you only read what is there.

**Grade your own claims hardest.** By the time you write you have a thesis, and a thesis makes
every source look like it agrees. Before drafting, write down what would have to be true for you
to be wrong, then go look for that specifically.

**When corrected, re-derive rather than defend.** A correction often makes the argument stronger.
"The data is not captured" becoming "the data is captured and then dropped" turns an expensive
build into a cheap fix. Take it, redo the reasoning, and do not narrate the revision.

`references/finding-patterns.md` lists the shapes worth hunting for, with examples. The ones that most often
carry an argument: the same finding in a different vocabulary, N incompatible placements of 1
capability, and design versus implementation. Then a repeated reduction, the number nobody has,
and a value computed and then discarded.

## 4. Write the simple version

**Order by the chain, not by topic.** Every section should open from the one before it. If a
section could move anywhere without breaking anything, you wrote a reference doc with headings.
Topic-shaped headings are the tell.

**Put the mechanism early.** Whatever explains why the gap matters goes near the front, right
after the evidence that there is a gap. Burying it behind scoping and ownership leaves the reader
not knowing why to care.

**Your view, their evidence.** Other documents are evidence, never authorities. Describe what a
source says, then say what you make of it. Never borrow another person's judgment and present it
as your conclusion.

**Mark your opinions** with a consistent lead such as `My read:`. That is what makes the memo
safe to act on.

**End with what is still open.** Grouped questions, not a conclusion that pretends the subject is
closed. This is half the value.

Then cut, in rough order of how often each appears. `references/voice.md` has before and after
pairs.

- **Self-correction narration.** "I thought I was raising something new. I was not." Nobody needs your learning curve.
- **Deference.** "the clearest description of X". Praising a source is not a finding.
- **Throat-clearing.** "One caveat I would not skip." Replace with a bold label and the content.
- **Reading-method narration.** "Put X next to Y and the same finding appears." Just make the claim.
- **Paragraphs that are really lists.** 3 parallel claims in a paragraph is a list. Bold the leads.

Then a mechanical pass: sentence length, passive voice, semicolons, hedge stacking, marketing
adjectives. If a controlled-language linter is available, run it and report the number.
Violations inside verbatim quotes stay. Say so rather than editing a quote.

## What compression must not lose

Simplifying is the goal. These are what people drop while doing it, and each one costs more than
the words it saves.

- **Hedges.** "may", "appears to", "only when" carry your confidence, and confidence is content. A shorter sentence that upgrades a hedge to a fact makes a different claim.
- **Quotes, verbatim.** If you cannot reproduce it exactly, paraphrase without quote marks and say so. Attributing a paraphrase to a named person as a quote is the worst error in this format.
- **Numbers with their scope.** "p95 went 180 ms to 240 ms on 1 surface" is useful. "Latency got worse" is not.
- **Attribution.** Name who said what. Where pronouns are not stated, use they/them.
- **Every reference.** This kind of memo gets forwarded, and every claim needs to be traceable.

Expect 2 rounds of notes: the first draft reads like a report, the second rambles. Check yourself
against the cut list before handing it over.

## References

- `references/finding-patterns.md` — the shapes worth hunting for, with worked examples.
- `references/voice.md` — before and after pairs for each cut, and the characterization trap.
- `references/memo-shape.md` — the section skeleton, the appendix rule, and when a diagram earns its space.
