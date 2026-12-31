---
name: machhub-workbench
description: What MACHHUB Workbench is and how to work in a project that is managed with it. Workbench is MACHHUB's desktop app for Windows, macOS and Linux that connects a developer's computer to a workspace on localhost:61888, builds and deploys applications, compares them, and monitors a workspace, without VS Code. Use when the user mentions Workbench, when a MACHHUB project has a `workspace.js` or an AGENTS.md that names Workbench, when VS Code or the Designer extension is not used, when nothing answers on localhost:61888, or when deciding how to connect, deploy or roll back.
license: MPL-2.0
metadata:
  related_skills: "machhub-workspace-settings, machhub-sdk-initialization, machhub-ssr-app, machhub-collection-json, machhub-runtime-query"
---

# MACHHUB Workbench

A desktop app for people who build MACHHUB applications with an AI tool. It stands beside the MACHHUB UI and does not replace it. It works with MACHHUB v1 and MACHHUB 2.

**You write the code. The person connects and deploys in Workbench.** Workbench has no command line and no API, so you cannot drive it: say what to press.

## Workbench or the Designer extension

Both do the same job for your code: they answer on `localhost:61888` and add the credentials, so `Initialize()` without arguments works with either. Nothing in the code changes.

| | MACHHUB Workbench | Designer extension |
|---|---|---|
| Runs in | Its own window, and the tray | VS Code |
| Connects | One workspace at a time, for everything on this computer | One runtime profile |
| Deploys to | One or several workspaces, with a check before LIVE | The connected runtime |
| Before deploying | Builds by itself when there is no build yet | Upload the build folder |

- **Only one can use the port.** When Workbench says that another program uses 61888, it is usually the extension: close VS Code or switch the extension off, then press Connect again.
- **Which one is it?** An `AGENTS.md` that names Workbench, or a `workspace.js`, means Workbench. Otherwise ask. Do not tell someone to install VS Code if they have Workbench.
- Not sure that they have it? Ask. Do not make up a download address.

## What it does

| The person wants to | In Workbench |
|---|---|
| Run the app locally against MACHHUB | **Connect** on the workspace, then `npm run dev` |
| Put a version on MACHHUB | **Deploy** on the project page. They choose the application, and which definitions go along |
| Undo a deployment | **Go back**, to one of the last 10 deployments of that application |
| Save, send or get versions, change branch | The project page. A version is a Git commit |
| Give each workspace its own values | *Settings per workspace* on the project page: see `machhub-workspace-settings` |
| See what differs between a computer, a branch and a workspace | **Compare** |
| Look up records, tags, runs and logs, start or stop an application | **Monitor** mode |

Permissions, dashboards and most other features are still made in the MACHHUB UI.

## Rules for you

- **The connected workspace may be LIVE.** It is marked DEVELOPMENT, STAGING or LIVE in Workbench, but your code and scripts cannot tell. Reading is fine. Before you write or delete data through `localhost:61888`, ask which workspace is connected.
- **Do not deploy in another way** (MCP, the MACHHUB UI, a script) in a Workbench project unless the person asks for it. That skips the check before LIVE, and Workbench then shows an older version than what runs.
- **Keep a `build` script** in `package.json`. Workbench runs it with the project's own package manager and looks for the result in `build`, `dist`, `out` or `.output`. Prefer `build`.
- **Do not edit `workspace.js` or `workspace.d.ts`**: Workbench writes them.
- **Never put an address, key or password in the project.** Workbench keeps keys in the computer's keychain.
- **Works locally, refused after deployment?** On MACHHUB 2, feature rights come locally from the maker of the developer key. After deployment they come from the signed-in user or from what the application was granted. Check the permissions in MACHHUB (`machhub-sdk-authorization`).

## Definitions in the project

Workbench uses the same files as the Designer extension, so the JSON skills apply as they are: `_collections/`, `_processes/`, `_namespaces/`, `_permissions/permissions.json` and `_permissions/groups.json`.

- Edit the file, then tell the person to press **Deploy** and choose it. There is no Upload per file.
- **A field you leave out of a Collection is erased from every record.** Workbench warns about it, but do not rely on that: say it yourself.
- Deleting a file deletes nothing on MACHHUB.
- Relations are matched by the name of the Collection in the target workspace.
- **Explorer (MACHHUB 2):** use the file the project already has. Early versions of Workbench keep it in `_explorer/explorer.json`, not in `_explorer.json`.
- **`machhub.app.json`** (`machhub-app-mcp`) must be inside the build. Keep it in `public/`, or `static/` in SvelteKit, so that the build copies it.
- Node-RED flows (`_nodered/`) are not deployed by Workbench.

## When it does not work

| Symptom | What to do |
|---|---|
| `Initialize()` returns `false`, or nothing answers on `localhost:61888` | Workbench is closed, or not connected. Open it and press **Connect** |
| Port 61888 is in use | Close VS Code or switch off the Designer extension, then **Connect** again |
| Data of the wrong site | Another workspace is connected. The bar at the top of Workbench names it |
| A deploy to LIVE is refused | The project's rule asks for a saved version, a branch, or another stage first. Workbench says which |
| The build fails in Workbench | Ask for the last lines, which it can copy for you, and run the same `build` script |
