---
name: delegate-and-verify
description: >
  Divide work across agents and subagents, verify the results, then merge or release. Use it for
  "use subagents", "do these in parallel", "get this reviewed", "watch CI" or "ship it". Do not
  use it for a one-step task.
---

# Delegate and verify

## 1. Divide

1. Split the work into tasks. Give each task one outcome that you can verify.
2. Give each task that edits code its own worktree. Merge the worktrees one at a time.
3. Run independent tasks in parallel. Run a dependent task after the task that it needs.
4. Use a cheap model for CI and builds. Use a capable model for review and design.
5. Do not wait for a long task. Continue other work.

## 2. Brief

Send one message for each task with the goal, the files, the outcome, the limits and the result
format. State the outcome as a measurement, for example "the export takes less than 100 ms and
the output does not change". Each claim in the result must name a file, a line or a command. Do
not give your conclusion to a reviewer.

## 3. Verify

1. If you can run the product, use it as a user. Fix each problem that a user sees.
2. Send each change to an independent agent for review. Open each line that a finding names.
3. If a finding is wrong, do not change the code. Record the reason.
4. Tell the reviewer to break the change by running code. Send the review fixes for review too.
   Stop after 3 review rounds, and report the findings that are still open.
5. For each new test, remove its fix and make sure that the test fails.

## 4. Merge and release

1. Run the unit tests and a real session on the commit that you merge.
2. List the changes that are hard to undo, and what you did not verify. Ask a human to review
   changes to authentication, billing, data deletion and migrations.
3. If you have authority, merge and release after all tests pass. If not, ask.
4. If a guard stops you, first find out if the guard is right.

## 5. Clean up

1. Remove each branch, worktree and job that you do not need.
2. Remove each blocker that you can. Record the others, and continue.
