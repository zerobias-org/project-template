# ${projectName}: how to write requirements

Program id: `${projectId}`

This file is a guide. It holds no requirements. Each requirement is a task, so that it is data that other tools can read and link to.

## Where the data is

| Data | Where |
|---|---|
| The charter: area, owner, the projects in scope, review cycle | The `Charter: ${projectName}` task on Decisions & Questions |
| One requirement | A `pmSpec` subtask of the `Requirements baseline: ${projectName}` task on Requirements |
| A change to a requirement, or an exception | A `pmDecision` task on Decisions & Questions, linked to the requirement task |
| The result for one measured project | A task on Conformance, and its conformance report |

To list the requirements, list the subtasks of the baseline task.

## How to write a requirement

1. Create a `pmSpec` subtask of the baseline task. Name it `REQ-<nnn>: <short name>`.
2. Give it the next id: `REQ-001`, `REQ-002`, and so on. Never reuse or change an id.
3. Write one testable statement with SHALL.
4. Start the task description with this section. Keep the labels exactly as written, so the values can move to task fields later.

```markdown
## Requirement

- requirementId: REQ-001
- requirementVersion: 1
- requirementStatus: draft
- statement: The system SHALL ...
- rationale: <why>
- source: <law, standard, policy or decision>
- appliesTo: <which projects or systems>
- measure: <the evidence that shows it is met>
```

`requirementStatus` is one of `draft`, `active` or `retired`.

## How to change a requirement

1. Create a `pmDecision` task on Decisions & Questions for the change.
2. Link the requirement task to the decision with the link type `informed_by`.
3. After the decision, edit the requirement section. Increase `requirementVersion` by 1.
4. Do not delete a requirement. Set `requirementStatus` to `retired`.

The task history keeps each earlier version. The `informed_by` links give the reason for each change.
