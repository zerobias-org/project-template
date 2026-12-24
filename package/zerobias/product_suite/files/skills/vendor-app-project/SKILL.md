---
name: vendor-app-project
description: Operate a ZeroBias project made from the Vendor Portfolio, Product Suite or App Product project template — the vendor preflight, suites, apps, build, review and publish, decisions, risks, meeting notes, status updates and Documents folders. Use when the user asks to read, add or update work in one of these projects in ZeroBias.
---

# Operate a vendor app project in ZeroBias

Three project templates make the projects of a vendor that builds apps on ZeroBias. They nest:

| Template | What the project is | Sits under |
|---|---|---|
| Vendor Portfolio | The root for one vendor | nothing, or another Product Management project |
| Product Suite | One suite of apps | a Vendor Portfolio |
| App Product | One app. The app is the catalog product | a Vendor Portfolio or a Product Suite |

All three are `product_management` projects with an `evergreen` lifecycle. A release of an app is a `phase` project under its App Product.

Use the ZeroBias MCP tools for every step: `zerobias_search`, `zerobias_describe` and `zerobias_execute`.

## Before you start

1. Make sure the ZeroBias MCP tools are available. If they are not, tell the user to follow `OPERATING.md` in the project's Documents root. Then stop.
2. Get the project id. `OPERATING.md` contains it. Otherwise call `platform.Project.list` and match the project name.
3. Read the project: `platform.Project.get` with `projectId`.
4. Find which template made the project. `OPERATING.md` names it. The boards also tell you: Preflight means Vendor Portfolio, Suite Roadmap means Product Suite, Stories and Build mean App Product.
5. Run `zerobias_describe` on an operation before its first use in a session. Parameter names change between versions.

## What each project contains

Read the live project. People change boards, notebooks and folders after the project is created.

### Vendor Portfolio

| Part | Template default | Use |
|---|---|---|
| Preflight board (default) | `task`, `vendorDev` | The steps that make the vendor ready to build apps, and vendor development tasks |
| Apps & Roadmap board | `pmObjective`, `pmSpec`, `task`, `designAsset` | Objectives, plans and design assets for the vendor's apps |
| Decisions & Questions board | `pmQuestion`, `pmDecision`, `pmResearch`, `task` | Open questions, decisions, research |
| Notes notebooks | Status updates, Meeting notes | Written updates and notes |
| Documents folders | Vendor, Training, Reviews, Archive, Skills, About this template | `Vendor/VENDOR.md` records the vendor and the repo forks |

The Preflight starter tasks run in this order:

1. Complete the app developer training
2. Start your app repo: fork zerobias-org/app
3. Create or claim your vendor
4. Wait for ZeroBias: your vendor is published
5. Wait for ZeroBias: vendor review

ZeroBias closes steps 4 and 5. Never close them for the user. When the user asks what to do next, name the first open step.

### Product Suite

| Part | Template default | Use |
|---|---|---|
| Suite Roadmap board (default) | `pmObjective`, `pmSpec`, `pmRelease`, `task`, `suiteDev` | The suite spec, objectives, releases, suite development tasks |
| Decisions & Questions board | `pmQuestion`, `pmDecision`, `pmResearch`, `pmFeedback`, `task` | Open questions, decisions, research, customer feedback |
| Risks & Dependencies board | `pmRisk`, `task` | Risks and dependencies |
| Notes notebooks | Status updates, Meeting notes | Written updates and notes |
| Documents folders | Specs, Research, Archive, Skills, About this template | `Specs/SUITE.md` is the suite spec |

### App Product

| Part | Template default | Use |
|---|---|---|
| Specs & Releases board (default) | `pmSpec`, `pmRelease`, `pmObjective`, `pmRequirement`, `task` | The app spec, feature specs, requirements, objectives, releases |
| Stories board | `pmStory` | User stories. Each one links to its spec with implements |
| Build board | `task`, `softwareDev` | Build work |
| Review & Publish board | `task`, `productDev`, `designQa` | Catalog links, product development, design QA, the review PRs, the wait for ZeroBias |
| Decisions & Questions board | `pmQuestion`, `pmDecision`, `pmResearch`, `pmFeedback`, `task`, `designResearch` | Open questions, decisions, research, UX research, customer feedback |
| Risks & Dependencies board | `pmRisk`, `task` | Risks and dependencies |
| Mockups board | `task`, `designMockup`, `designAsset`, `designCopy` | Mockups, design assets such as the app icons, UX copy |
| Notes notebooks | Status updates, Meeting notes, Items | Written updates and notes |
| Documents folders | Specs, Research, Mockups, App definition, Catalog, Reviews, Archive, Skills, About this template | `Specs/PRD.md` is the app spec. `App definition` holds the app files. `Catalog/CATALOG-LINKS.md` says how to make the catalog links |

ZeroBias closes the task "Wait for ZeroBias: QA green light and release". Never close it for the user.

The task "Make the black, gray, color and white icons" on Mockups is a `designAsset` task. The app navigation file must name all four icons, or the loader rejects the app. A variant that the vendor does not draw can use the path of one that it does.

A story is a top-level `pmStory` task on the Stories board. It is not a subtask of the spec. Link it to its spec with implements (see "Link a story to its spec" below).

The link to the catalog product is for when the vendor is ready to build. A new idea does not need it.

### In every project

- `CHARTER.md` in the Documents root is the one-page charter: problem, customer, value, in scope, out of scope, objectives, owner. The starter task "Write the charter" points to it.
- The starter task `Spec: <project name>` is the spec, in Product Suite and App Product. Put each feature spec under it as a subtask. In App Product, a story is not a subtask. It goes on the Stories board and links to its spec.
- The tasks hold the data, not the documents. Requirements, objectives, questions and decisions are tasks. Do not copy task text into a document.

## Development activities

The activities `vendorDev`, `suiteDev`, `productDev` and `softwareDev` are for work in a ZeroBias dev environment. A task with one of them carries the repo and the branch for that work.

- Use `vendorDev` for the vendor package, `suiteDev` for a suite package, `productDev` for a product package, and `softwareDev` for the app code.
- If the user works on their own computer, use `task`. Ask the user which one applies before you create the task.
- `vendorDev`, `suiteDev` and `productDev` open their PR into `main` of zerobias-org/vendor, zerobias-org/suite or zerobias-org/product.
- `softwareDev` opens its PR into `main` by default. zerobias-org/app takes app PRs into `dev`. For a `softwareDev` task on an app, set Merge Target to `dev`.

## Catalog links

A project can link to its catalog vendor, suite or product. The link is optional. The user can make it at any time. Some functions need it.

- Never write a catalog id or a catalog URL into a task description as the link. The link is a platform link.
- If the platform has no link type for the link that the user asks for, tell the user. Do not make a workaround.

## Boards and tasks

**List the boards:** `platform.Board.list` with `projectId`.

**List the tasks on a board:** `platform.Board.listTasks` with `boardId`. This call does not return subtasks. Use `platform.Task.listSubtasks` with the parent task `id` to get them.

**Find the activity id:** `platform.Board.listActivities` with `boardId`. A task needs the activity `id`, not the code. Use only an activity that the board allows.

**Create a task:** `platform.Task.create`.
- Set `boardId`, `activityId`, `name` and `description`.
- Set `approvers`, `notified` and `links`. They are required. Use `[]` when there are none.
- Set `priority`: 100 Low, 200 Normal, 500 High. If you omit it, the task gets Critical.
- For a subtask, set `parentId`. A subtask uses its parent's board. You cannot change the parent later.

**Change status:** status changes only through a transition.
1. Call `platform.Task.get` with the task `id`. Read `nextTransitions`.
2. Call `platform.Task.update` with `id` and `updateTask: { transitionId }`.

Some status changes need two transitions. If no transition goes to the status, tell the user. Do not guess.

**Add a comment:** `platform.Task.addComment`.

**Link a story to its spec (App Product):**
1. Find the link type: `hydra.Resource.linkTypeSearch` with `linkTypeSearchFilter: { name: "taskimplementedbytask" }`. Use its `id`. Its `fromLinkType` is `implemented_by` and its `toLinkType` is `implements`.
2. Call `hydra.Resource.linkResources` with `id` set to the spec task id, and `createResourceLink1: { linkType: <link type id>, toResource: <story task id> }`. The spec is then implemented by the story, and the story implements the spec.
3. Check the link: `hydra.Resource.listResourceLinks` with the story task `id`.

**Move a task to another board:** `platform.Task.moveToBoard`. The target board must allow the task's activity.

### What goes where

| The user says | Board | Activity |
|---|---|---|
| a preflight step | Preflight (Vendor Portfolio) | `task` |
| vendor package work in a ZeroBias dev environment | Preflight (Vendor Portfolio) | `vendorDev` |
| suite package work in a ZeroBias dev environment | Suite Roadmap (Product Suite) | `suiteDev` |
| an objective, a success measure | Apps & Roadmap, Suite Roadmap or Specs & Releases | `pmObjective` |
| a spec, a feature spec | Suite Roadmap or Specs & Releases | `pmSpec` |
| a requirement | Specs & Releases (App Product) | `pmRequirement` |
| a user story | Stories (App Product). Link it to its spec with implements | `pmStory` |
| a release | Suite Roadmap or Specs & Releases | `pmRelease` |
| build work | Build (App Product) | `task`, or `softwareDev` in a ZeroBias dev environment |
| review or publish work | Review & Publish (App Product) | `task` |
| product package work in a ZeroBias dev environment | Review & Publish (App Product) | `productDev` |
| a check of a built screen against its mock, the design system or WCAG | Review & Publish (App Product) | `designQa` |
| an open question | Decisions & Questions | `pmQuestion` |
| a decision | Decisions & Questions | `pmDecision` |
| research | Decisions & Questions | `pmResearch` |
| a usability test, an interview or another study of users | Decisions & Questions (App Product) | `designResearch` |
| customer feedback | Decisions & Questions (Product Suite, App Product) | `pmFeedback` |
| a risk | Risks & Dependencies | `pmRisk` |
| a dependency | Risks & Dependencies | `task` |
| a mockup | Mockups (App Product) | `designMockup` |
| an icon, a logo, an image or another visual file that ships | Mockups (App Product), Apps & Roadmap (Vendor Portfolio) | `designAsset` |
| the words in the app: labels, messages, errors, help text | Mockups (App Product) | `designCopy` |

When a question gets an answer, record the decision as a `pmDecision` task. Comment on the question with a link to the decision. Then close the question.

## Notes and Documents

Each project has one root folder named `Project-<projectId>` in the ZeroBias file service. It has two folders:

- `NOTES`: each notebook is a folder in `NOTES`. Each note is a Markdown (`.md`) file in a notebook.
- `DOCUMENTS`: the Documents folders. `OPERATING.md` and `CHARTER.md` are in the `DOCUMENTS` root.

**Find the root folder:** `hydra.Resource.resourceSearch`. Search for type `folder` with the condition `remoteTarget` equal to the project id. Pick the result named `Project-<projectId>`.

**List a folder:** `fileservice.Folder.listChildren` with the folder `id`.

**Read a file:** `fileservice.File.download` with the file `id`.

**Write a note or a document:**
1. Call `fileservice.File.create` with `name` and `folderId`.
2. Call `fileservice.File.upload` with the new file `id` and the content. Use the content type `text/markdown` for a note.

To change a file, upload new content to the same file `id`. The file service keeps the old version.

**Make a folder:** `fileservice.Folder.create` with `name` and `folderId` (the parent).

### Meeting notes

1. Make a note in the `Meeting notes` notebook. Name it `YYYY-MM-DD <meeting name>.md`.
2. Write attendees, decisions, questions and actions.
3. Create a `pmDecision` task for each decision and a `pmQuestion` task for each open question.
4. Create a task for each action on the right board.
5. Put the task codes in the note.

### Status updates

1. Read the open tasks on each board.
2. Make a note in the `Status updates` notebook. Name it `YYYY-MM-DD status.md`.
3. Write what moved, what is blocked, the open questions and the risks. Give task codes.

## Rules

- Read before you write. Make sure the board, notebook or folder exists before you add to it.
- Ask the user before you delete anything, close a task, or change many tasks.
- Never close a task whose name starts with "Wait for ZeroBias".
- Never assign a person, or add an approver or a notified party, unless the user names that person.
- Use task codes and names when you report to the user.
- Never put an API key or a secret in a task, note or document.
