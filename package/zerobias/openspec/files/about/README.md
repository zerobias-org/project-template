# About this template

${projectName} was made from the **OpenSpec project** template. This page says what the template set up and where to start.

## What you have

| Part | What is there |
|---|---|
| Boards | **Changes** (the default board): specs, questions, decisions and research for each change. **Tasks**: the work that builds each change, and releases |
| Notes | Two notebooks: Meeting notes and Status updates |
| Documents | The folders Specs, Changes, Archive, Templates, Skills and About this template |
| Starter documents | In Templates: the four OpenSpec templates (`proposal-template.md`, `spec-template.md`, `design-template.md`, `tasks-template.md`) and their license |
| Starter tasks | `Baseline spec: ${projectName}` and `Propose the first change` on Changes |

You can change the boards, notebooks and folders. The project type and lifecycle stay the same.

## Where to start

1. Open the task `Baseline spec: ${projectName}`. Write the spec of the system as it is today, one `Specs/<capability>/spec.md` for each capability.
2. Open the task `Propose the first change`. Make `Changes/<change-name>/proposal.md` from `Templates/proposal-template.md`.
3. Write the delta specs, the design and the tasks of the change in its folder. Put the build work on Tasks.
4. When the change ships, merge its delta specs into the living spec in Specs, and move its folder to Archive.
5. Write a status update in the Status updates notebook each week, and meeting notes in Meeting notes.

## The tutorial

`tutorial.json` in this folder is the tutorial that the project page shows. Open it again from the **Actions** menu.

## Working with an AI agent

`OPERATING.md` in the Documents root is for your AI agent. It says how to connect the agent to ZeroBias. The `Skills` folder has the skill that lets the agent work in this project. The skill makes the capability and change folders, and does the archive step.
