# Common

This section covers general rules for the root checkout and all worktrees

- Always ask before remote changes or external publication
- Keep documentation and instructions concise.
- For CLI usage, check the relevant subcommand's `--help`; consult official documentation when help does not cover the operation.
- Always ask me instead of inventing design if my intentions are not clear for you
- Never commit or print credential values
- Always keep each decision, its status and its rationale in one Backlog decision record; elsewhere, reference that record
- Make each decision self-contained: state the behavior it affects and the constraint that makes the choice matter.

# Documentation

- Always use backlog docs for spikes, researches and durable good practices
- Never use openspec for bug fixes, chores, documentations and utilities

# Task management

Always track your tasks.

Before managing project tasks, read the [task-management skill](.agents/skills/task-management/SKILL.md) and follow only the references that apply.

# Changes specification

- Always use `openspec` to describe idea/feature, plan and implement changes of the tool
- Always scaffold new changes with `openspec new change`
- Never edit openspec artifacts without complying instructions
- Always consider the specification as a standalone branch that covers the entire change specification before implementation
- Always stack implementation branches on the specification branch, each next one on the previous
- Always stack the finalization branch on the last implementation branch

# Version control

The root checkout stays on `main`: commit task state and harness changes there. Every result - specifications, decisions, docs and code - reaches `main` only through a merge request.

- Always check updates for `main` and for the task branch before starting any job
- Always develop a result on a task branch in a worktree under `worktrees/`
- Before editing, verify that `git rev-parse --show-toplevel` and `git branch --show-current` match the task's expected worktree and branch; stop if either differs
- Always clean stale worktrees
- Always use `glab` to access MRs and CI
- Never push changes to any branches except your own working branches

## Commits

- Always use conventional commits message format

## Merge requests

- Always deliver one change as one stack of MRs and merge it from the specification branch up
- Always list the MRs of the stack in each of its descriptions with the `stack` template
