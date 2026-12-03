# Voice: before and after

Every pair below is the kind of edit this format needs repeatedly. The left column is what a
competent first draft produces. The right column is what survives.

The examples use an invented scenario so the pattern stays visible: a company with several
documents about adding demand forecasting to an order-fulfilment stack. `Tidewater` is the
request orchestrator, `Harbour` is the platform architecture document, `Switchyard` is a
runnable prototype. Substitute your own subject.

The reason these all need fixing is the same. A synthesis memo is read by people who want to
know what is true and what you think. Anything about the *process* of finding out, or about
how good someone else's document is, spends the reader's attention without paying it back.

## 1. Characterization instead of the fact

The most common tell. A characterization stands where the fact should be, with a metaphorical
verb, no main verb, and a closing aphorism.

| Draft | Keep |
|---|---|
| "**Survives only as a rate.** Denominator of play rate and skip rate, aggregated to widget. Nothing downstream can ask which source produced the row." | "**No source information is kept.** We only get play rate and skip rate per widget. So we cannot tell which source an entry came from." |
| "A sequence nobody can slice is an archive." | "If we cannot slice it, it is storage we cannot query." |
| "A target attached, nobody holding it." | "There is a target, and no owner." |
| "Readiness runs opposite to the plan." | "The plan picks the least ready surface." |

Three rules cover it.

- **Lead with the fact, not your name for it.** "No source information is kept" is checkable.
  "Survives only as a rate" is your reading of it.
- **Plain verbs, and say "we".** Data is written or it is not. It does not survive or die, and
  fields do not go to die. "We cannot tell" beats "nothing downstream can ask".
- **Cut the last line if it only restates the point more memorably.** Keep it only when it is
  a consequence the reader could not derive.

## 2. Self-correction narration

The draft wants to show its work. The reader does not need the learning curve, and narrating
a correction makes a finding sound like a mistake.

| Draft | Keep |
|---|---|
| "I thought I was raising something new. I was not. Harbour ranks this eighth." | "Harbour reaches the same hole from the platform side, ranked eighth of 8 largest gaps." |
| "I assumed that half was simply missing. It is not, and the correction matters because it makes this a cheaper problem than I thought." | "The data exists. What is missing is one field on the published row." |
| "That changes what I think I am proposing." | "So the gap is agreed and the number does not exist. A target attached, nobody holding it." |
| "Logging is better than I expected." | "Logging is partly there, and the gap is not where the plan assumes." |
| "I used to open this section by saying we already have a threshold." | "What we ship sits in the current-state column:" |

The test: if removing the clause loses no fact, it was narration.

## 3. Deference

Praising a source is not a finding, and borrowing its judgment as your conclusion means the
memo has no author.

| Draft | Keep |
|---|---|
| "Switchyard is the clearest description of how this would actually work that I have found." | "Switchyard has the mechanism the planning docs leave implicit." |
| "Harbour treats this as a platform problem. I think that is the more useful framing, because it gives the work an owner." | "Harbour reaches it from the platform side and puts numbers on it." |
| "Harbour answers the question and names the component. I think that settles it." | "A proposed home exists. [what it says] … The binding clause is the last one: this cannot be evaluated without the logging above." |
| "That is a cleaner answer than I had." | cut entirely, or state the answer |
| "That is the table I was asking for." | "That is the same table the planning docs need, described from the platform side." |

Describe what the source says. Then say what you make of it, marked as yours.

## 4. Throat-clearing

Announcing content instead of delivering it. The fix is almost always a bold label.

| Draft | Keep |
|---|---|
| "One caveat I would not skip. The 2 source paths null out each other's fields…" | "**The cap on all of it.** The 2 source paths null out each other's fields…" |
| "4 things about how it connects, which is what I actually wanted to know." | "How it connects:" |
| "2 things I take from this." | cut; the 2 claims stand on their own |
| "There is also a definition of the thing to build." | "**Shape defined:** the decision log is …" |
| "One thing to check before leaning on any of this." | "**Check first.**" |
| "5 things I would want on the table for that conversation." | "Context for that conversation:" |
| "One caution on all of the above:" | "Caveat:" |
| "One thing I would ask before any of it." | "First, one question." |
| "That sentence is where I expected to stop. It is not the whole picture, because the data does exist." | "**The data does exist, though.**" |

## 5. Reading-method narration

The reader does not need to watch you lay documents side by side.

| Draft | Keep |
|---|---|
| "Put the planning docs next to Harbour and the same finding appears in a different vocabulary." | "Harbour reaches the same hole from the platform side." |
| "Reading that next to the threshold question settles it." | "'How much to hold back' is the knob column with a component to live in." |
| "2 other docs reach the same conclusion from different directions." / "3 independent arrivals at one answer." | "Switchyard hits the same wall and logs it as a risk: [quote]" |
| "Switchyard is worth reading next to this, because it builds the in-run half of my assumption." | "Switchyard builds the in-run half, and goes further than any planning doc on the record itself." |

## 6. Paragraphs that are really lists

3 parallel claims in a paragraph is a list that has not been formatted yet. Bold the
claim, bullet the evidence, and a reader can scan the memo in 30 seconds, then come back
for the parts that matter to them.

Draft:

> The audit job stamps each order with where it came from, and hourly rollups reduce those
> stamps to counts per supplier and per channel over 7, 14 and 28 days, so there is no run
> entity, no session stitching and no ordered action log, and the design note says the same
> about the request layer.

Keep:

> **The audit job** stamps each order with where it came from. Hourly rollups reduce those
> stamps to counts per supplier and per channel over 7, 14 and 28 days. No run entity, no
> session stitching, no ordered action log. The design note says the same about the request
> layer: **"state exists only at request scope."**

## 7. Marking your own view

Pick one marker and use it consistently, so a reader skimming can tell evidence from
judgment without re-reading.

- `**My read:**` for a conclusion drawn from the evidence just presented
- `**My hypothesis:**` for something you believe but have not shown
- `I lean Dana's way, because …` when taking a side in someone else's disagreement, with the
  reason, and say if the objection is still reasonable

Avoid stacking these. If 3 consecutive paragraphs are all marked as your read, the
evidence has gone missing.

## 8. Things that look like tightening but are damage

- Dropping a hedge. "may have regressed" to "regressed" is a different claim.
- Merging 2 numbers into a comparative. "p95 went 180 ms to 240 ms" to "latency got worse"
  loses the only part anyone can act on.
- Tidying a quote. Once it is in quote marks it is exact, or it is not a quote.
- Cutting the "what I did not read" list to look more thorough. It does the opposite.
- Replacing a specific name with a role. "Dana asked" is checkable; "someone raised a
  concern" is not.

## 9. Mechanical pass

Last, not first, because these rules will happily shorten a sentence into a wrong one.

- Sentence length cap, one instruction per sentence
- Active voice unless the actor is genuinely unknown
- No semicolons, no em dashes (both usually mark a sentence that wants splitting)
- No hedge stacking ("it is important to note that this may potentially help")
- No marketing adjectives (seamless, robust, powerful, cutting-edge)
- No nominalization ("perform an analysis of" to "analyze")
- One name per thing, used every time

Run a linter if one is available and report the number, because it is a cheap signal that
the pass actually happened. Violations inside verbatim quotes stay. Say which ones those are
rather than editing the quote.
