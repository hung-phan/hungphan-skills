# Voice: before and after

The reader wants to know what is true and what you think. Anything about how you found out,
or how good someone else's doc is, costs attention and pays nothing back. The examples use the
same invented scenario as `finding-patterns.md`.

## 1. The fact, not your name for it

| Draft | Keep |
|---|---|
| "**Survives only as a rate.** Aggregated to supplier." | "**We keep no per-order record.** We only keep a rate per supplier." |
| "A target attached, nobody holding it." | "There is a target, and no owner." |
| "Readiness runs opposite to the plan." | "The plan picks the least ready part first." |

Lead with the checkable fact. Use plain verbs and "we": data is written or it is not, it does
not "survive" or "die". Cut a closing line that only restates the point more memorably.

## 2. No narration of your own learning

| Draft | Keep |
|---|---|
| "I thought I was raising something new. I was not. Harbour ranks this eighth." | "Harbour ranks the same gap eighth of 8." |
| "I assumed it was missing. It is not, which makes this cheaper." | "The data exists. 1 field is missing from the stored row." |

If removing the clause loses no fact, it was narration.

## 3. No deference

| Draft | Keep |
|---|---|
| "Switchyard is the clearest description I have found." | "Switchyard has the mechanism the planning docs leave out." |
| "Harbour names the component. I think that settles it." | "Harbour proposes a home for it. [What it says.] My read: [yours]." |

Say what the source says. Then say what you make of it, marked as yours.

## 4. No throat-clearing or method narration

| Draft | Keep |
|---|---|
| "One caveat I would not skip. The 2 paths null each other's fields." | "**The cap on all of it.** The 2 paths null each other's fields." |
| "2 things I take from this." | cut, and let the 2 claims stand |
| "Put the planning docs next to Harbour and the same finding appears." | "Harbour reaches the same gap from the platform side." |

Replace an announcement with a bold label, or delete it.

## 5. Lists, not dense paragraphs

3 parallel claims in 1 paragraph is a list. Bold the claim, then give the evidence.

> **The audit job** stamps each order with its source. Hourly rollups reduce those stamps to
> counts per supplier over 7, 14 and 28 days. There is no ordered action log. The design note
> agrees: **"state exists only at request scope."**

## 6. Mark your view

Use 1 marker every time, so a skimming reader can tell evidence from judgment.

- `**My read:**` for a conclusion from the evidence just shown.
- `**My hypothesis:**` for a belief you have not shown.
- `I lean Dana's way, because …` when you take a side. Say if the other side is still reasonable.

If 3 paragraphs in a row are marked as your read, the evidence went missing.

## 7. The mechanical pass, last

Do this last, because these rules can shorten a sentence into a wrong one.

- Short sentences, active voice, no semicolons.
- No hedge stacking and no marketing adjectives.
- Verbs, not nouns: "analyze", not "perform an analysis of".
- 1 name per thing, every time.

Run a linter if there is one. Leave violations inside verbatim quotes, and say so.
