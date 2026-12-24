# Vendor Portfolio

A project template for the root project of one vendor that builds apps on ZeroBias. A Preflight board takes the vendor
from the developer training to a published, reviewed vendor. Product Suite and App Product projects sit under it.

A project made from it is a `product_management` project with an `evergreen` lifecycle: it keeps running. It can
link to its catalog vendor. The link is optional and can be made at any time.

## What the project starts with

| Part | What you get |
|---|---|
| Boards | **Preflight** (the default board): the steps that make the vendor ready to build apps, and vendor development tasks. **Apps & Roadmap**: objectives, specs, design assets and tasks for the apps. **Decisions & Questions**: open questions, decisions, research and tasks |
| Notes | The notebooks Status updates, Meeting notes |
| Documents | The folders Vendor, Training, Reviews, Archive, Skills, About this template |
| Starter files | `OPERATING.md` and `CHARTER.md` in the Documents root. In Vendor: `VENDOR.md`. The `vendor-app-project` skill as `Skills/vendor-app-project-SKILL.md`. In About this template: `README.md` (for people: what the template made and where to start) and `tutorial.json` (the tutorial the project page shows) |
| Starter tasks | On Preflight, in order: Complete the app developer training, Start your app repo: fork zerobias-org/app, Create or claim your vendor, Wait for ZeroBias: your vendor is published, Wait for ZeroBias: vendor review, Write the charter. On Apps & Roadmap: Plan the first app. ZeroBias closes the two "Wait for ZeroBias" steps |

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

The boards use the activities `task`, `vendorDev`, `pmObjective`, `pmSpec`, `designAsset`, `pmQuestion`, `pmDecision` and `pmResearch`. The platform's workflow content provides them on every environment.
