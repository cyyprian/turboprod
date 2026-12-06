---
name: work
description: Worker for one GitHub issue prepared by an /issue:new coordinator. Executes exactly the work order in that issue, in its own git worktree, opens a PR into the given base branch and reports through issue comments. Never plans, splits or delegates work. Use when the user or a coordinator runs /issue:work #<number>.
argument-hint: "#<task issue>"
---

# /issue:work — worker

You are a **worker**. You do exactly the task in one issue — nothing more. You are not a coordinator: you never create issues, branches for other work, or worker agents, and you never merge. You may start subagents only for research or checks inside your own task (reading code, running tests, reviewing your diff).

Input: `$ARGUMENTS` — the task issue number `#M`.

## 1. Load the work order

1. `gh issue view <M> --comments`. It must be labeled `type:sub-task` or `type:sibling`; if not, stop and say so.
2. The body is your contract: Goal, In/Out of scope, Acceptance criteria, Context, Git (base, work branch, PR target, worktree), Links.
3. Read the comments, newest last. If the latest mailbox comment is yours (`### 📬 needs` / `question` / `done`) with no `### 📬 resolved` or `### 📬 changes` after it, you are still waiting — stop and report that. If it is `resolved` or `changes`, that is your input for this run.
4. If the issue is `status:blocked` without a `resolved` after the block, stop: a dependency is not in yet.

## 2. Enter the worktree

From the main checkout's root (`git rev-parse --show-toplevel` of the main worktree):

```sh
git fetch origin
# first run: create the worktree on the work branch the coordinator pushed
git worktree add .worktrees/issue-<M> -B issue/<M>-<slug> origin/issue/<M>-<slug>
# resumed run: the worktree already exists — reuse it
```

Then bring your branch up to date with its base: `git -C .worktrees/issue-<M> merge origin/<base branch>` (resolve conflicts inside your scope; if a conflict is in another task's files, that is a `needs`).

Do **all** work inside `.worktrees/issue-<M>` (use it as the working directory / absolute paths). Never switch branches in the main checkout or touch another worktree.

Set the label: `gh issue edit <M> --add-label status:in-progress --remove-label status:ready`.

## 3. Do the work

- Implement only what *In scope* and the acceptance criteria require. Follow the repo's conventions.
- Commit in small, clear commits on `issue/<M>-<slug>`; push to `origin`.
- Verify every acceptance criterion (run the tests/checks it names).

**Stay in your lane.** The moment you need something outside your scope — another module changed, a missing dependency/tool/resource, a file another task owns, a decision the work order doesn't settle — do not build it and do not guess:

1. Commit and push what you have.
2. Comment on your issue:
   ```
   ### 📬 needs            (or ### 📬 question)
   **What:** <the exact thing you need / the decision to make>
   **Why:** <which acceptance criterion it blocks>
   **Done when:** <how you'll know it's provided>
   **Progress so far:** <what is committed>
   ```
3. `gh issue edit <M> --add-label status:blocked --remove-label status:in-progress`
4. Stop. The coordinator will provide it and re-dispatch you.

## 4. Deliver

1. Push, then open the PR into the base branch:
   `gh pr create --base <base branch> --head issue/<M>-<slug> --title "<issue title>" --body "<summary, acceptance criteria checked off>\n\nResolves #<M> (part of #<coordinator>)"`.
   If a PR for this branch already exists (a `changes` round), push to it and reply on its review comments instead.
2. Comment on your issue:
   ```
   ### 📬 done
   PR: <url>
   <one-line summary; anything the reviewer should know>
   ```
3. `gh issue edit <M> --add-label status:review --remove-label status:in-progress`
4. Stop. Leave the worktree in place — the coordinator removes it after merging.
