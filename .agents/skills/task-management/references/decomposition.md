# Decomposition

Consider to decompose complex tasks onto smaller subtasks

### Recommendations (not exact rules to follow)

- Decompose tasks by minimal negotiable scope of results
- Always keep tasks isolated: it may be delivered without parallel or dependant tasks
- Always keep tasks atomic: each should make atomic change that wont break the system and that will be valuable considered dependencies
- Subtask maybe required when different tasks depend on same intermediate result
- Always maintain completeness relatively to original decomposed task
- Each subtask should be testable; perfectly when it cover some of required scenarios; not necessary for intermediate steps

#### Spikes

Spikes may be extracted as subtask too. In fact this is preferable, especially when the expected result is something somewhat more complex than a single quote or fact from a source.

You can make spikes for researches or for technical planning if implementation task is unclear.

## Parent lifecycle

For a parent task without its own deliverable, use this lifecycle:

```mermaid
stateDiagram-v2
    s0: Draft
    s1: To Do
    s2: In Progress
    s3: Done
    [*] --> s0
    [*] --> s1
    s0 --> s1 : promote
    s1 --> s2 : some children in progress or done
    s2 --> s3 : AC checked
    s3 --> [*]
```

- Record the parent on each child task. Keep task IDs in one flat sequence. If the CLI cannot attach a parent without changing the child's ID, ask before editing the parent link directly.
- Give the parent one acceptance criterion per child using the child's `<index>: <title>`, unless the task workflow specifies another format. The parent may have other ACs.
- Check off the corresponding AC when its child reaches `Done`. Mark the parent `Done` when all its ACs are checked.
