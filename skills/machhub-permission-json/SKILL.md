---
name: machhub-permission-json
description: Simple guide for users and AI on how to fill in the JSON when importing permission setups (features and scopes) on the MACHHUB Permissions page or via the Designer extension. No technical knowledge required.
license: MPL-2.0
---

# Importing Permissions — What to Type

On the **Permissions page**, click the **Import** button and paste a JSON object into the editor. The same document also lives at `_permissions/permissions.json` and is uploaded from the **Permissions** panel in the Designer extension.

> This is the *catalogue* of which features/actions/scopes exist. Granting them to roles is a separate file — see [machhub-groups-json](../machhub-groups-json/SKILL.md).

Here is what the JSON should look like:

```json
{
  "features": [
    {
      "name": "operator_panel",
      "description": "Access control for the operator panel",
      "actions": ["view", "create", "update", "delete"]
    },
    {
      "name": "reporting",
      "description": "Access control for reports",
      "actions": ["view", "export"]
    }
  ],
  "scopes": [
    "company",
    "self",
    "team"
  ]
}
```

---

## `features` — what to fill in

Each item in the `features` array represents one permission group.

| Field | What to put | Example |
|---|---|---|
| `name` | A short unique identifier, no spaces | `"operator_panel"` |
| `description` | A plain-English explanation *(optional)* | `"Access to the operator panel"` |
| `actions` | A list of things users can do | `["view", "approve", "export"]` |

**Rules:**
- `name` must be unique. If a feature with this name already exists it will be **updated**. If it doesn't exist it will be **created**.
- `actions` can be anything you want — they are your own custom verbs (e.g. `"view"`, `"approve"`, `"export"`, `"configure"`).
- You can omit `description` if you don't need them.

---

## `scopes` — what to fill in

`scopes` is a simple list of scope names (plain strings).

```json
"scopes": ["company", "self", "team"]
```

**Rules:**
- Each value is a short name like `"company"` or `"self"`.
- If a scope with that name already exists it will be skipped — no duplicates will be created.
- You can leave `scopes` out entirely if you only want to import features.

---

## Minimal example (features only)

```json
{
  "features": [
    {
      "name": "dashboard",
      "actions": ["view", "configure"]
    }
  ]
}
```

## Scopes only

```json
{
  "features": [],
  "scopes": ["company", "self"]
}
```

---

## What the import does

- **Creates** any feature or scope that does not exist yet.
- **Updates** an existing feature if the `name` matches.
- **Never deletes** anything — it is safe to run multiple times.

---

## Using it from the Designer extension

In MACHHUB Workbench the file is the same, but there is no panel: press **Deploy** on the project page and choose it. See `machhub-workbench`.

1. Put the file at `_permissions/permissions.json`.
2. Open the **Permissions** panel — `permissions.json` appears next to `groups.json` with a colored status dot (synced / modified / new / server-only).
3. Right-click it:
   - **Upload to Server** — push your local catalogue.
   - **Download from Server** — pull the server's catalogue.
   - **Compare JSON with Server** — side-by-side diff of local vs server (metadata ignored, both sides sorted, so a freshly downloaded file reads as synced).

The panel's title-bar **Upload** / **Download** buttons sync *both* `permissions.json` and `groups.json` together, and always in that order — a group assignment naming a feature that does not exist yet has nothing to attach to.

---

## Next step: assigning permissions to groups

This page manages the *catalogue* of features and scopes. To assign those permissions to
**groups** (and to import/export a group's permissions in bulk), use the **Groups page** —
see [`GROUPS.md`](./GROUPS.md). Import features/scopes here **first**, then import group
permissions there.
