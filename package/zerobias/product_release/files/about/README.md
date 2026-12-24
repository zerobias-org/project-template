# About this template

${projectName} was made from the **Product release** template. This page says what the template set up and where to start.

## What you have

| Part | What is there |
|---|---|
| Boards | **Release** (the default board): the release and its tasks. **Launch**: launch tasks. **Decisions & Questions**: open questions and decisions |
| Notes | Two notebooks: Release meetings and Status updates |
| Documents | The folders Test Results, Launch, Archive, Skills and About this template |
| Starter tasks | `Release: ${projectName}`, `Freeze the release scope` and `Write the release notes` on Release. `Launch review` on Launch |

This project is a phase under its product. The product's specs and backlog stay in the product's project. This project holds only the work of this release.

You can change the boards, notebooks and folders. The project type and lifecycle stay the same.

## Where to start

1. Open the task `Release: ${projectName}`. Link each story in the release to it with `contributes_to`. The stories stay in the product project.
2. Do `Freeze the release scope`. Remove the link from each story that is not in the release.
3. Put the test results in the Test Results folder.
4. Write the release notes in the `Release: ${projectName}` task. That task is the one source of the release notes.
5. Do `Launch review` before the release ships. Put the launch plan in the Launch folder.

## The tutorial

`tutorial.json` in this folder is the tutorial that the project page shows. Open it again from the **Actions** menu.

## Working with an AI agent

`OPERATING.md` in the Documents root is for your AI agent. It says how to connect the agent to ZeroBias. The `Skills` folder has the skill that lets the agent work in this project.
