# Task lifecycle

Use this lifecycle unless the task type specifies another one.

```mermaid
stateDiagram-v2
    s0: Draft
    s1: To Do
    s2: In Progress
    s3: Review
    s4: Done
    [*] --> s0
    [*] --> s1
    s0 --> s1 : promote
    s1 --> s2
    s2 --> s3 : PR open
    s3 --> s2 : changes required
    s3 --> s4 : PR merged + AC checked
    s4 --> [*]
```

- Create tasks as drafts unless asked otherwise. Promote a draft only when asked or required. When work starts, promote the draft and add its initial dependencies and references.
- Always use plain task titles without Markdown or redundant numbering. Keep task status current and leave `ordinal` unset.
- Move the task to `Review` when its PR is open, and back to `In Progress` when the review requires changes.
- Before marking a task `Done`, check that its PR is merged and all its ACs are met and checked off.

## Implementation notes

Record incidents, questions as they arise, answers when known, user feedback, and decisions. Separate distinct records with `---`. You can append updates to an existing record without a separator. Keep the original question when recording its answer.
