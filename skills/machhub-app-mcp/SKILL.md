---
name: machhub-app-mcp
description: Give a hosted MACHHUB 2 app tools that its assistant and its people's own AI clients (Claude Code, any MCP client) can call. Use when writing the "agent" part of machhub.app.json, adding an AI or MCP tool to an app, answering a tool with defineTool, building the app's AI client keys or change approval pages with sdk.aiClients, or when a tool is pending, missing from a client's list or refused.
license: MPL-2.0
metadata:
  related_skills: "machhub-ssr-app, machhub-sdk-processes, machhub-sdk-authentication, machhub-permission-json"
---

# An app's AI tools and MCP address

Needs MACHHUB 2 and `@machhub-dev/sdk-ts` 2.

The app declares its tools in `machhub.app.json`. MACHHUB builds the app's assistant from it on upload, an admin approves the tools, and two callers can then use them:

- the app's own chat, through `sdk.chat()`;
- each person's own AI client, over MCP at the app's address, `<app>/machhub/mcp`.

Every call runs as the signed-in person, so a tool can do only what both the admin approved and that person may do. MACHHUB serves the MCP address: never write an MCP server, an OAuth flow or a key store in the app.

## 1. Declare the tools

`machhub.app.json` goes at the **root of the uploaded build**. The Designer adds the project's copy when the build has none; a zip sent through the MCP, and a build deployed with MACHHUB Workbench, must contain it.

```json
{
  "agent": {
    "name": "Stores",
    "instructions": "Help people with stock.",
    "tools": {
      "processes": [
        "stores/reorder",
        { "path": "stores/adjust", "permission": { "feature": "collections", "action": "read-write" } }
      ],
      "routes": [{
        "name": "stock_level",
        "title": "Stock level",
        "description": "Stock on hand for one SKU. Use it before suggesting a reorder.",
        "effect": "read",
        "params": {
          "type": "object", "additionalProperties": false, "required": ["sku"],
          "properties": { "sku": { "type": "string", "description": "for example SEAL-40" } }
        },
        "permission": { "feature": "collections", "action": "read" }
      }],
      "builtin": ["query_historian_range"],
      "client": [{ "name": "highlight_line", "description": "Highlights a line on the screen." }]
    },
    "mcp": { "approve_path": "/ai-changes" }
  }
}
```

| Kind | Answered by | Reads or changes | Offered over MCP |
|---|---|---|---|
| `processes` | A MACHHUB Process that has a `tool` spec | Both | Yes, except one with a `tag_write` output |
| `routes` | The app's own server. `ssr` apps only | Reads only | Yes |
| `builtin` | A MACHHUB read verb | Reads only | Yes |
| `client` | The page that is open | The app's screen | No, only the app's chat |

Choose by effect: **anything that changes data is a Process.** A route with any `effect` other than `"read"` is dropped, and its `sdk` cannot write.

- `params` is a JSON Schema object with `"additionalProperties": false`, at most 20 properties and 3 levels.
- `description` is what the model chooses by: say what the tool returns and when to use it.
- `permission` is what the caller must hold, from the Workspace's catalogue (`machhub-permission-json`). Set it on every tool that shows restricted data. Without it anyone with "App assistant" can call the tool, and someone who lacks it does not see the tool at all.
- A mistake drops that one tool and is listed in `problems` in the upload's answer. Read it after every upload.

A Process becomes a tool through its own `tool` spec, beside its code:

```json
"tool": {
  "title": "Reorder",
  "description": "Reorder one SKU from the supplier.",
  "params": { "type": "object", "additionalProperties": false, "required": ["sku"],
    "properties": { "sku": { "type": "string" } } },
  "effect": "write",
  "confirm": "Reorder {sku}?"
}
```

`confirm` is the sentence the person approves; it is required for a write, so name every argument that matters in it. The arguments arrive as the run's inputs.

With the MACHHUB MCP connected, send the same object as `tool` in `machhub_processes_create` or `machhub_processes_update` (`remove_tool` undoes it). Any later edit of that Process makes the approved tool stop until the app is deployed and approved again.

## 2. Answer a route tool

MACHHUB calls `POST /_machhub/tools/<name>` on the app's server. Answer with `defineTool`, which checks that MACHHUB signed this call and that it is used once:

```ts
// SvelteKit: src/routes/_machhub/tools/stock_level/+server.ts
import { defineTool, ToolError } from '@machhub-dev/sdk-ts/server';

export const POST = defineTool('stock_level', async ({ args, user, sdk }) => {
  const rows = await sdk.collection('stock').filter('sku', '=', args.sku).getAll();
  if (!rows.length) throw new ToolError('No such SKU');   // the person sees this text
  return { sku: args.sku, on_hand: rows[0].on_hand };
});
```

- **Use the `sdk` it hands you.** It reads as the person who asked. The app's runtime credentials (`MACHHUB_CLIENT_SECRET`) or a shared client would show everyone everything the app can see.
- Return only what the question needs. An answer may be 256 KB and take 20 seconds at most.
- Any error other than `ToolError` reaches the person as a general failure; the detail stays in the app's log.
- Next.js: `app/%5Fmachhub/tools/<name>/route.ts`, because Next ignores folders that start with `_`. Nuxt: pass `toWebRequest(event)`. Express: `defineNodeTool`, mounted before `express.json()`.

## 3. Build the people's pages in the app

People make their keys and approve changes **inside the app**. Never send them to MACHHUB. They sign in with `sdk.auth.login` (`machhub-sdk-authentication`), then:

```ts
const { enabled, changes, url } = await sdk.aiClients.info();   // url ends in /machhub/mcp
const { token, key } = await sdk.aiClients.createKey({ name: 'My laptop', days: 90, changes: true });
const keys = await sdk.aiClients.keys();
await sdk.aiClients.removeKey(key.id);

const waiting = await sdk.aiClients.changes();
const change = await sdk.aiClients.change(id);
await sdk.aiClients.approve(id);      // runs the change once, as this person
await sdk.aiClients.decline(id);
```

Build two pages:

1. **AI clients**: hide it when `enabled` is false. Show `url`, the person's keys, and a form for a new key. Offer "can ask for changes" only when `changes` is true. Show `token` once, with a copy button, in a ready command:

   ```
   claude mcp add --transport http stores <url> --header "X-Machhub-Api-Key: <token>"
   ```

2. **The approval page** at `agent.mcp.approve_path`. MACHHUB opens it as `<approve_path>?change=<id>`. Keep the query through sign-in, show `change.asks` word for word, and show Approve only when `change.canApprove` and `change.status === 'waiting_for_approval'`. Decline is always allowed. Without `approve_path` the link opens the app's first page.

Call `approve` only from the person's click. Approving for them, or on a timer, removes the one check between a model and the data. `approve` may answer `running`: read the change again until it ends.

## 4. Switch it on

An admin does this once per app, on the app's assistant card (Applications > the app's menu > Assistant):

1. Review the tools, switch off any that should not be used, and approve. A tool that is new or changed in a later upload waits for approval again; a switched-off one can be switched back on and approved.
2. Turn on **Open to AI clients (MCP)**, and **Let AI clients ask for changes** if the app has write tools. Changes also need the MCP settings of the box to allow them.
3. Give the people's group the feature `app_assistant`: `read` to ask, `read-write` to approve. Give it whatever the tools' `permission` asks for too.

Through the MACHHUB MCP you can prepare this but not do it. `machhub_applications_get_assistant` shows each tool's state, and `machhub_applications_update_assistant` switches tools off, or back on to wait for approval, and sets the tokens per day. Both need a Workspace superuser's key. Approving, opening the app to AI clients and making keys are a person's job: tell them what is waiting and where (Applications > the app's menu > Assistant).

Restart the app after a MACHHUB upgrade: the address and the tools' signing key are set when it starts.

## When it does not work

| Symptom | Cause |
|---|---|
| A tool is not on the card | It is in the upload's `problems`: unknown permission, no `tool` spec, open `params`, or a route in an app that is not `ssr` |
| The card has the tool, the client does not list it | It is pending or off, the person lacks its `permission`, or it is a `client` tool or one that writes tags |
| Write tools are missing for everyone | **Let AI clients ask for changes** is off on the card or in the box's MCP settings, or the key was made without changes |
| `/machhub/mcp` answers 404 | The app is not open to AI clients, has no approved tools, or has not restarted since the upgrade |
| 403 "this key is for another app" | A key made inside an app opens that app only |
| `sdk.aiClients` is refused for a signed-in person | They signed in through a collection (`sdk.collection(...).auth`), or lack "App assistant". It needs a MACHHUB user |
| A route tool fails for everyone | The handler threw: read `machhub.applications.logs` |
| `sdk.tag` throws in a tool's Process | A run that acts for a person has no `sdk.tag`. Read with a `tag` input (`machhub-sdk-processes`) |
