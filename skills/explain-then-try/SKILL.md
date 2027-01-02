---
name: explain-then-try
description: >
  Keep a record of a long search where many paths fail, and explain all results together before
  more attempts. Use it for a bug with an unknown cause, slow code after the obvious fixes failed,
  tuning, or an experiment over several sessions. Use it for "we tried everything", "why does
  nothing work", "continue the investigation" or "record what we tried". Do not use it for a
  small task, or when you know the cause.
---

# Explain, then try

One search has one document. A list of attempts saves repeated work. An explanation of the
attempts shows where to look next.

## 1. Start

1. Find the document: `backlog doc list -l search --plain`. Read each title, because
   `backlog search` can miss a document when your words are different.
2. Read it: `backlog doc view <id> --plain`. Treat its claims as evidence to check, not as facts.
3. If there is no document for this question, create one:
   `backlog doc create "Search: <question>" -p searches -l search -c "$(cat <file>)"`.
4. If the repo has no Backlog.md project, use `docs/searches/<question>.md` and edit it directly.
   Do not set up Backlog.md unless the user asks.

The document has these parts:

```markdown
## Question
What we want, how we measure it, and the value that is good enough.

## Best so far
The result, and how to get it again.

## Explanation
One explanation for all results. Results that do not agree with it. Another explanation that is possible.

## Paths
- <idea>: <result>. Evidence: <command, number, file or commit>. Measured with: <what else was set or true>. Try again if: <what must change>.

## Next
The test that can prove the explanation wrong, and the result that you expect. Then other ideas.
```

## 2. Explain before you try more

Do this when the document already has results. Do it again after about 10 measurements, or after
3 in sequence without a better result. Each measurement counts. Let a batch end first.

1. Write one explanation that agrees with all results, also with the changes that did nothing.
   "No effect" is a result: ask what can hide the effect.
2. Name the results that do not agree. Change the explanation until it agrees, or say that it
   does not.
3. Write a second explanation that is possible. Find a test for which the two expect different
   results.
4. Write the result that you expect in the document. Then run that test first. You do not need
   this for each later attempt.
5. If the result is different, correct the explanation before you continue.
6. Use the explanation to choose the next attempts, also when they are far from the best result.

## 3. Record

1. Record each path, also when it failed. Give the evidence and the conditions. Save after each
   slow attempt. For quick attempts, save each time you explain, and before you stop.
2. For many similar runs, use a table with all runs, and write the conclusions below it.
3. Change one thing when you need to know the cause. Change a group when attempts are few. Then
   say that you do not know which change did it.
4. Do not write "impossible", "maximum" or "dead end" without a proof. Write what you measured.
5. When an explanation is wrong, replace it. Keep one line that says why it was wrong.
6. Do not put passwords, keys or private data in the document.

To save, write the full new text to a temporary file, and do not commit that file. `--content`
replaces the whole text, so read the document again first if another agent can change it. Then run
`backlog doc edit <id> --content "$(cat <file>)"`, and view the document to check it.

## 4. Stop

Before you end the session, bring **Best so far**, **Explanation** and **Next** up to date. The
next agent reads only the document. When the question is answered, write the answer at the top.
If it sets a rule for later work, also record a decision or a lesson. Then archive the document:
`backlog doc archive <id>`.
