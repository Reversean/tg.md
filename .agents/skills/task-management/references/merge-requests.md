# Merge requests

Every result reaches `main` through an MR. Apply the [general lifecycle rules](lifecycle.md).

- Describe the result the merged MR delivers. Record the task branch and its worktree path in the task. Add the MR URL when it opens.
- Give code delivery tasks ACs for the applicable lint and test commands and their expected results. Name the affected public interface in behavior ACs where relevant.
- Create a task branch from `main`. Inside a change, create it from the branch below it in the stack, or from `main` once that branch is merged.
- Merge the stack of a change from the specification branch up.
- Start the description of every MR in a stack from the `stack` template. Keep the list of the stack's MRs current in every open MR as the stack grows.
