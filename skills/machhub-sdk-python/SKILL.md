---
name: machhub-sdk-python
description: Use MACHHUB from Python with the `machhub-sdk` package (`from machhub import SDK, AsyncSDK`) - scripts, notebooks, services and the ready-made `sdk` inside a Python Process. Use when writing Python that reads or writes MACHHUB collections, tags, historian data, processes, alarms, notifications, Knowledge or Data Bridges, when a Python Process needs `sdk`, or when translating `@machhub-dev/sdk-ts` code to Python.
license: MPL-2.0
metadata:
  related_skills: "machhub-sdk-processes, machhub-sdk-collections, machhub-sdk-realtime, machhub-sdk-advanced, machhub-sdk-authentication"
---

# MACHHUB Python SDK

The Python version of `@machhub-dev/sdk-ts`. The package is `machhub-sdk`, the import is `machhub`, and it needs Python 3.10 or later.

## Pick the setup first

| Where the code runs | Use | Awaits |
|---|---|---|
| A MACHHUB Python Process | The `sdk` that is already there. Never import, configure or close one | Yes |
| A script, notebook or Flask app | `SDK` | No |
| FastAPI or other asyncio code | `AsyncSDK` | Yes |
| A web page | Not Python: `@machhub-dev/sdk-ts` (`machhub-sdk-initialization`) | |

MACHHUB does not host Python apps yet. A Python service runs on its own and connects with an API key.

---

## In a Python Process (MACHHUB 2)

`sdk` is a signed-in `AsyncSDK` for the Process's Workspace. You write the function body only, and **`await` every call that reaches the server**:

```python
rows = await sdk.collection("orders").filter("status", "=", "open").get_all()
sdk.log.info("open orders", len(rows))
return {"open": len(rows)}
```

- `sdk.log` and `sdk.env` are not awaited. `sdk.log.info/debug/warn/error` writes to this Process's own log, when logging is on for it. `print` goes to the log all the Workspace's Python Processes share.
- `sdk.env.get("ERP_URL", "http://...")` and `sdk.env.require("ERP_KEY")` read the variables set under Processes > Environment.
- `sdk.initialize` and `sdk.close` raise: MACHHUB opens and closes the SDK.
- When the Process runs as a person (an app's AI tool, or `machhub_processes_run`), the calls have that person's rights and **`sdk.tag` raises**. Read with a `tag` input and write with a `tag_write` output there.
- Blocking work holds up the Workspace's other Python Processes. Move it to a thread: `await asyncio.to_thread(slow, arg)`. In a `threading.Thread` or executor you start yourself, `sdk` raises.
- A Process that calls itself through `sdk.processes.execute` waits forever: the runs of one Process take turns.
- "The MACHHUB SDK is not installed for Python Processes": the device could not download it. Connect it to the internet and restart the Python worker.

Triggers, inputs, outputs and packages are in `machhub-sdk-processes`.

---

## In your own Python

```bash
pip install --pre machhub-sdk
```

`--pre` is needed while only betas are published.

```python
import os
from machhub import SDK, SDKConfig

config = SDKConfig(
    application_id="plant",  # the Workspace's id; workspace_id means the same
    http_url="https://machhub.example.com",
    mqtt_url="wss://machhub.example.com/mqtt",
    developer_key=os.environ["MACHHUB_API_KEY"],  # Account > API Keys
)

with SDK(config) as sdk:
    for order in sdk.collection("orders").limit(100).get_all():
        print(order["id"])
```

```python
from machhub import AsyncSDK

async with AsyncSDK(config) as sdk:
    total = await sdk.collection("orders").count()
```

- The defaults are `http://localhost:6188` and `ws://localhost:180`. `MACHHUB_HTTP_URL` and `MACHHUB_MQTT_URL` in the environment replace them.
- `mqtt_url` is **not** worked out from `http_url`. Set both for a remote MACHHUB.
- Without a `with` block, call `sdk.close()` at the end: it also waits for published tags to be sent.
- Keep the key in the environment or a secret store, never in the code.
- One SDK object holds one signed-in person. A server that signs people in with `sdk.auth.login` makes one for each.

To use the Designer's connection instead of a key, set `application_id` and `http_url="http://localhost:61888"`, and leave `developer_key` out. Tags do not work through it.

---

## The calls

Shown without `await`. Add it in a Process and with `AsyncSDK`.

### Collections

```python
recent = (
    sdk.collection("orders")
    .filter("qty", ">", 10)
    .sort("created_dt", "desc")
    .limit(20)
    .expand("customer")
    .get_all(fields=["sku", "qty", "customer"])
)
first = sdk.collection("orders").filter("sku", "=", "A-1").first()  # None when there is none
total = sdk.collection("orders").filter("status", "=", "open").count()

made = sdk.collection("orders").create({"sku": "A-1", "qty": 5})
sdk.collection("orders").update(made["id"], {"qty": 6})  # only the changed fields
sdk.collection("orders").delete(made["id"])
```

- Records are dicts with the server's own field names. Pass `record["id"]` back as it came, never rebuild it. `record_id_to_string(value)` gives the `"table:id"` text.
- `filter`, `sort`, `limit`, `offset` and `expand` change the object. Start each query from a new `sdk.collection(...)`.
- `or_filter`, `filter_in_array` and `or_filter_in_array` work as in `machhub-sdk-collections`, which also lists the operators.
- To read everything, page with `limit` and `offset` until a page is shorter than the limit.
- A file field takes `File.from_path("a1.pdf")` (`from machhub import File`). `get_file(name, field, record_id)` answers bytes.
- MACHHUB 2: `views()`, `create_view(kind, name)`, `history(record_id)`, and `.auth` for the collection's own app users.

### Tags

```python
def on_speed(value, topic, meta):
    if meta.quality == "bad":
        return
    print(topic, value)

sdk.tag.subscribe("Plant/Pump101/Speed", on_speed)  # + and # work
sdk.tag.publish("Plant/Pump101/Setpoint", 42)  # retained unless retain=False
sdk.tag.unsubscribe("Plant/Pump101/Speed")
```

- A script that only subscribes must stay alive: hold the main thread, for example with `threading.Event().wait()`.
- `SDK` calls back on its own thread, one at a time. With `AsyncSDK` the callback may be `async def`.
- `publish` raises nothing when MACHHUB refuses the value. The reason goes to the `machhub` logger.
- Publishing to a tag a device driver owns **writes to the machine**. Confirm with the person first.
- Do not subscribe inside a Process. Use a `tag_change` trigger.

### Historian

```python
from datetime import datetime, timezone

sdk.historian.get_last_n_values("Plant/Pump101/Speed", 10)  # newest first, 100 at most
sdk.historian.get_historical_data("Plant/Pump101/Speed", datetime.now(timezone.utc), "6h")
csv = sdk.historian.get_historical_data_as_csv(topics, start, end, sample_rate="5_minute", aggregation="mean")
```

Each value is `{"timestamp": ..., "value": ...}`. With a range, the start time is ignored and the window ends now. Ranges, buckets and why to avoid `query`: `machhub-sdk-advanced`.

### The rest

```python
sdk.processes.execute("daily-report", {"line": "L3"})
sdk.bridge("databridges:erp").rows("SELECT sku, qty FROM stock WHERE qty < ?", [10])

# MACHHUB 2
sdk.knowledge.search("pump pressure limit", k=5)["hits"]
sdk.workspace.items(type="collection", query="order", limit=20)
sdk.alarms.live(active_only=True)["alarms"]
sdk.alarms.ack("alarm_rules:pump_101_trip", "Checked on site")
sdk.notifications.send("Ops Email", "Line 1 stopped", subject="Alert", recipients=["ops@example.com"], async_send=True)
sdk.notifications.channels()  # also recipients(), templates(), deliveries(statuses=["failed"], limit=20)
sdk.server.has("...")  # whether this server offers a capability
```

---

## Errors

Every failed call raises a `MachhubError`. `status` is the HTTP status, or `None` when no answer came.

```python
from machhub import CollectionError

try:
    sdk.collection("orders").create(data)
except CollectionError as err:
    if err.status == 403:
        ...
```

`InvalidResponseError` means the answer was not JSON, usually an older MACHHUB without that route. An argument that cannot work raises `ValueError` or `TypeError` before anything is sent.

---

## From TypeScript to Python

Methods become snake_case and option objects become keyword arguments: `getAll({ fields })` is `get_all(fields=...)`.

| TypeScript | Python |
|---|---|
| `await sdk.Initialize(config)`, `sdk.Close()` | `with SDK(config) as sdk:` |
| `{ httpUrl, mqttUrl }` | `SDKConfig(http_url=, mqtt_url=)` |
| `null` from `first()` | `None` |
| `alarms.subscribe(cb, { intervalMs: 2000 })` | `alarms.subscribe(cb, interval=2.0)`, in seconds |
| `notifications.send({ channel, body, async: true })` | `notifications.send(channel, body, async_send=True)` |
| `sdk.aiClients` | `sdk.ai_clients` |
| `Blob`, `Date` | `bytes`, `datetime` |
| `Initialize` answers `false` | raises `ValueError` |

The full table is `PARITY.md` in the SDK's repository.
