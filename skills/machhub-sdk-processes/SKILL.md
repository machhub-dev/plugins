---
name: machhub-sdk-processes
description: "MACHHUB Processes: write, schedule, and execute Python or TypeScript code on the MACHHUB platform. Use when: configuring process triggers (cron, interval, tag_change, HTTP endpoint, manual, startup, hardware, collection_change), defining process inputs (tag reads, SQL queries) and outputs (SQL writes, tag writes, notifications), calling the ready-made `sdk` from process code, invoking a process from the frontend SDK, managing Python/npm package dependencies, or writing user code inside a Process (execute function context pattern)."
license: MPL-2.0
metadata:
  related_skills: "machhub-sdk-python, machhub-sdk-initialization, machhub-sdk-realtime, machhub-sdk-collections"
---

## Overview

**Processes** is MACHHUB's server-side code execution platform. It allows you to write Python or TypeScript functions that run on the MACHHUB backend, triggered by schedules, tag changes, HTTP calls, or manually.

**Use this skill when:**
- Scheduling background jobs (cron, interval timers)
- Reacting to IoT tag changes with server-side logic
- Exposing custom HTTP endpoints on MACHHUB
- Running data processing, aggregations, or automations
- Invoking server-side logic from the frontend
- Managing Python/TypeScript package dependencies per domain

**Key concepts:**
- Processes are **per-domain** — each domain has isolated Python and TypeScript workers
- Code is wrapped in an `execute(context)` function — you write the body only
- Inputs are resolved **before** your code runs (tag values, SQL results injected into `context`, HTTP body in `context.inputs`)
- Outputs are processed **after** your code returns (SQL writes, tag writes, notifications using `{{output.field}}`)
- Version-controlled: code changes increment the version and create a new file

---

## Where Processes Live on Disk

In a Designer workspace each process is a file at `_processes/<name>.json`, holding exactly
the document described below — triggers, inputs, outputs and the `code` string. Sub-folders
under `_processes/` are the process's **folder**, so `_processes/reports/daily.json` is the
process `daily` in folder `reports`.

A process's identity is the `name` inside the file **plus** that folder, not the filename:
the same name in two folders is two processes, and two files in one folder declaring the
same name are one process to the server, so neither is uploaded.

From the **Processes** panel, right-click a process for **Open Code** (edits the `code`
field as a real `.ts`/`.py` file and saves back into the JSON), **Open JSON**, **Compare
Code / JSON with Server**, **Upload to Server**, **Download from Server** or **Delete Process**.

---

## Process Data Model

```typescript
type ProcessLanguage = 'python' | 'typescript';
type TriggerType     = 'cron' | 'interval' | 'tag_change' | 'http' | 'manual' | 'startup'
                     | 'hardware' | 'collection_change';   // these two need MACHHUB 2
type InputType       = 'tag' | 'sql';
type OutputType      = 'sql' | 'tag_write' | 'notification';   // notification needs MACHHUB 2

interface ProcessTrigger {
  type: TriggerType;
  config: TriggerConfig;
}

interface TriggerConfig {
  cron_expression?: string;        // e.g. "*/5 * * * *"
  interval_value?: number;         // e.g. 30
  interval_unit?: string;          // "seconds" | "minutes" | "hours"
  tag?: string;                    // e.g. "namespace/path/tag" (supports MQTT wildcards + and #)
  endpoint?: string;               // e.g. "my-endpoint" → POST /process/my-endpoint
  startup_delay_seconds?: number;  // for startup triggers: wait this long after the engine starts
}

interface ProcessInput {
  name: string;                    // accessible as context.inputs.name
  type: InputType;
  config: InputConfig;
}

interface InputConfig {
  tag?: string;                    // for tag input: tag path
  query?: string;                  // for sql input: SurrealDB query (domain-scoped)
}

interface ProcessOutput {
  type: OutputType;
  config: OutputConfig;
}

interface OutputConfig {
  query?: string;                  // for sql: supports {{output.field}} placeholders
  tag?: string;                    // for tag_write: tag path
  field?: string;                  // for tag_write or notification: dot-notation path in return value e.g. "result.value"
  optional?: boolean;              // for tag_write or notification: skip when field is missing (or false/empty for notification)
  channel_id?: string;             // for notification: channel record ID or exact name; supports {{output.field}}
  recipients?: string[];           // for notification: recipient/user/group IDs or raw addresses; supports {{output.field}}
  subject?: string;                // for notification: optional subject; supports {{output.field}}
  body?: string;                   // for notification: message body; supports {{output.field}}
  format?: 'text' | 'markdown' | 'html' | 'json';
  priority?: 'critical' | 'high' | 'medium' | 'low';
  async?: boolean;                 // for notification: queue in outbox with retries instead of sending now
}

interface ProcessKey   { key: string; }
interface ProcessValue { value: string; }

interface Process {
  id?: string;                     // "processes:xxx" — auto-generated by backend; NEVER set on create
  domain_id?: string;              // owning domain record ID — auto-assigned; never set on create
  name: string;                    // stored as "domainKey.processName"
  language: ProcessLanguage;
  enabled: boolean;                // auto-execution on/off
  log_enabled: boolean;            // execution logging on/off
  code: string;                    // user code body
  version: number;                 // auto-incremented on code change
  triggers: ProcessTrigger[];
  inputs: ProcessInput[];
  outputs: ProcessOutput[];
  keys?: ProcessKey[];             // per-process environment keys
  values?: ProcessValue[];         // per-process environment values
  createdBy?: string;              // creator record ID
  createdDt?: string;              // ISO 8601 creation timestamp
  updated_dt?: string;             // ISO 8601 last-updated timestamp
}
```

> **Trigger runtime `data`** — the `data` field is populated at execution time and is never persisted. See each trigger type's section below for its shape.

### Two shapes of the same process

The Designer file (`_processes/*.json`) and the SDK nest each trigger, input and output's fields under `config`, as above. The MACHHUB MCP tools (`machhub_processes_create`, `_update`, `_get`) are **flat**, with no `config`:

```
triggers: [{ "type": "cron", "cron_expression": "*/5 * * * *" }, { "type": "tag_change", "tag": "plant/line1/state" }]
inputs:   [{ "name": "temp", "tag": "plant/line1/temp" }, { "name": "rows", "query": "SELECT * FROM readings LIMIT 10;" }]
outputs:  [
            { "tag": "plant/line1/alert", "field": "level", "optional": true },
            { "query": "UPDATE ..." },
            { "channel_id": "Ops Email", "recipients": ["ops@example.com"], "subject": "Alert", "body": "Temp {{output.temp}}°C", "field": "alert", "optional": true }
          ]
```

An input's or output's `type` is inferred from `tag`, `query` or `channel_id`, so leave it out over MCP. Do not paste one shape into the other.

---

## Trigger Types

### Cron
Runs on a standard cron schedule.
```
Expression examples:
  "*/5 * * * *"     — every 5 minutes
  "0 8 * * 1-5"     — weekdays at 8am
  "0 0 * * *"       — daily at midnight
```

### Interval
Runs every N seconds/minutes/hours after the previous execution completes.
```
interval_value: 30, interval_unit: "seconds"  → every 30 seconds
interval_value: 1,  interval_unit: "hours"    → every hour
```

### Tag Change
Fires whenever a tag value changes (MQTT subscription). Supports MQTT wildcards in the tag path.
```
tag: "production/line1/status"       — exact topic
tag: "production/+/status"           — single-level wildcard (one segment)
tag: "production/#"                  — multi-level wildcard (all subtopics)
```
> The new value can be accessed from `trigger.data.payload` directly.

**`trigger.data` available in worker context:**
```typescript
trigger.data = {
  topic:           string,                   // concrete topic that fired, e.g. "production/line1/status"
  payload:         unknown,                  // decoded JSON value or raw string
  retain:          boolean,
  content_type:    string | undefined,
  user_properties: Record<string, string>    // MQTT 5 user properties (flat map)
}
```

### HTTP Trigger
Exposes a POST endpoint on MACHHUB:
```
endpoint: "calculate-oee"
→ POST /process/calculate-oee

endpoint: "oee/line1"
→ POST /process/oee/line1
```
The request body (JSON) is merged into `context.inputs` — each top-level key becomes an input override (highest precedence over configured inputs).  
The process return value is sent back as the HTTP response body **immediately** — outputs (SQL writes, tag writes) execute asynchronously in the background.

Endpoint slugs must be **lowercase alphanumeric, hyphens, and forward-slashes** for multi-level grouping.
Pattern: `^[a-z0-9-]+(/[a-z0-9-]+)*$`  No leading/trailing slashes.

**`trigger.data` available in worker context:**
```typescript
trigger.data = {
  method:  string,                         // "POST"
  headers: Record<string, string>,         // first value per header name
  query:   Record<string, string>,         // URL query params
  body:    Record<string, unknown>         // parsed JSON request body
}
```
> Body fields are also merged into `inputs` — `trigger.data.body` and `inputs` overlap. Use `inputs` for convenience, `trigger.data` for raw request inspection (headers, query params, method).

### Startup
Fires once when the process engine starts, and again whenever the domain's worker is
restarted. Use it to seed a tag with a boot value or to warm a cache — a `tag_change`
trigger does not fire for the value that is already retained when the engine comes up.

```json
{ "type": "startup", "config": { "startup_delay_seconds": 10 } }
```

`startup_delay_seconds` is optional and takes decimals (`0.5` = 500 ms); omit it to fire
immediately. Give dependent processes different delays if one has to settle before the next
runs. Only **enabled** processes are re-fired on a worker restart.

### Hardware (MACHHUB 2)

Fires on the box's own I/O. `point` is an address such as `DI0`, `BUTTON`, `AI0` or `SYS.CPU_TEMP`; `edge` is `rising`, `falling`, `both` or `change`. An analog point takes a `threshold` (with `hysteresis`), or a `deadband` with `change`.

```json
{ "type": "hardware", "config": { "point": "DI0", "edge": "rising", "debounce_ms": 50 } }
```

`trigger.data` holds `point`, `value`, `previous`, `edge` and `at`.

### Collection Change (MACHHUB 2)

Fires when a record is made or changed. `event` is `create`, `update` or `both`; `fields` limits updates to those fields.

```json
{ "type": "collection_change", "config": { "collection": "orders", "event": "update", "fields": ["status"] } }
```

`trigger.data` holds `event`, `record_id`, `record`, `previous` and `changed_fields`. A process that updates the collection it listens to can fire itself: name the `fields` it does not write.

### Manual Execution
Processes with **no triggers** configured can still be run on demand:
- Via the **Run** button in the MACHHUB UI
- Via the **Execute by Name** API (see *Invoking a Process* section)

When run manually, `context.trigger.type` is `"manual"` and `context.trigger.config` is `{}`.

---

## Writing Process Code

You write only the **function body**. MACHHUB wraps it automatically.

### TypeScript Process

Your code runs inside:
```typescript
async function execute(context: ProcessContext): Promise<any> {
  const { inputs, trigger } = context;   // destructured for convenience
  // YOUR CODE HERE
}
```

**Context object:**
```typescript
interface ProcessContext {
  inputs: Record<string, any>;   // resolved input values (tag reads, SQL results, HTTP body fields)
  trigger: {
    type: string;                // the trigger type that fired; "manual" for a run by hand or by name
    config: {
      cron_expression?: string;  // set for cron triggers
      interval_value?: number;   // set for interval triggers
      interval_unit?: string;    // set for interval triggers
      tag?: string;              // set for tag_change triggers
      endpoint?: string;         // set for http triggers
    };
    // Runtime-only — never persisted; populated per invocation
    data?: {
      // tag_change
      topic?: string;            // concrete topic that fired
      payload?: unknown;         // decoded JSON or raw string
      retain?: boolean;
      content_type?: string;
      user_properties?: Record<string, string>;
      // http
      method?: string;
      headers?: Record<string, string>;
      query?: Record<string, string>;
      body?: Record<string, unknown>;
    };
  };
  timestamp: string;             // ISO 8601 execution timestamp
  domain_id: string;             // domain record ID
  process_name: string;          // process name
  process_id: string;            // record ID of this process
  execution_id: string;          // ID of this run
  // MACHHUB 2
  identity: Record<string, any> | null;   // who the run acts for, when it acts as a person
  hardware: object;              // the box's own inputs, outputs, display and serial ports
}
```

> **HTTP body handling:** For HTTP-triggered processes the request body fields are merged into `inputs`, not `trigger`. Access them via `inputs.myField`.  
> **Tag change value:** the new value is in `trigger.data.payload`. It is not in `inputs`, unless you add a **tag Input** for that tag.

**Example — TypeScript process body:**
```typescript
// Inputs and trigger are available directly (destructured by the wrapper)
const sensorValue = inputs.temperature;     // from a tag input named "temperature"
const latestRecord = inputs.latestReading;  // from an sql input named "latestReading"

// Your logic
const isAbnormal = sensorValue > 80;

if (isAbnormal) {
  console.log(`Abnormal temperature: ${sensorValue}`);
}

// Return value is used by outputs
return {
  status: isAbnormal ? 'alert' : 'normal',
  value: sensorValue,
  timestamp: new Date().toISOString()
};
```

See full example: [process.typescript.example.ts](./templates/process.typescript.example.ts)

---

## The SDK inside a Process

Process code has a ready, signed-in `sdk` for its own Workspace, so **never import, configure or close one**:

| Language | What `sdk` is | Needs |
|---|---|---|
| TypeScript | `@machhub-dev/sdk-ts` | MACHHUB 1 or 2 |
| Python | `AsyncSDK` of `machhub-sdk`: snake_case, and `await` every call that reaches the server | MACHHUB 2 |

**TypeScript:**

```typescript
// Read all records from a collection. Use the SHORT collection name; the server adds the domain
const records = await sdk.collection("readings").getAll();

// Create a new record
const record = await sdk.collection("events").create({
  type: "alert",
  value: 95,
  timestamp: new Date().toISOString()
});
```

**Python** (all of it: `machhub-sdk-python`):

```python
records = await sdk.collection("readings").limit(100).get_all()
record = await sdk.collection("events").create({"type": "alert", "value": 95})
sdk.log.info("made", record["id"])
```

- `sdk.log.info/debug/warn/error(...)` writes to this process's own **Logs** tab when logging is on for it. `console.log` and `print` go to the log every process of that language in the domain shares.
- `sdk.env.get("ERP_URL", fallback)` and `sdk.env.require("ERP_KEY")` read the variables set under Processes > Environment.

The SDK is domain-scoped to the domain the process belongs to — it can only access resources within that domain. The collection, tag, historian, notification, and bridge APIs work as in `machhub-sdk-collections`, `machhub-sdk-realtime`, and `machhub-sdk-advanced`. `sdk.auth.login` is not needed; the worker is already authenticated.

> **Python on MACHHUB 1:** there is no `sdk` in Python processes. Use tag and SQL Inputs and Outputs.

> **`sdk.tag` and app tools:** when a Process runs as a person (an app's AI tool, or `machhub_processes_run`), `sdk.tag` throws. Read with a `tag` input and write with a `tag_write` output instead; the person's rights are checked on both. Cron, interval, tag change, HTTP and startup runs keep `sdk.tag`. `sdk.collection`, `sdk.notifications` and `sdk.processes` still work. Making a Process a tool: `machhub-app-mcp`. `sdk.Close` throws there too, and Python's `sdk.close` in every run.

### Python Process

Your code runs inside:
```python
def execute(context):          # "async def" when your code uses await (MACHHUB 2)
    inputs = context['inputs']
    trigger = context['trigger']
    # YOUR CODE HERE
```

**Context structure:**
```python
context = {
    'inputs':       { ... },         # resolved input values (tag reads, SQL results, HTTP body fields)
    'trigger': {
        'type':   'cron',            # the trigger type that fired; 'manual' for a run by hand or by name
        'config': {
            'cron_expression': '...', # set for cron; or
            'interval_value':  30,    # set for interval; or
            'interval_unit':   '...',
            'tag':             '...',  # set for tag_change; or
            'endpoint':        '...',  # set for http
        },
        # Runtime-only — populated per invocation, never persisted
        'data': {
            # tag_change
            'topic':           '...',  # concrete topic that fired
            'payload':         ...,    # decoded JSON value or raw string
            'retain':          False,
            'content_type':    '...',
            'user_properties': {},     # MQTT 5 user properties (flat dict)
            # http
            'method':          'POST',
            'headers':         {},     # first value per header name
            'query':           {},     # URL query params
            'body':            {},     # parsed JSON request body
        },
    },
    'timestamp':    '2026-04-02T...', # ISO 8601
    'domain_id':    'domains:xxx',
    'process_name': 'myProcess',
    'process_id':   'processes:xxx',
    'execution_id': '...',
    'identity':     None,             # MACHHUB 2: who the run acts for, when it acts as a person
    'hardware':     ...,              # MACHHUB 2: the box's own inputs, outputs, display and serial ports
}
```

> **HTTP body handling:** For HTTP-triggered processes the request body fields are merged into `inputs`, not `trigger`. Access them via `inputs['myField']`.  
> **Tag change value:** the new value is in `trigger['data']['payload']`. It is not in `inputs`, unless you add a **tag Input** for that tag.

**Example — Python process body:**
```python
from datetime import datetime, timezone

# inputs and trigger are local vars available in the wrapper
sensor_value = inputs['temperature']   # from a tag input named "temperature"
latest = inputs.get('latestReading')   # from an sql input named "latestReading"

# Your logic
is_abnormal = sensor_value > 80

if is_abnormal:
    print(f"Abnormal temperature: {sensor_value}")

# Return value is used by outputs
return {
    "status": "alert" if is_abnormal else "normal",
    "value": sensor_value,
    "timestamp": datetime.now(timezone.utc).isoformat()
}
```

See full example: [process.python.example.py](./templates/process.python.example.py)

---

## Inputs

Inputs are resolved **before** your code runs and injected into `context.inputs`.

### Tag Input
Reads the current value of a tag. Supports MQTT wildcards (`+` and `#`).

**Exact tag path:**
```
name: "temperature"
type: "tag"
config.tag: "sensors/room1/temperature"

→ context.inputs.temperature = 25.4
```

**Wildcard tag path** — returns a map keyed by concrete topic:
```
name: "allRoomTemps"
type: "tag"
config.tag: "sensors/+/temperature"

→ context.inputs.allRoomTemps = {
     "sensors/room1/temperature": 25.4,
     "sensors/room2/temperature": 22.1,
     ...
   }
```
`+` matches a single topic level; `#` matches all remaining levels (multi-level). The result is always a `Record<string, any>` / `dict` keyed by the matching topic string.

### SQL Input
Runs a SurrealQL query (domain-scoped — can only access tables in your domain). Unlike the SDK, raw SQL uses the **full table name** `<domainId>.<collection>`. In these examples `myapp` stands for your domain ID:
```
name: "latestReading"
type: "sql"
config.query: "SELECT * FROM myapp.readings ORDER BY created_dt DESC LIMIT 1;"

→ context.inputs.latestReading = [{ id: "...", value: 25.4, ... }]
```

---

## Outputs

Outputs are processed **after** your code returns, using the return value.

### SQL Output
Executes a query using `{{output.field}}` placeholders replaced by your return value:
```
type: "sql"
config.query: "UPDATE myapp.status SET value = '{{output.status}}' WHERE id = 'myapp.status:main';"
```
`{{output.status}}` is replaced with `returnValue.status`.

### Tag Write
Writes a value from your return object to a tag:
```
type: "tag_write"
config.tag: "alerts/room1/status"
config.field: "status"             # dot-notation: "result.nested.value" also works
```
Writes `returnValue.status` to the tag `alerts/room1/status`.

Set `optional: true` (`config.optional` in the nested shape) on an output that only applies on some branches: when the field is missing or `null` in the return value, the write is skipped rather than failing the run.

### Notification (MACHHUB 2)

Sends a message through any configured notification channel in the Workspace (`email`, `msgraph`, `telegram`, `whatsapp`, `teams`, `slack`, `webhook`, `onboard_display`):

```json
{
  "type": "notification",
  "config": {
    "channel_id": "Ops Email",
    "recipients": ["ops@example.com", "groups:shift_leads"],
    "subject": "High temp on {{output.line}}",
    "body": "Sensor reached {{output.value}}°C.",
    "priority": "high",
    "field": "shouldNotify",
    "optional": true
  }
}
```

- `channel_id` takes `"notification_channels:<id>"` or the channel's exact name.
- `recipients` takes `"notification_recipients:<id>"`, `"users:<id>"`, `"groups:<id>"` or raw addresses (email, Telegram chat ID, WhatsApp phone). Omit it for self-addressed channels (Teams, Slack, Webhook, Onboard Display).
- `channel_id`, `recipients`, `subject` and `body` accept `{{output.field}}` placeholders, escaped for the channel's format (`text`, `markdown`, `html`, `json`). When `body` is omitted, `field` supplies the message text.
- With `optional: true`, `field` is required: when that field is missing, `null`, `false` or empty string (`""`) in the return value, sending is skipped instead of failing the run.
- `async: true` queues the delivery in the outbox with automatic retries instead of waiting on the provider. A failed notification does not block later outputs in the list, though the run still ends failed.
- To send imperatively from Process code instead of a declarative output, call `await sdk.notifications.send(...)` (`machhub-sdk-advanced` / `machhub-sdk-python`).

---

## SDK Client API (`sdk.processes`)

After initializing the SDK, the `processes` namespace exposes three methods for managing and invoking processes from the frontend.

### `sdk.processes.execute(name, input?)`

Executes a process by name with optional input data. Works for any process regardless of its configured triggers.

```typescript
// Execute a process (no input)
const result = await sdk.processes.execute('processName');

// Execute a process with input data
const result = await sdk.processes.execute('calculateOEE', {
  lineId: 'line1',
  shift: 'morning'
});
```

**Signature:**
```typescript
execute(name: string, input?: Record<string, any>): Promise<any>
```

- `name` — the process name (e.g. `"processName"`)
- `input` — optional key/value pairs merged into `context.inputs` (override/supplement configured inputs)
- Returns the process return value directly

---

### `sdk.processes.getProcesses()`

Retrieves all processes belonging to the current domain.

```typescript
const processes: Process[] = await sdk.processes.getProcesses();

for (const p of processes) {
  console.log(p.name, p.language, p.enabled, p.version);
}
```

**Signature:**
```typescript
getProcesses(): Promise<Process[]>
```

---

### `sdk.processes.changeTriggers(id, triggers)`

Replaces the trigger list for a specific process. Overwrites all existing triggers with the provided array.

```typescript
import type { ProcessTrigger } from '@machhub-dev/sdk-ts';

const newTriggers: ProcessTrigger[] = [
  {
    type: 'cron',
    config: { cron_expression: '0 * * * *' }   // every hour
  },
  {
    type: 'tag_change',
    config: { tag: 'sensors/+/temperature' }
  }
];

const updated: Process = await sdk.processes.changeTriggers('processes:abc123', newTriggers);
```

**Signature:**
```typescript
changeTriggers(id: RecordID, triggers: ProcessTrigger[]): Promise<Process>
```

- `id` — process record ID (string `"processes:xxx"` or `RecordID` object)
- `triggers` — full replacement trigger list (empty array `[]` removes all triggers)
- Returns the updated `Process` object

---

### Type Exports

The following types are exported from `@machhub-dev/sdk-ts` for use with the processes API:

```typescript
import {
  Process,           // main process record interface
  ProcessTrigger,    // { type: TriggerType; config: TriggerConfig }
} from '@machhub-dev/sdk-ts';

import type {
  ProcessLanguage,   // 'python' | 'typescript'
  TriggerType,       // 'cron' | 'interval' | 'tag_change' | 'http' | ...
  TriggerConfig,     // cron_expression, interval_value/unit, tag, endpoint, startup_delay_seconds
  InputType,         // 'tag' | 'sql'
  InputConfig,       // tag, query
  ProcessInput,      // name, type, config
  OutputType,        // 'sql' | 'tag_write' | 'notification'
  OutputConfig,      // query, tag, field, optional, channel_id, recipients, subject, body, format, priority, async
  ProcessOutput,     // type, config
  ProcessKey,        // { key: string }
  ProcessValue,      // { value: string }
} from '@machhub-dev/sdk-ts';
```

---

## Frontend SDK Quick Reference (`@machhub-dev/sdk-ts`)

In a browser app, read this instead of `node_modules/@machhub-dev/sdk-ts/dist/*.d.ts`:

```typescript
import { SDK } from '@machhub-dev/sdk-ts';

const sdk = new SDK();
await sdk.Initialize();                        // resolves true; urls and app id come from the host

// Live tags (MQTT; + and # wildcards)
await sdk.tag.subscribe('plant/line1/temp', (value, topic, meta) => { /* meta: quality, device time */ });
await sdk.tag.publish('plant/line1/setpoint', 72);   // retained by default
await sdk.tag.unsubscribe('plant/line1/temp');

// Collections: the short name, not collections:<id>
const rows = await sdk.collection('readings').filter('line', '=', 'L1').sort('created_dt', 'desc').limit(50).getAll();
const row  = await sdk.collection('readings').getOne(id);           // id: string or RecordID
await sdk.collection('events').create({ type: 'alert' });
await sdk.collection('events').update(id, { type: 'ack' });
await sdk.collection('events').delete(id);

// Processes, by name, as the signed-in user
const result = await sdk.processes.execute('calculateOEE', { line: 'Line1' });

// Notifications (MACHHUB 2 / SDK 2), through any Workspace channel
await sdk.notifications.send({ channel: 'Ops Email', recipients: ['ops@example.com'], subject: 'Alert', body: 'Line 1 stopped' });
```

A relation field can come back as `"table:id"`, `{ Table, ID }` or `{ tb, id }`; `AsRecordIDString(value)` turns any of them into `"table:id"`. Behind a path-hosted app the SDK keeps the page's own port in its URLs.

---

## Invoking a Process from the Frontend

From a MACHHUB app, **always** use the SDK. It runs as the logged-in user:

```typescript
const result = await sdk.processes.execute('calculateOEE', { line: 'Line1' });
```

See full service: [process-execute.service.ts](./templates/process-execute.service.ts)

### HTTP trigger: for external callers only
`POST /process/<endpoint>` requires an **API key** (`X-Machhub-Api-Key`) or a client secret. It exists for webhooks and other systems calling MACHHUB. Don't call it from a browser app: that would need an API key in the bundle, and without one the call fails with 401.
```bash
curl -X POST https://machhub.example.com/process/calculate-oee   -H "X-Machhub-Api-Key: $MACHHUB_API_KEY" -H "Content-Type: application/json"   -d '{"line":"Line1"}'
```

---

## Execution Behaviour

### Async outputs (HTTP and Execute-by-Name)
For HTTP-triggered processes and execute-by-name calls the function **return value is sent to the caller immediately** after your code completes. Outputs (SQL writes, tag writes, notifications) then run asynchronously in the background. Your code does not wait for them. This keeps HTTP latency low; errors in outputs are logged but do not affect the HTTP response.

For all other trigger types (cron, interval, tag_change, manual from the UI) outputs are synchronous — an output error will propagate and be logged.

### Domain Worker Lifecycle
Each domain runs its own isolated Python and TypeScript worker processes. Workers are:
- **Started automatically** when the first process for a domain is created or enabled.
- **Stopped automatically** when the last process for a domain is deleted or all are disabled.
- **Restarted** after package installation (Python `pip install`, TypeScript `npm install`).

Workers communicate with the MACHHUB API via per-domain NATS subjects. Each domain has its own `venv` (Python) and `node_modules` (TypeScript) directory.

---

## Package Management

Each domain has separate package registries for Python and TypeScript.

### Python
Add packages as you would `pip install`:
```json
[
  { "name": "requests", "version": "latest" },
  { "name": "pandas",   "version": "2.1.0" }
]
```
Generates `requirements.txt`, runs `pip install`, restarts Python worker.

On MACHHUB 2 `machhub-sdk` is there already. Its version is chosen on the packages page, and a `machhub-sdk` in your own list wins.

### TypeScript
Add npm packages:
```json
[
  { "name": "lodash",  "version": "latest" },
  { "name": "axios",   "version": "1.6.0" }
]
```
Generates `package.json`, runs `npm install`, restarts TypeScript worker.

New Workspaces on MACHHUB 2 install `@machhub-dev/sdk-ts` 2 (`next` tag, required for `sdk.notifications`, `sdk.alarms`, etc.). Older Workspaces stay on 1.x until upgraded on the packages page.

**Note:** Standard library modules (Node.js built-ins like `fs`, `path`) are always available without adding packages.

---

## Import / Export

Processes can be exported as JSON from the MACHHUB UI (**⋮ menu → Export**) and re-imported by creating a new process via the UI (use the **+** button and paste the JSON).

### Export Format

The exported file contains exactly these fields:

```json
{
  "name": "processName",
  "language": "python",
  "code": "# your code here\n",
  "triggers": [
    {
      "type": "cron",
      "config": { "cron_expression": "0 * * * *" }
    }
  ],
  "inputs": [
    {
      "name": "temperature",
      "type": "tag",
      "config": { "tag": "sensors/room1/temperature" }
    }
  ],
  "outputs": [
    {
      "type": "tag_write",
      "config": { "tag": "alerts/room1/status", "field": "status" }
    }
  ]
}
```

**Notes:**
- `enabled` and `log_enabled` are not exported; new imports default to `enabled: true`, `log_enabled: false`
- `version`, `id`, and `domain_id` are not exported — they are assigned fresh on import
- **Never include `id` when creating a new process** — the backend auto-generates it
- All trigger/input/output config keys use **snake_case** (matching the backend JSON tags)

---

## Real-time Log Streaming

Connect via WebSocket to stream live execution logs:

```typescript
// Stream execution logs for a specific process
const ws = new WebSocket(`ws://${MACHHUB_HOST}/ws/processes/${processId}/logs`);
ws.onmessage = (event) => {
  const log = JSON.parse(event.data);
  // { time, level, execution_id, process_id, process_name, message }
  console.log(`[${log.level}] ${log.message}`);
};

// Stream domain worker logs (Python/TypeScript stdout/stderr)
const workerWs = new WebSocket(
  `ws://${MACHHUB_HOST}/ws/processes/logs/domain/${domainId}/language/python`
);
```

---

## Common Patterns

### Pattern: Data Pipeline (collect → transform → store)
1. Add a **cron trigger** (e.g., every 5 minutes)
2. Add a **SQL input** to fetch the latest raw records
3. Write transformation logic in your code
4. Add a **SQL output** to persist results

### Pattern: Alert on Tag Change
1. Add a **tag_change trigger** on the sensor tag
2. Read the new value from `trigger.data.payload` (Python: `trigger['data']['payload']`)
3. Check it against a threshold
4. Add a **tag_write output** to publish to an alert tag, and/or a **notification output** (`optional: true`, guarded by `field`) to message a channel only when the threshold is crossed

### Pattern: Custom HTTP API Endpoint
1. Add an **HTTP trigger** with a descriptive endpoint slug (e.g., `calculate-kpi`)
2. Access request body fields via `inputs.myField` — they are merged into inputs automatically
3. Perform computation and return result — the response body is your return value

### Pattern: Invoke from Frontend
1. Create a process with no triggers (or any trigger type)
2. Use the [process-execute.service.ts](./templates/process-execute.service.ts) template
3. Call `processService.execute('processName', inputData)` from your component
