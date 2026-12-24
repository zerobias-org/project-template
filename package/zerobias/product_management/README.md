# Product Management project

A project template for running a product: specs and stories, decisions and open questions, mockups,
and risks and dependencies, each on its own board, with notebooks for status updates and meeting notes.

A project made from it is a `product_management` project with an `evergreen` lifecycle: it keeps running. Other products can sit
under it, and a release can be a `phase` project under it.

## What the project starts with

| Part | What you get |
|---|---|
| Boards | **Specs & Stories** (the default board): specs, stories, releases, objectives, requirements and tasks. **Decisions & Questions**: open questions, decisions, research, UX research, customer feedback and tasks. **Mockups**: mockups, design assets, UX copy and tasks. **Risks & Dependencies**: risks and tasks |
| Notes | The notebooks Status updates, Meeting notes and Items |
| Documents | The folders Specs, Research, Mockups, Reviews, Diagrams, Meetings, Archive, Skills and About this template |
| Starter files | `OPERATING.md` in the Documents root. In Specs: `PRD.md` (the product requirements), `VISION.md` and `PERSONAS.md`. In Research: `COMPETITIVE.md`. The `product-management-project` skill as `Skills/product-management-project-SKILL.md`. In About this template: `README.md` (for people: what the template made and where to start) and `tutorial.json` (the tutorial the project page shows) |
| Starter task | `Spec: <project name>` on Specs & Stories: the product spec, written in `Specs/PRD.md`. Feature specs are its subtasks |

You can change the boards, notebooks and folders after the project exists. The project type and lifecycle never
change.

## Working with an AI agent

`OPERATING.md` tells your AI agent which template made the project and how to reach it through the ZeroBias MCP
server. The `product-management-project` skill lets the agent operate the project: read and add work on the boards, move tasks
through their statuses, write meeting notes and status updates, and file documents. To use it, copy
`Documents/Skills/product-management-project-SKILL.md` to `.claude/skills/product-management-project/SKILL.md` in your working folder.

## Requirements

The boards use the Product Management activities (`pmSpec`, `pmStory`, `pmRelease`, `pmObjective`, `pmRequirement`,
`pmQuestion`, `pmDecision`, `pmResearch`, `pmFeedback`, `pmRisk`), the design activities (`designMockup`, `designAsset`,
`designCopy`, `designResearch`) and `task`, which the platform's workflow content provides on every environment.
