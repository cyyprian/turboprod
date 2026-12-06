# Work order template

Fill every section; the worker receives nothing but this issue and its comments. Delete the guidance lines in *italics*.

```markdown
## Goal
*One or two sentences: the outcome, not the steps.*

## In scope
- *What this task owns: files, modules, behavior.*

## Out of scope
- *Adjacent things this task must NOT touch, and which task owns them (#X).*

## Acceptance criteria
- [ ] *Observable, checkable result.*
- [ ] *Tests / checks that must pass.*

## Context
*Relevant research notes, decisions from the interview, pointers to code (path:line). Enough that the worker does not have to re-research the whole request.*

## Git
- Base branch: `issue/<N>-<slug>` *(sub-task)* | `dev` *(sibling)*
- Work branch: `issue/<M>-<slug>`
- PR target: same as base branch
- Worktree: `.worktrees/issue-<M>`

## Links
- Coordinator: #<N>
- Type: sub-task | sibling
- Depends on: #X, #Y *(or none)*

## Mailbox
Report only through comments on this issue, first line exactly one of:
`### 📬 needs` (something outside this scope — then stop) ·
`### 📬 question` (a decision you cannot make — then stop) ·
`### 📬 done` (PR opened, with link).
The coordinator answers with `### 📬 resolved` or `### 📬 changes` and re-dispatches you.
```
