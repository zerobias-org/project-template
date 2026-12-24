# Product release

Ship one release of a product: freeze the scope, build and test, write the release notes, and launch.

A project made from it is a `phase` with a `fixed-term` lifecycle. Create it under the product's project (`parentId`), so the release sits in the product's tree. It ends when the release ships.

## What the project starts with

| Part | What you get |
|---|---|
| Boards | **Release** (the default board): `pmRelease`, `task`. **Launch**: `task`. **Decisions & Questions**: `pmQuestion`, `pmDecision`, `task`. |
| Notes | The notebooks Release meetings and Status updates |
| Documents | The folders Test Results, Launch, Archive, Skills and About this template |
| Starter files | `OPERATING.md` in the Documents root; `Skills/product-release-SKILL.md` (the `product-release` skill); in About this template: `README.md` (for people: what the template made and where to start) and `tutorial.json` (the tutorial the project page shows) |
| Starter tasks | `Release: <project name>`; `Freeze the release scope`; `Write the release notes`; `Launch review` |

The product's specs, backlog and stories stay in the product's project. A story in the release links to the release task with `contributes_to`. The release project holds only the work of this release. The release notes are in the `Release: <project name>` task, the one source for them. They follow the [Keep a Changelog](https://keepachangelog.com/) headings.

You can change the boards, notebooks and folders after the project exists. The project type and lifecycle never
change.

## Working with an AI agent

`OPERATING.md` tells your AI agent which template made the project, how the project is organized, and how to reach it
through the ZeroBias MCP server. The `product-release` skill lets the agent do the work through the ZeroBias API. To use it,
copy `Documents/Skills/product-release-SKILL.md` to `.claude/skills/product-release/SKILL.md` in your working folder.

## Requirements

The boards use the activities `pmDecision`, `pmQuestion`, `pmRelease`, `task`. The Product Management activities and `task`
are on every environment.

A `phase` project needs a parent: create it under a `product_management` or a `coordination_program` project.
