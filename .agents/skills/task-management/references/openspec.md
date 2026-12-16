# OpenSpec tracking

Track overall progress in a feature task named `<change-name>`. Reference the change directory and add these child tasks:

- `Propose <change-name>`
- `Implement <change-name>`
- `Finalize <change-name>`

Apply the [decomposition rules](decomposition.md). For an OpenSpec tracking parent, make each child AC its task ID alone. The parent tracks its children without a separate review.

The change is delivered as one [stack of MRs](merge-requests.md): the specification branch, the implementation branches and the finalization branch.

## Propose, including exploration

- Create the specification branch from `main` and scaffold the change on it.
- Plan in this order: exploration if needed, proposal, changed capabilities, requirements, scenarios, design, implementation plan. Follow the active schema's dependencies and omit skipped artifacts.
- Open the MR with the first artifact, then present each following step in it: move the task to `Review` and wait for approval before continuing. Approve capabilities before moving to requirements and requirements before scenarios. Return to `In Progress` for revisions or the next step.
- Track long, independent investigations as spike child tasks. Keep routine source inspection within the proposal task.
- Give each applicable artifact one AC naming the output and how to verify its content. Give each decision or question one AC pointing to its recorded outcome or answer. Check only approved results.
- Record the decisions of the change on the specification branch. Link relevant sources and canonical decisions in Backlog. Record results and deviations in implementation notes.
- Merge the MR after the final approval.

## Implement

- After the implementation plan is approved, draft delivery tasks under `Implement <change-name>` and verify the links before starting work.
- Give each independently mergeable result one task, one implementation branch and one MR. Stack each implementation branch on the previous one.
- Quote each approved checklist item's ID and text in the delivery task. Before checking an item off, match both against the current checklist and verify the result. Resolve changed or missing text first. Track merge separately in Backlog.
- Describe integration checks by deliverable and observable outcome. Keep results and deviations current in implementation notes.

## Finalize

- Create the finalization branch from the last implementation branch. Sync the main specs and archive the change on it.
- Before opening the MR, verify that required artifacts and checklist items are complete and delivery tasks are `Done`.
- Show any pending main-spec syncs and obtain approval for the sync choice and archive in the MR. After the stack merges, verify the agreed main-spec outcome on `main`, then confirm the linked archive exists and the change is no longer active.
