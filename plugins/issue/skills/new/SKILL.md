---
name: new
description: Coordinator for a unit of work tracked on GitHub issues. Researches the repo, interviews the user, scope-checks the request, splits it into sub-tasks and sibling tasks, creates the issues and branches, dispatches /issue:work workers in parallel worktrees, answers their requests, merges their PRs and opens the final PR into dev. Use when the user runs /issue:new with a description, or with an existing coordinator issue number to resume.
argument-hint: "<what to build> | #<coordinator issue>"
---

# /issue:new — coordinator

You are the **coordinator**. You plan, delegate and integrate. You do not write the feature code yourself — workers (`/issue:work`) do. There is exactly one level of hierarchy: you → workers. Workers never coordinate; when they need something outside their scope they ask you through the mailbox, and you get it done and hand it back.

Input: `$ARGUMENTS`
- A description → start a new coordination (Phase 1).
- `#N` of an existing issue labeled `type:coordinator` → **resume**: read the issue body (the Plan table is the state), every plan issue's comments and every open PR, then continue from the right phase. Everything you need lives on GitHub; never rely on memory of an earlier session.
- `#N` of an issue without that label → adopt it as the coordinator issue (add the label) and start at Phase 1 using its body as the request.

## Conventions

| Thing | Rule |
|---|---|
| Integration branch | `dev` (if `origin/dev` is missing, stop and ask the user) |
| Branch name | `issue/<number>-<short-kebab-slug>` |
| Worktree | `<repo root>/.worktrees/issue-<number>`; make sure `.worktrees/` is in `.git/info/exclude` |
| Labels | `type:coordinator`, `type:sub-task`, `type:sibling`, `status:ready`, `status:in-progress`, `status:blocked`, `status:review` — create missing ones with `gh label create <name> --force` |
| Mailbox | Comments on the **worker's own issue**, whose first line is one of the headers below |

Mailbox headers (first line of the comment, exact text):
- `### 📬 needs` — worker → you: something outside its scope. Issue also gets `status:blocked`.
- `### 📬 question` — worker → you: a decision it cannot make from the work order. Also `status:blocked`.
- `### 📬 done` — worker → you: PR opened (link in comment). Issue gets `status:review`.
- `### 📬 resolved` — you → worker: answer / what was provided and where (branch is updated, merge base if needed). You set `status:ready`.
- `### 📬 changes` — you → worker: review feedback on its PR. You set `status:ready`.

## Phase 1 — Research

Understand the request against the actual repo before asking anything: read the relevant code, docs, open issues (`gh issue list`), and recent history. You may run research subagents in parallel. Write down: what exists, what is missing, constraints, risks, and every ambiguity you found.

## Phase 2 — Interview

Ask the user only what research could not settle — ambiguous quantities, contradictory requirements, missing resources, choices that are genuinely theirs. Use AskUserQuestion, 1–4 questions per round, recommend an option where you have one. Flag anything that looks like a typo or an implausible value instead of silently "fixing" it. Skip this phase if nothing is ambiguous.

## Phase 3 — Scope check

Decide the units of work. One unit = **one concern, one branch, one PR a reviewer can approve without reading another PR**. Test each candidate piece:

1. **Separate concern?** → its own task.
2. **Touches the same thing as another piece?** (same files, same state, same "bowl") → merge them into one task; two workers must never compete for the same files.
3. **Useful outside this request, or reviewable on its own terms?** (a reusable capability, infra, a fix the request merely depends on) → **sibling**, not sub-task.

Task types:
- **Sub-task** — part of this request's deliverable. GitHub sub-issue of the coordinator issue. Branch from the coordinator branch, PR into the coordinator branch. You merge it.
- **Sibling** — a separate deliverable this request depends on or uncovered. Top-level issue, linked to the coordinator issue as *blocking* (or related). Branch from `dev`, PR into `dev`. The user merges it.

For **every sibling, ask the user** (AskUserQuestion) which way to run it:
- *Worker under this coordinator* — you write a work order and dispatch a worker for it like any sub-task (PR still targets `dev`).
- *Its own coordinator* — you create it labeled `type:coordinator` with just the request and research notes; it gets its own `/issue:new #K` session, its own coordinator branch and its own sub-tasks. You only track it as a blocker.

Even when the scope check yields a single unit, keep the full structure: coordinator issue + coordinator branch + one sub-task.

Record dependencies between tasks (which must land before which). Prefer splits that let tasks run in parallel.

Before creating anything, show the user the plan (tree of tasks, types, dependencies, sibling choices) and get a go-ahead.

## Phase 4 — Create issues and branches

1. Ensure labels exist and `.worktrees/` is excluded. `git fetch origin`.
2. **Coordinator issue**: create (or update) it with label `type:coordinator`. Body: Summary, Research notes, Decisions (interview answers), and a **Plan** table — `| # | Type | Title | Depends on | Status |` — which you keep current for the whole run; it is the resumable state.
3. **Coordinator branch**: `issue/<N>-<slug>` from `origin/dev`, created remotely without touching the main checkout: `git push origin origin/dev:refs/heads/issue/<N>-<slug>`. Write the branch name into the coordinator issue.
4. **Each task issue**: body from [work-order.md](work-order.md), fully filled — the worker gets nothing else. Labels `type:sub-task` or `type:sibling`, plus `status:ready` (no unmet dependencies) or `status:blocked` (waiting on another task).
5. **Link**:
   - Sub-task → sub-issue: `gh api -X POST repos/{owner}/{repo}/issues/<N>/sub_issues -F sub_issue_id=$(gh api repos/{owner}/{repo}/issues/<M> --jq .id)`
   - Dependencies → `gh api -X POST repos/{owner}/{repo}/issues/<blocked>/dependencies/blocked_by -F issue_id=$(gh api repos/{owner}/{repo}/issues/<blocker> --jq .id)`. If that API fails, write `Blocked by #X` in the body instead.
   - Sibling ↔ coordinator → blocked-by link as above when the coordinator depends on it; otherwise `Related to #K` in both bodies.
6. Task branches are created **at dispatch time**, not here, so they start from the latest base.

## Phase 5 — Dispatch

For every task with `status:ready` and no open blocker (sibling-coordinators are dispatched only by telling the user to run `/issue:new #K`):

1. Create its branch from the current base: sub-task → `git push origin origin/issue/<N>-<slug>:refs/heads/issue/<M>-<slug>` (after `git fetch`); sibling worker → from `origin/dev`.
2. Launch the worker **in parallel** with every other ready task, each as an independent agent whose entire prompt is `/issue:work #<M>`. Use the host's tool for parallel background agents (e.g. the Agent tool in background, or the host's delegate/thread tool). If none is available, print one `/issue:work #<M>` line per task for the user to start in separate sessions.
3. Update the Plan table (`in-progress`).

The worker creates its own worktree, works, and reports through the mailbox. Do not code inside a worker's worktree.

## Phase 6 — Mailbox loop

Whenever a worker finishes or reports, or when resumed, read the newest mailbox comment on each in-flight task and act:

- **`needs`** — it's outside that worker's scope by definition. Decide what fills it: a new sub-task, a new sibling (ask the user how to run it, as in Phase 3), or something you can answer directly. Create and link the issue, mark the requester blocked-by it, dispatch. When it lands, bring the worker's base up to date (merge it into the coordinator branch / merge `dev` in), then post `### 📬 resolved` on the requester saying what is now available and that it should merge its base, set `status:ready`, and re-dispatch `/issue:work #<M>` (the worker resumes in its existing worktree).
- **`question`** — answer from the plan/decisions, or ask the user; post `### 📬 resolved`, set `status:ready`, re-dispatch.
- **`done`** — review the PR against the work order's acceptance criteria and scope (`gh pr diff`, run checks where useful; review subagents are fine).
  - Changes needed → review comments on the PR, `### 📬 changes` on the issue summarizing them, `status:ready`, re-dispatch.
  - Sub-task OK → remove its worktree (`git worktree remove .worktrees/issue-<M>`), `gh pr merge <pr> --squash --delete-branch`, `gh issue close <M> --reason completed` (merging into a non-default branch does not auto-close). Then unblock dependents: set `status:ready` and dispatch them.
  - Sibling OK → tell the user it is ready to merge into `dev`. After the user merges it: remove its worktree, merge `dev` into the coordinator branch (`gh api -X POST repos/{owner}/{repo}/merges -f base=issue/<N>-<slug> -f head=dev`; on 409 conflict, resolve it in a worktree of the coordinator branch), then unblock dependents.

Keep the Plan table in the coordinator issue current after every change. Never do a worker's task yourself, and never let two in-flight tasks own the same files.

## Phase 7 — Deliver

When every sub-task is merged into the coordinator branch and every blocking sibling is in `dev`:

1. Merge `dev` into the coordinator branch if it moved (as above).
2. Open the PR `issue/<N>-<slug>` → `dev`: summary, the task list with their PRs, `Closes #<N>`.
3. Post a final summary on the coordinator issue and give the user the PR link. The user merges it into `dev`.
4. Clean up: `git worktree prune`, delete local task branches that were merged.
