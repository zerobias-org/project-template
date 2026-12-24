# Operating ${projectName}

This file is for the AI agent that helps you run this project. Give it this file, or tell your agent to download and read it.

| | |
|---|---|
| Project | ${projectName} |
| Project id | `${projectId}` |
| Made from template | App Product (`@zerobias-org/project-template-zerobias-app_product`) |
| Skill that operates it | `vendor-app-project`, in the Documents folder `Skills` as `vendor-app-project-SKILL.md` |

## What the project has

- **Boards:** Specs & Releases (the default board), Stories, Build, Review & Publish, Decisions & Questions, Risks & Dependencies, Mockups.
- **Activities:** Specs & Releases allows `pmSpec`, `pmRelease`, `pmObjective`, `pmRequirement` and `task`. Stories allows `pmStory` only. Build allows `task` and `softwareDev`. Review & Publish allows `task`, `productDev` and `designQa`. Decisions & Questions allows `pmQuestion`, `pmDecision`, `pmResearch`, `pmFeedback`, `task` and `designResearch`. Risks & Dependencies allows `pmRisk` and `task`. Mockups allows `task`, `designMockup`, `designAsset` and `designCopy`.
- **Notes notebooks:** Status updates, Meeting notes, Items.
- **Documents folders:** Specs, Research, Mockups, App definition, Catalog, Reviews, Archive, Skills, About this template. This file is in the Documents root.
- **About this template:** `README.md` tells people what the template made and where to start. `tutorial.json` is the tutorial that the project page shows. Do not edit or delete them unless the user asks.
- **Starter documents:** `CHARTER.md` in the Documents root (the one-page charter). In Specs: `PRD.md` (the app requirements), `VISION.md` and `PERSONAS.md`. In Research: `COMPETITIVE.md`. In App definition: `README.md` (the app files). In Catalog: `CATALOG-LINKS.md` (how to make the catalog links).
- **Starter tasks:** On Specs & Releases: Write the charter; `Spec: ${projectName}`; When you are ready to build: link ${projectName} to its catalog product. On Build: Create the app in your fork of zerobias-org/app; Build the app and make its navigation. On Mockups: Make the black, gray, color and white icons. On Review & Publish: Link the app to its frameworks, segments and standards; Publish for review; Wait for ZeroBias: QA green light and release. ZeroBias closes the "Wait for ZeroBias" step.
- **Catalog link:** this project can link to its catalog product. The link is optional and can be made at any time. Some functions need it.
- **Sub-projects:** A story is a top-level `pmStory` task on the Stories board. It links to its spec with the link type implements. It is not a subtask of the spec. This project sits under a Vendor Portfolio or a Product Suite. Each release is a `phase` project under it, made from the Product release template.

People can change the boards, notebooks and folders after the project exists. Read the live project before you act. Do not trust this list.

## 1. Give your agent ZeroBias access

The skill uses the ZeroBias API through the ZeroBias MCP server.

1. Get an API key in ZeroBias: open your user menu and select **Manage My API Keys**.
2. Put the key in your shell profile, for example `~/.zshrc`:

   ```bash
   export ZB_TOKEN="<your API key>"
   ```

3. Add the ZeroBias package registry to `~/.npmrc`:

   ```ini
   @zerobias-com:registry=https://pkg.zerobias.org
   @zerobias-org:registry=https://pkg.zerobias.org
   //pkg.zerobias.org/:_authToken=${ZB_TOKEN}
   ```

4. Install the server and set it up:

   ```bash
   npm install -g @zerobias-com/zerobias-mcp
   zb setup        # URL, API key, org, profile name
   zb status       # check the connection
   ```

5. Register the server with Claude Code:

   ```bash
   claude mcp add -s user zerobias zb
   ```

The server runs on Linux, macOS, and Windows through WSL.

## 2. Install the skill

1. In this project's Documents, open the folder `Skills`.
2. Download `vendor-app-project-SKILL.md`.
3. Save it as `.claude/skills/vendor-app-project/SKILL.md` in your working folder.

The skill is a copy made when the project was created. The same skill operates Vendor Portfolio, Product Suite and App Product projects. A newer copy is at
https://github.com/zerobias-org/project-template/blob/main/package/zerobias/app_product/files/skills/vendor-app-project/SKILL.md

## 3. Start

Ask your agent, for example:

- "Show me the open requirements and stories in ${projectName}."
- "What is left on the Build board?"
- "Record the decision we made today on the Decisions & Questions board."
- "Post a status update for this week."

The agent uses the project id above. It acts with your API key, so it can do only what your ZeroBias role allows.
