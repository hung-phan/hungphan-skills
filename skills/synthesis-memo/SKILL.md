---
name: synthesis-memo
description: >
  Research a pile of claims yourself, think critically about them, then write the simple version
  in your own words. Use this when several documents, specs, tickets or code must be made sense
  of together: what is true, what is contested, what is missing, and whether efforts overlap.
  Also use it when someone hands over 1 doc and asks what you think, and the honest answer
  depends on other docs, the comment threads, or the code. Also use it for a "thoughts", "food
  for thought", "where we stand" or "mapping" doc, and to research a problem before a product
  memo (see build-product). With more than 2 sources, it splits the reading across parallel
  agents and keeps the comparing for itself.
---

# Synthesis memo

Each source sells a position. Check the claims yourself, keep what survives, and write the
simple version in your own words.

**The simple version is the test.** If you cannot state it simply, you do not understand it
yet, and restating the sources will not fix that. Simplifying also strips the noise each source
added to make its own case.

## 1. Research it yourself

- **Read every source in full.** Partial reads produce confident wrong claims, and 1 wrong claim
  costs more trust than 10 missing ones.
- **Read the comments.** The body states settled positions. The live disagreements and the
  unanswered questions are in the comments.
- **Read the implementation.** Docs state intent. Code and config state what shipped. The gap
  between them is often the best finding.
- **Follow the citations.** The docs that govern are often not the ones you were handed.
- **List what you did not read.** Put the list in the memo.

### Split the reading across agents

With more than 2 sources, do not read them all in your own context. Give each source group to a
separate agent, and keep the comparing for yourself. This saves your context for the reasoning,
and a reader who has not seen your thesis cannot bend the sources toward it.

- **1 reader per source group:** 1 doc with its comments, 1 repo, 1 channel. Run them in parallel.
- **Do not share your thesis.** Give the question, not your answer. To test a claim, send 1 reader
  to argue for it and 1 to argue against it.
- **Ask for graded claims, not a summary.** Use this brief:

  ```
  Question: <the question, in 1 line>
  Read: <the sources, in full, including comments and linked code>
  Return, for each claim: the claim, its grade (read / asserted / contested / unmeasured),
  the exact location, and a verbatim quote where one exists.
  Also return: open questions in the threads, disagreements with both sides, and what you
  could not read. Do not summarize. Do not recommend.
  ```

- **A reader's "read it myself" is "asserted" to you.** Before a claim carries the argument, open
  its location and check it yourself. Readers drop hedges and misquote, the same way drafts do.
- **The seams are yours.** Readers find claims. Only the agent holding all their outputs can see
  the same finding in 2 vocabularies, or 1 capability in 3 places.

## 2. Grade what you find

A design doc, a diagram, a comment and a line of code are not the same kind of fact.

| Grade | Means |
|---|---|
| Read it myself | I saw it in the code, config or data |
| Asserted | A doc or diagram says so, and I did not check it |
| Contested | 2 people disagree in writing |
| Unmeasured | A target exists, and the current value does not |
| Mine | My own inference |

Carry the grade into the memo. A claim without its grade is worth less than no claim.

## 3. Think critically

- **An arrow on a diagram is a claim.** Find the thing that moves the data. Often the arrow is
  the work nobody has done.
- **Look for what is absent.** Where does the data land? What records the decision? Who owns
  each box?
- **Respect the author's framing.** A draft or a dated plan is not a decision. Quote the hedge.
- **Attack your own thesis hardest.** Write down what would prove you wrong, then look for it.
- **When corrected, re-derive.** A correction often makes the argument stronger. Redo the
  reasoning, and do not narrate the change.

`references/finding-patterns.md` lists the shapes worth looking for, with examples.

## 4. Write the simple version

- **Follow the chain of reasoning, not topics.** Each section opens from the one before.
- **Put the mechanism early,** right after the evidence. It tells the reader why to care.
- **Your view, their evidence.** Sources are evidence, never authorities. Mark your view with a
  fixed lead such as `My read:`.
- **End with the open questions.** They are half the value.
- **Cut the noise:** narrating your own learning, praising sources, throat-clearing, and
  paragraphs that are really lists.

`references/voice.md` has before-and-after pairs. `references/memo-shape.md` has the section
skeleton, the appendix rule, and when a diagram or a companion inventory earns its place.

## What simplifying must not lose

- **Hedges.** "May" and "only when" carry confidence. Removing them changes the claim.
- **Quotes, verbatim.** If you cannot reproduce it exactly, paraphrase without quote marks.
- **Numbers with their scope.** "p95 went from 180 ms to 240 ms on 1 surface", not "latency got
  worse".
- **Who said what,** and every reference, so each claim can be traced.
