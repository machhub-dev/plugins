---
name: machhub-workspace-settings
description: Read what is different per workspace in a MACHHUB app (a line name, a shift start, a default area) from `workspace.settings`, instead of building it into the code. Use when an app needs a value that differs between sites or stages, when it must know which workspace or stage it runs in, when the project has a `workspace.js`, or when `workspace is not defined` appears. For apps deployed with MACHHUB Workbench, in any Vite framework, spa or ssr.
license: MPL-2.0
metadata:
  related_skills: "machhub-workbench, machhub-sdk-initialization, machhub-ssr-app, machhub-sveltekit-svelte, machhub-nextjs-react, machhub-nuxt-vue"
---

# Settings per workspace

One build goes to every workspace. What is not the same everywhere comes from a global object that is there before the app starts:

```ts
workspace.settings.line_name // "Line 3", always text
workspace.name               // the Workspace (v1: Domain) in MACHHUB
workspace.id                 // "domains:..."
workspace.stage              // "development" | "staging" | "live", or "preview" on a developer's computer
workspace.version            // the deployed version of the app, "" when it has none
```

**MACHHUB Workbench** (`machhub-workbench`) writes `workspace.js` in the project and fills in the values of each workspace when it deploys. A build that is deployed in another way (the Designer extension, the MACHHUB UI, MCP) keeps the usual values and `stage: "preview"`. MACHHUB itself has no such setting.

## Rules

- Use `workspace.settings.<name>` for anything that differs per workspace. Never write such a value into the code, a `.env` file or a `define`.
- **Need a new setting?** Ask the person to add it in MACHHUB Workbench, on the project page under *Settings per workspace*. Do not edit `workspace.js` or `workspace.d.ts`: Workbench writes them again.
- **Never a password, token or key.** Everyone who can open the app can read every value.
- **Never use it to decide what somebody may do.** Anyone can change it in their own browser. Rights come from MACHHUB (`machhub-sdk-authorization`).
- Never pass `workspace.id` to `Initialize()` or put it in front of a collection name. The SDK finds the workspace itself (`machhub-sdk-initialization`).
- Values are text: `Number(workspace.settings.target)`, `workspace.settings.show_oee === "yes"`. An empty value is `""`.
- A change reaches the app with the next deploy. A value that people change while the app runs belongs in a collection.

## Where it is loaded

Workbench offers to add these lines. Add one only if it is missing. It must come **before** the app's own script.

| Project | File | Line |
|---|---|---|
| Vite: React, Vue, Svelte, Solid, Lit, Preact | `index.html`, in `<head>` | `<script src="/workspace.js"></script>` |
| SvelteKit | `src/app.html`, before `%sveltekit.head%` | `<script src="%sveltekit.assets%/workspace.js"></script>` |
| Nuxt | `nuxt.config.ts` | `app: { head: { script: [{ src: '/workspace.js' }] } }` |
| Astro | the layout, in `<head>` | `<script is:inline src="/workspace.js"></script>` |
| React Router, TanStack Start | the root route, in `<head>` | `<script src="/workspace.js" />` |

The file is `public/workspace.js`, or `static/workspace.js` in SvelteKit. Vite changes the address to fit `base`, so path hosting works.

## Apps with a server

An ssr app reads the same `workspace` on the server once it is deployed: Workbench sets it before the server starts. While developing and building, Node needs it too, so import the file in the config:

- SvelteKit 2: `import "./static/workspace.js";` as the first line of `svelte.config.js`. Not in `vite.config`: SvelteKit looks through the finished build in another process, which reads only `svelte.config.js`.
- SvelteKit 3 and others: `import "./public/workspace.js";` as the first line of `vite.config`, `nuxt.config` or `astro.config`.

Prerendered pages are made during the build, so they hold the usual values. Read `workspace` in the browser there, or do not prerender the page.

## When it does not work

| Symptom | Cause |
|---|---|
| `workspace is not defined` in the browser | The line is missing, or comes after the app's script |
| `workspace is not defined` while building | A server build without the import in the config |
| `stage` is `preview` on a real site | It was not deployed with MACHHUB Workbench |
| A setting is `undefined` | It was added after the last deploy, or the name is spelled differently |
