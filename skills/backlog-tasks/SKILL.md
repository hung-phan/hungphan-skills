---
name: backlog-tasks
description: >
  Use Backlog.md, the backlog CLI, as the task queue and the decision record when you divide work
  across agents, subagents and worktrees. Use it with delegate-and-verify when the repo has a
  backlog/ folder. Use it for "add a task", "what is ready", "claim a task", "record the decision"
  or "backlog". Do not use it in a repo with no Backlog.md project, unless the user asks to set
  one up.
---

# Backlog tasks

Backlog.md keeps tasks and decisions as Markdown files in `backlog/`. Add `--plain` or `--json`
to each command. Change the records only with the `backlog` command. Do not edit the files by
hand, because the command also updates the links and the history.

## Set up

1. Find the project. Run `backlog task list` in the current folder, then in each parent folder.
   Use the first folder where it finds a project.
2. If no folder has a project, ask the user which folder to use. Do not select the folder yourself.
3. In that folder, run `backlog init <name> --defaults`. Add `--no-git` if the folder has no git.
4. If the folder is in a git repo, commit `backlog/` and the Backlog section that `init` adds to
   `AGENTS.md`. Make sure that git does not ignore `backlog/`: `git check-ignore backlog` must
   print nothing. A linked worktree does not get ignored files, so it cannot see the tasks.

## When the project is not in your folder

1. Run each `backlog` command in the project folder: `cd <folder> && backlog ...`. Backlog does
   not find a project in a parent folder.
2. Give each child agent the project folder path.
3. If the project folder has no git, the records have no history. Archive a finished task, and
   keep its file.

## 1. Divide

1. Before you create a task, run `backlog search "<topic>"`.
2. Create one task for each outcome: `backlog task create "<title>" --ac "<check>" --dep task-<n>`.
3. Write each acceptance criterion as a command and its result, for example "`make test` exits 0".
4. Read `backlog task list --ready` for the tasks that can start, and `backlog task flow` for the
   order.
5. Claim a task before work starts: `backlog task edit <id> -a @<agent>`. If Backlog refuses,
   another agent holds the task. Select a different task. Use `--take-over` only when the holder
   stopped.
6. Give each claimed task its own worktree. Backlog reads the claims in all linked worktrees. It
   does not read the claims in a separate clone.

## 2. Brief

Give the agent the task id. Tell it to read `backlog task <id>`. Tell it to add its progress, and each approach that did not
work, with `backlog task edit <id> --append-notes "<note>"`.

## 3. Verify and finish

1. When the command of a criterion passes, run `backlog task edit <id> --check-ac <n>`.
2. When a Definition of Done item passes, run `backlog task edit <id> --check-dod <n>`. Backlog
   does not refuse the final status while one of these items is open. Mark each item before you
   finish.
3. If a criterion is wrong, remove it with `--remove-ac <n>`, and add the reason with
   `--append-notes`.
4. Run `backlog config get statuses`. The last status is the final status.
5. Finish with `backlog task edit <id> -s "<final status>" --final-summary "<changes, commands, exit
   codes>"`. Backlog refuses the final status while a criterion is open. Do not use `--force`.
6. Create a task for each review finding that you must fix.

## 4. Decide

1. Ask the human in the conversation, or through the channel that your harness reads. Do not ask
   with `backlog task ask`.
2. After the human answers, record it with `backlog task ask <id> "<question>"` and
   `backlog task answer <id> <n> "<answer>"`.
3. If the answer sets a rule for more than one task, run
   `backlog task promote-answer <id> <n> --title "<rule>"`. Then run
   `backlog decision accept <decision-id>`.
4. For a decision that you make, run `backlog decision create "<choice>" -s accepted` with
   `--context "<evidence>"`, `--alternatives "<what you rejected, and why>"` and
   `--consequences "<what a later change must respect>"`. Link it with
   `backlog task edit <id> --add-decision <decision-id>`.
5. If a review finding is wrong, create a decision that keeps the current behavior. Put the
   finding and the reason in `--alternatives`.
6. To change a decision, run `backlog decision supersede <old-id> --with <new-id>`. Do not edit
   the old decision.

## 5. Clean up

1. Archive each finished task: `backlog task archive <id>`.
2. Record a blocker in the task notes. Then continue with a different ready task.
