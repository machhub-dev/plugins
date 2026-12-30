---
name: machhub-ssr-app
description: Build and deploy a MACHHUB app that runs its own Node server (type "ssr"), such as a SvelteKit adapter-node, Next.js standalone or Express app. Use when an app needs server-side code, secrets or its own API on MACHHUB, when deploying one through the machhub.applications MCP verbs, or when an ssr app will not start or is served as static files.
license: MPL-2.0
metadata:
  related_skills: "machhub-sdk-initialization, machhub-sveltekit-svelte, machhub-nextjs-react, machhub-sdk-authentication, machhub-app-mcp"
---

# MACHHUB ssr apps

An app's **type** decides how MACHHUB runs its build:

- `spa`, `static` or no type: MACHHUB serves the files with a `server.js` it generates, written over any `server.js` in the build. The browser talks to MACHHUB through the SDK (`machhub-sdk-initialization`).
- `ssr`: MACHHUB starts the app's own Node server, behind a proxy it runs on the app's configured port.

## How MACHHUB starts an ssr app

- **Entry file.** It starts the first of `server.js`, `index.js`, `build/index.js`, `app.js`, `main.js` found at the top level of the build. With none of them it quietly serves the files as a static site instead, so the app "starts" and shows a directory or a 404. An upload with no entry for an ssr app is warned about in the upload's answer.
- **Port.** `PORT` (and `MACHHUB_PORT`) is an internal port, picked from the app's port + 1 upwards, and `HOST` is `127.0.0.1`. Listen on exactly those. The proxy on the app's configured port forwards to it; adapter-node reads `HOST`/`PORT`, Next.js reads `HOSTNAME`/`PORT`.
- **Reserved paths.** The proxy answers `/machhub*`, `/_cfg`, `/_health`, `/mqtt` and `/nats` itself, so the app's routes never see them. `/_machhub` is answered with 404 from outside: MACHHUB calls the app's tools there (`machhub-app-mcp`). Pick other paths for the app's own API.
- **Node only.** MACHHUB does not run a Python server (FastAPI, Flask) as an app yet. Run it elsewhere with `machhub-sdk-python`, or use a Python Process.
- **Dependencies.** MACHHUB merges the build's `package.json` with what the proxy needs (`express`, `ws`, `http-proxy-middleware`) and runs `npm install` on start. Ship `package.json` (and the lockfile); a bundled build such as adapter-node's `build/` still needs its runtime dependencies listed.
- **Environment.** The server gets these, and no custom variables (there is no setting for them):

  | Variable | What it is |
  |---|---|
  | `MACHHUB_HTTP_URL` | The MACHHUB API, from inside the box. Read it; never hardcode `127.0.0.1:<port>` or the scheme, which change with the API's own config (for example when HTTPS is turned on) |
  | `MACHHUB_MQTT_URL`, `MACHHUB_NATS_URL` | The broker URLs, from inside the box |
  | `MACHHUB_RUNTIME_ID`, `MACHHUB_CLIENT_SECRET` | The app's credentials for MACHHUB. Keep the secret on the server |
  | `MACHHUB_DOMAIN` | The domain the app runs in, `domains:<id>` |

  Anything else the app needs (an API key, a setting) goes in a MACHHUB collection the app reads, or a file the app writes on first start (next point). A plain setting that differs per workspace, and that anyone may read, can come from `workspace.settings` (`machhub-workspace-settings`).
- **Files.** Every deploy deletes the app's folder and unpacks the new build. Keep state the app writes (a SQLite file, generated keys, uploads) outside it, for example under `$HOME/.local/share/<app>`, and create that folder on start.
- **Process.** The server runs as the MACHHUB service's user (root on a Linux box). Its stdout and stderr go to the app's log.

## Calling MACHHUB from the server

`@machhub-dev/sdk-ts` is a browser SDK: it finds its config from `window.location` and `/_cfg` and cannot send the client secret, so it does not work in the app's Node server. Call the API over HTTP instead, with the runtime headers on every request (the one exception is a tool MACHHUB calls, where `defineTool` hands you an `sdk`: `machhub-app-mcp`):

```js
const base = process.env.MACHHUB_HTTP_URL;
const headers = {
  'X-Machhub-Runtime-Id': process.env.MACHHUB_RUNTIME_ID,
  'X-Machhub-Client-Secret': process.env.MACHHUB_CLIENT_SECRET,
  Domain: process.env.MACHHUB_DOMAIN,
  'Content-Type': 'application/json',
};

// Sign a user in; send the token as Authorization: Bearer <token> afterwards.
const res = await fetch(`${base}/machhub/auth/login`, {
  method: 'POST', headers, body: JSON.stringify({ username, password }),
});
```

The browser half of the app can still use the SDK as a spa does: the proxy serves `/_cfg` and `/machhub` on the app's origin.

## Deploying through the MCP

1. `machhub.applications.get_settings`: check `type`, hosting mode and port. If `type` is not `ssr`, `machhub.applications.update_settings` with `type: "ssr"` **before** deploying; `machhub.applications.check_port` finds a free port.
2. Build, then zip the build's **contents** (the entry file at the top of the zip, not inside a folder), with `package.json`.
3. `machhub.applications.create_upload`, send the zip with the curl command it returns, and read the answer: `ssr_entry` names the file MACHHUB will start, and `next_step` warns when the build does not fit the app's type.
4. `machhub.applications.deploy_upload`, then `machhub.applications.start` if the app was stopped.
5. `machhub.applications.logs`: confirm the server came up (npm install output, then the server's own lines). A crash, a missing module or a wrong port shows here. `machhub.applications.status` says only whether the process runs.

## When it does not work

| Symptom | Cause |
|---|---|
| A directory listing or 404 where the app should be | No entry file at the top level, or `type` is not `ssr` |
| `EADDRINUSE`, or the proxy answers 502 | The server listens on a fixed port instead of `PORT` |
| `Cannot find module` in the log | A runtime dependency missing from `package.json` |
| Data the app wrote is gone after a deploy | It was written inside the app's folder |
| 401 from `/machhub/...` calls made by the server | The runtime headers are missing, or the SDK was used in Node |
