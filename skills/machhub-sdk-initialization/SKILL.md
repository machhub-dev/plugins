---
name: machhub-sdk-initialization
description: Initialize the MACHHUB TypeScript SDK (`@machhub-dev/sdk-ts`). Browser apps hosted on MACHHUB call `Initialize()` with no arguments, and it works in local dev (through MACHHUB Workbench or the Designer extension) and once deployed. Covers how that discovery works, the one-SDK-per-app rule, and the narrow case for explicit config with an API key (Node scripts and external services).
license: MPL-2.0
metadata:
  related_skills: "machhub-sdk-architecture, machhub-sdk-collections, machhub-sdk-authentication, machhub-sdk-realtime, machhub-headless-sdk, machhub-workbench"
---

## The rule

**A browser app hosted on MACHHUB calls `sdk.Initialize()` with no arguments.** That is the whole setup, in development and once deployed. There are no environment variables, app IDs, or URLs.

```ts
import { SDK } from '@machhub-dev/sdk-ts';

const sdk = new SDK();
const ok = await sdk.Initialize(); // true when connected
```

Don't give a browser app `application_id`, `httpUrl`, `mqttUrl`, or `developer_key`, whether from `.env`, `VITE_*`, `NEXT_PUBLIC_*`, `PUBLIC_*`, `NUXT_PUBLIC_*`, or Angular `environment.ts`. Hardcoded URLs point at the wrong place after deployment, and an API key in a browser bundle is readable by anyone.

---

## How zero-config discovery works

`Initialize()` with no config does this (from the SDK source):

1. **In a browser**, it looks for `/_cfg` on the page's own origin (and on parent path segments, for path hosting). A valid answer is JSON with `port`, `runtimeID`, and optionally `hostingMode` and `pathHosted`.
2. **If no `/_cfg` answers** (local `npm run dev`, or Node with no `window`), it falls back to port **61888** on the page's hostname (`localhost` in Node). **MACHHUB Workbench** (a desktop app, see `machhub-workbench`) or the **MACHHUB Designer extension** in VS Code answers there and handles credentials for you. Only one of them can use the port. Below, "the Designer" means either.
3. The application ID comes from the runtime ID, and HTTP calls go to `<host>/machhub/...`. MQTT goes to `ws(s)://<host>/mqtt`.

Where `/_cfg` comes from:

| Where the app runs | Who serves `/_cfg` and `/machhub` |
|---|---|
| `npm run dev` on your machine | Nobody, so the SDK falls back to Workbench or the Designer on `localhost:61888`. Keep one of them connected |
| Uploaded to MACHHUB as an **SPA** | MACHHUB's generated `server.js`, which replaces any `server.js` you upload |
| Uploaded to MACHHUB as **SSR** | MACHHUB's proxy wrapper in front of your node server |

The domain comes the same way: from the runtime ID once deployed, and from the Designer's connection in development (its proxy adds `Domain: domains:<id>` to every request). Point the Designer at another runtime or domain and the same code follows it.

So **a spa must not ship its own server**. A custom Express/Next/SvelteKit server doesn't serve `/_cfg` and doesn't proxy `/machhub`. The framework skills (`machhub-nextjs-react`, `machhub-sveltekit-svelte`, `machhub-nuxt-vue`, `machhub-angular`) show the client-only setup for each framework. An app that needs server-side code is an **ssr** app, and the SDK does not run in its server: see `machhub-ssr-app`.

---

## Never hardcode the domain ID

An app or script doesn't know which domain it runs in, and shouldn't. The domain is wherever it is deployed, or whatever the Designer is connected to, so a literal like `'my_app'` breaks the first time someone connects to a domain with another name. Sign-in then fails with `401 User not allowed in this domain`, which looks like a wrong password.

- ❌ No `application_id` in `Initialize()`, no `APP_ID` constant, no `<domain>.<collection>` prefixes in app code.
- ✅ Collection calls take the short name (`sdk.collection('deals')`); the server adds the domain.
- ✅ Record IDs come from the server. Keep the `RecordID` a record came back with, or `RecordIDToString(record.id)` for a URL or a Map key, and never rebuild one from a bare ID (see `machhub-sdk-collections`). Route on the full ID string, not on the part after `:`.
- ✅ To show which workspace this is, or for a value that differs per workspace, use `workspace` (see `machhub-workspace-settings`), never a constant.
- ✅ Inside a Process, the domain is `context.domain_id` (see `machhub-sdk-processes`). Raw Process SQL is the one place that spells it out (`` `<domainId>.<collection>` ``), because SQL has no short names.

---

## One SDK per app

Create the SDK once and share it. Call `Initialize()` once; concurrent callers share the same promise.

```ts
// src/lib/machhub/sdk.ts
import { SDK } from '@machhub-dev/sdk-ts';

const sdk = new SDK();
let ready: Promise<boolean> | null = null;

export async function getSDK(): Promise<SDK> {
  ready ??= sdk.Initialize();
  if (!(await ready)) {
    ready = null; // allow a retry
    throw new Error('MACHHUB SDK failed to initialize. Is MACHHUB Workbench or the Designer extension connected?');
  }
  return sdk;
}
```

```ts
// anywhere
const sdk = await getSDK();
const rows = await sdk.collection('products').getAll();
```

❌ Don't do `new SDK()` + `Initialize()` inside each function. Every instance opens its own MQTT connection.

Accessing `sdk.auth`, `sdk.tag`, `sdk.historian`, `sdk.processes`, `sdk.collection(...)` or `sdk.bridge(...)` before `Initialize()` resolves throws `SDK is not initialized`.

---

## Explicit config: only outside a MACHHUB app

`Initialize(config)` accepts:

```ts
interface SDKConfig {
  application_id: string;   // the domain (Workspace) ID, e.g. 'my_app'
  workspace_id?: string;    // SDK 2: the same by its MACHHUB 2 name; application_id wins
  developer_key?: string;   // an API key; sent as X-Machhub-Api-Key and as the MQTT password
  httpUrl?: string;         // base URL; the SDK appends /machhub
  mqttUrl?: string;         // e.g. wss://host/mqtt
}
```

There is no `natsUrl`.

Use it **only** for code that isn't a browser app served by MACHHUB:

- **Node scripts on a dev machine with the Designer connected** don't need config either: call `Initialize()` with no arguments, and the SDK uses the Designer proxy on `localhost:61888`, which supplies credentials and the domain. See `machhub-headless-sdk`.
- **A service elsewhere** (a CI job, another backend) calling a remote MACHHUB: pass `application_id`, `httpUrl`, `mqttUrl`, and an **API key** created in MACHHUB (Account > API Keys). Keep the key in that service's secret store, never in a frontend bundle.

```ts
// Node service, not a browser app
const ok = await sdk.Initialize({
  application_id: 'my_app',
  httpUrl: 'https://machhub.example.com',
  mqttUrl: 'wss://machhub.example.com/mqtt',
  developer_key: process.env.MACHHUB_API_KEY
});
```

In Node there is no `localStorage`, so `sdk.auth.login()` keeps its token in memory for the life of the process.

End a Node script with `sdk.Close()` (SDK 2), or `process.exit()`. The open MQTT connection keeps the process running otherwise.

For Python, see `machhub-sdk-python`.

---

## Troubleshooting

| Symptom | Cause |
|---|---|
| `Initialize()` returns `false` in dev | Neither MACHHUB Workbench nor the Designer extension is connected, so nothing is on `localhost:61888` |
| Works in dev, fails after upload | The app shipped its own server, hardcoded URLs, or was uploaded as the wrong Application Type. Upload the static build as **SPA** |
| Works on port hosting, 404s on path hosting | Assets or routes assume `/`. Build with relative assets and set the router base (see the framework skill) |
| `SDK is not initialized` | Something used the SDK before `Initialize()` resolved. Gate rendering on the init promise |
| Calls return 401 | Not logged in. Use `sdk.auth.login()` (see `machhub-sdk-authentication`) |
| Login fails with `User not allowed in this domain` | The login is in no group of the request's domain. Either the user needs adding to a group of the domain the Designer is connected to, or the code passes an `application_id` naming another domain. Remove it |
