# About this template

${projectName} was made from the **Compliance audit readiness project** template. This page says what the template set up and where to start.

## What you have

| Part | What is there |
|---|---|
| Boards | **Gaps & Remediation** (the default board): gaps and remediation tasks. **Evidence**: evidence tasks. **Auditor Requests**: the requests from the auditor. **Decisions & Questions**: open questions and decisions |
| Notes | Three notebooks: Status updates, Auditor meetings and Walkthrough notes |
| Documents | The folders Scope, Policies, Evidence, Auditor Requests, Reports, Archive, Skills and About this template |
| Starter documents | In Scope: `audit-calendar.md` (the audit dates) |
| Starter tasks | `Confirm the audit scope and period` and `Choose the audit firm` on Decisions & Questions. `Gap analysis: ${projectName}` on Gaps & Remediation. `Schedule the auditor kickoff` on Auditor Requests |

The audit scope is data, not a document. It is the boundary of this project and the boundary's standard baseline for the framework.

You can change the boards, notebooks and folders. The project type and lifecycle stay the same.

## Where to start

1. Open the task `Confirm the audit scope and period`. Check the standard baseline of the boundary, then record the report type and the audit period.
2. Choose the audit firm, and put the fieldwork dates in `Scope/audit-calendar.md`.
3. Do the gap analysis. Add each gap as a remediation subtask of `Gap analysis: ${projectName}`.
4. Put each auditor request on Auditor Requests. Put the evidence for it on Evidence, and link the evidence task to the request with `satisfies`.
5. Write a status update in the Status updates notebook each week, and notes from each auditor meeting in Auditor meetings.

## The tutorial

`tutorial.json` in this folder is the tutorial that the project page shows. Open it again from the **Actions** menu.

## Working with an AI agent

`OPERATING.md` in the Documents root is for your AI agent. It says how to connect the agent to ZeroBias. The `Skills` folder has the skill that lets the agent work in this project.
