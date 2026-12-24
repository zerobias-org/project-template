# App definition: ${projectName}

Keep the files that define the app in this folder.

| File | What it holds |
|---|---|
| `index.yml` | The app in the catalog: its id, name and description |
| `nav/app/<app>.yml` | The app navigation tile, with the paths of its four icons. Exactly one file |
| `nav/page/**/*.yml` | The app pages. Optional |
| `nav/label/**/*.yml` | The labels of the app and its pages |
| Icons | The black, gray, color and white icons. The navigation file must name all four, or the loader rejects the app. A variant that you do not draw can use the path of one that you do |
| `README.md` | This file |

The app code is in your fork of zerobias-org/app, in the folder package/<org-slug>/<app-name>. The org slug is the folder of your vendor. `AGENTS.md` in that repo says how to make an app.

The app code is `<org-slug>.<app-name>.app`. Two vendors can use the same app name.
