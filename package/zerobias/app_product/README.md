# App Product

A project template for one app that a vendor builds on ZeroBias. The app is the catalog product. It sits under a
Vendor Portfolio or a Product Suite, and each release is a `phase` project under it.

A project made from it is a `product_management` project with an `evergreen` lifecycle: it keeps running. It can
link to its catalog product. The link is optional and can be made at any time.

## What the project starts with

| Part | What you get |
|---|---|
| Boards | **Specs & Releases** (the default board): specs, requirements, objectives and releases. **Stories**: user stories, each linked to its spec with implements. **Build**: build work and software development tasks. **Review & Publish**: catalog links, product development, design QA, the review PRs and the wait for ZeroBias. **Decisions & Questions**: open questions, decisions, research, UX research and customer feedback. **Risks & Dependencies**: risks. **Mockups**: mockups, design assets such as the app icons, and UX copy |
| Notes | The notebooks Status updates, Meeting notes, Items |
| Documents | The folders Specs, Research, Mockups, App definition, Catalog, Reviews, Archive, Skills, About this template |
| Starter files | `OPERATING.md` and `CHARTER.md` in the Documents root. In Specs: `PRD.md`, `VISION.md` and `PERSONAS.md`. In Research: `COMPETITIVE.md`. In App definition: `README.md`. In Catalog: `CATALOG-LINKS.md`. The `vendor-app-project` skill as `Skills/vendor-app-project-SKILL.md`. In About this template: `README.md` (for people: what the template made and where to start) and `tutorial.json` (the tutorial the project page shows) |
| Starter tasks | On Specs & Releases: Write the charter, `Spec: <project name>` (written in `Specs/PRD.md`), and the link to the catalog product for when you are ready to build. On Build: Create the app in your fork of zerobias-org/app, Build the app and make its navigation. On Mockups: Make the black, gray, color and white icons. On Review & Publish: Link the app to its frameworks, segments and standards, Publish for review, Wait for ZeroBias: QA green light and release. ZeroBias closes the "Wait for ZeroBias" step |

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

The boards use the activities `task`, `pmSpec`, `pmStory`, `pmRequirement`, `pmObjective`, `pmRelease`, `pmQuestion`, `pmDecision`, `pmResearch`, `pmFeedback`, `pmRisk`, `softwareDev`, `productDev`, `designMockup`, `designAsset`, `designCopy`, `designQa` and `designResearch`. The platform's workflow content provides them on every environment.
