# Operating ${projectName}

This file is for the AI agent that helps you run this project. Give it this file, or tell your agent to download and read it.

| | |
|---|---|
| Project | ${projectName} |
| Project id | `${projectId}` |
| Made from template | Vendor Portfolio (`@zerobias-org/project-template-zerobias-vendor_portfolio`) |
| Skill that operates it | `vendor-app-project`, in the Documents folder `Skills` as `vendor-app-project-SKILL.md` |

## What the project has

- **Boards:** Preflight (the default board), Apps & Roadmap, Decisions & Questions.
- **Activities:** Preflight allows `task` and `vendorDev`. Apps & Roadmap allows `pmObjective`, `pmSpec`, `task` and `designAsset`. Decisions & Questions allows `pmQuestion`, `pmDecision`, `pmResearch` and `task`.
- **Notes notebooks:** Status updates, Meeting notes.
- **Documents folders:** Vendor, Training, Reviews, Archive, Skills, About this template. This file is in the Documents root.
- **About this template:** `README.md` tells people what the template made and where to start. `tutorial.json` is the tutorial that the project page shows. Do not edit or delete them unless the user asks.
- **Starter documents:** `CHARTER.md` in the Documents root (the one-page charter) and `Vendor/VENDOR.md` (the vendor and your repo forks).
- **Starter tasks:** On Preflight, in order: Complete the app developer training; Start your app repo: fork zerobias-org/app; Create or claim your vendor; Wait for ZeroBias: your vendor is published; Wait for ZeroBias: vendor review; Write the charter. On Apps & Roadmap: Plan the first app for ${projectName}. ZeroBias closes the two "Wait for ZeroBias" steps.
- **Catalog link:** this project can link to its catalog vendor. The link is optional and can be made at any time. Some functions need it.
- **Sub-projects:** Product Suite and App Product projects sit under this project.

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
https://github.com/zerobias-org/project-template/blob/main/package/zerobias/vendor_portfolio/files/skills/vendor-app-project/SKILL.md

## 3. Start

Ask your agent, for example:

- "What is the next Preflight step in ${projectName}?"
- "Record in Vendor/VENDOR.md that we forked zerobias-org/app."
- "Write the charter for ${projectName}."
- "Post a status update for this week."

The agent uses the project id above. It acts with your API key, so it can do only what your ZeroBias role allows.
