# Templates

## Gate 1: the memo

```
# <Product name>

Who it is for    <a real person: role, situation, what they do today instead>
Barrier removed  <time, skill or cost, and by how much for that person>
What it is       <1 to 3 sentences. The core concept, no quality adjectives.>
Done looks like  <the end state, stated so someone can check it>
What it is not   <the boundaries, as a list. Longest section.>
Smallest version <the minimum that proves the idea. This is the gate 2 scope.>
```

A weak "what it is not" says "not a full platform". A strong one names the features that people
will ask for, and says no to each: "No team accounts. No export. No mobile app. No settings
other than language."

## Gate 2: the scope-cut list

Write every feature you want, then sort each into 1 of 3 columns.

| Core value | Use an existing tool | Cut |
|---|---|---|
| The thing the memo says it is | Payments, auth, email, hosting, analytics | Everything else |

Only the first column is yours to build in the proof of concept. If the first column has more
than 3 rows, the smallest version is not small enough.

## Gate 3: the behavior sheet

| Column | Holds |
|---|---|
| ID | A stable number, so a failing row can be named in a message |
| Behavior | 1 specific thing the product must do: "Answers in the user's language" |
| Category | Groups rows, for example input handling, safety, tone, accuracy |
| Eval | How you test it: an assertion, a scored set of examples, or a human review |
| Cost of failure | What happens to the user when this row fails, and whether they can undo it |
| Launch-blocking | The floor score. Below it, no release |
| Go-live ready | The score at which users get a good experience |
| Current | The latest measured score, with the date |
| Owner | Who fixes it when it fails |

Rules for the sheet:

- 1 behavior per row. A row with "and" in it is 2 rows.
- Every row has an eval before it has a threshold.
- Sort by the gap between current and launch-blocking. The top row is the next piece of work.
- A feature whose rows stay near 80% and will not move gets removed, not shipped.

## Gate 4: the time-to-magic count

```
Magic moment     <the instant the user sees the unique value>
Steps to it      1. ...  2. ...  3. ...     (count every screen, field and wait)
Removable        <steps that could go: sign-up later, sample data instead of an empty state>
Screenshot test  <what the shareable image shows, and whether it needs a caption>
```

Run the count with a person who has never seen the product. Your own count is always too low.
