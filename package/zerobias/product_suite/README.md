# Product Suite

A project template for one suite of apps that a vendor builds on ZeroBias. It sits under a Vendor Portfolio, and
App Product projects sit under it.

A project made from it is a `product_management` project with an `evergreen` lifecycle: it keeps running. It can
link to its catalog suite. The link is optional and can be made at any time.

## What the project starts with

| Part | What you get |
|---|---|
| Boards | **Suite Roadmap** (the default board): objectives, specs, releases, suite development tasks and tasks. **Decisions & Questions**: open questions, decisions, research, customer feedback and tasks. **Risks & Dependencies**: risks and tasks |
| Notes | The notebooks Status updates, Meeting notes |
| Documents | The folders Specs, Research, Archive, Skills, About this template |
| Starter files | `OPERATING.md` and `CHARTER.md` in the Documents root. In Specs: `SUITE.md`. The `vendor-app-project` skill as `Skills/vendor-app-project-SKILL.md`. In About this template: `README.md` (for people: what the template made and where to start) and `tutorial.json` (the tutorial the project page shows) |
| Starter tasks | On Suite Roadmap: Write the charter, `Spec: <project name>` (the suite spec, written in `Specs/SUITE.md`), Link to its catalog suite (optional), Add the first App Product |

You can change the boards, notebooks and folders after the project exists. The project type and lifecycle never
change.

## The vendor app templates

Three templates make the projects of a vendor that builds apps on ZeroBias:

| Template | Package | Sits under |
|---|---|---|
| Vendor Portfolio | `zerobias/vendor_portfolio` | nothing, or another Product Management project |
| Product Suite | `zerobias/product_suite` | a Vendor Portfolio |
| App Product | `zerobias/app_product` | a Vendor Portfolio or a Product Suite |

## Working with an AI agent

`OPERATING.md` tells your AI agent which template made the project and how to reach it through the ZeroBias MCP
server. The `vendor-app-project` skill operates all three templates. To use it, copy
`Documents/Skills/vendor-app-project-SKILL.md` to `.claude/skills/vendor-app-project/SKILL.md` in your working folder.

## Requirements

The boards use the activities `task`, `suiteDev`, `pmObjective`, `pmSpec`, `pmRelease`, `pmQuestion`, `pmDecision`, `pmResearch`, `pmFeedback` and `pmRisk`. The platform's workflow content provides them on every environment.
