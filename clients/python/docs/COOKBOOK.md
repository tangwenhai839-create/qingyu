# qingyu-client cookbook

Recipes for reading recorded evidence through `qingyu-client` without reading Gateway source. Every page below is
`evidence-query-v1`: `meaning` is `gateway_recorded_historical_evidence` and `consistency` is
`bounded_high_water_enumeration_v1`, so a walk shows what the Gateway had committed when each page was read. The
Gateway sends every evidence response with `Cache-Control: private, no-store`: pages are personal and non-cacheable,
so do not persist them or replay them from a cache.

## Install and configure

Python 3.12, from a checkout of this repository (see the [README](../README.md) for details):

```bash
cd clients/python
pip install -e ../../contracts -e .
```

`qingyu-contracts` is the local package in [`contracts/`](../../../contracts); install it first. Configure two values:

```python
BASE_URL = "https://gateway.example.invalid"  # your Gateway origin, e.g. http://127.0.0.1:8000
READ_TOKEN = "<your evidence read token>"  # the raw EVIDENCE_READ_API_TOKEN value
```

`base_url` is the Gateway origin, not the `/api/v1/evidence` prefix. The read token is sent as a Bearer credential on
every request. Token roles, at a high level: the read token (`EVIDENCE_READ_API_TOKEN`) may only read — it works on
the `/api/v1/evidence/...` routes and is rejected by import routes; the operator token (`API_TOKEN`) is also accepted
on evidence routes. This client has no way to send an ingest token.

## Page a view yourself

The single-page methods return one page each: `conversation_observations(...)`, `nodes(...)`, and
`attachment_observations(...)`. Every page carries `items` and `next_cursor`. Pass `next_cursor` back as `cursor`
with the same filters to get the next page; a JSON null `next_cursor` is the only end-of-walk marker — an empty page
does not end it. A cursor is opaque and signed: send it back unchanged, never decode or construct one.

```python
from qingyu_client import QingyuClient

with QingyuClient(BASE_URL, READ_TOKEN) as client:
    page = client.conversation_observations(limit=50)
    while True:
        for observation in page.items:
            print(observation.conversation_observation_id, observation.observed_title)
        if page.next_cursor is None:
            break
        page = client.conversation_observations(limit=50, cursor=page.next_cursor)
```

## List every conversation observation

`iter_conversation_observations` follows `next_cursor` for you until it is null. Filters
(`source_account_id`, `conversation_id`) are re-sent on every page, so the walk stays scoped:

```python
import uuid

with QingyuClient(BASE_URL, READ_TOKEN) as client:
    account = uuid.UUID("<source account id>")  # from an observation you already read
    for observation in client.iter_conversation_observations(limit=50, source_account_id=account):
        print(observation.observed_at, observation.source_platform, observation.observed_title)
```

## Read one conversation: nodes and attachment observations

`iter_nodes` walks a conversation observation's nodes in observation order. Each node carries an optional `message`
(`message_presence` is `"absent"`, `"null"`, or `"object"`), and a message lists its `attachments` with an
`attachment_id`. `iter_attachment_observations` pages the recorded attempts for one attachment; it takes both the
conversation observation id and that attachment id:

```python
with QingyuClient(BASE_URL, READ_TOKEN) as client:
    observation_id = uuid.UUID("<conversation observation id>")
    for node in client.iter_nodes(observation_id, limit=100):
        message = node.message
        print(node.observation_order, node.message_presence)
        if message is None:
            continue
        print(" ", message.role, (message.content_text or "")[:60])
        for attachment in message.attachments:
            for attempt in client.iter_attachment_observations(observation_id, attachment.attachment_id):
                print("  ", attachment.filename, attempt.attempt_number, attempt.availability)
```

Defaults match the Gateway: 50 for conversation observations, 100 for nodes and attachment observations.

## Keyword search

`POST /api/v1/evidence/search` (field `q`, response contract `evidence-search-v1`) is **not wrapped** by this client:
it only wraps the GET `evidence-query-v1` routes. Until a `search` method exists here (tracked in
[#52](https://github.com/tangwenhai839-create/qingyu/issues/52)), call it with plain `httpx` and the same read token. The body is `{q, source_platform?, source_account_id?, conversation_id?, from?, to?, limit?,
cursor?}` (`limit` is 1-50, default 20); the response repeats `next_cursor`, and the same opaque-cursor rule applies.

```python
import httpx

response = httpx.post(
    f"{BASE_URL}/api/v1/evidence/search",
    headers={"Authorization": f"Bearer {READ_TOKEN}"},
    json={"q": "<keyword>", "limit": 20},
)
response.raise_for_status()
page = response.json()
while page["next_cursor"] is not None:
    response = httpx.post(
        f"{BASE_URL}/api/v1/evidence/search",
        headers={"Authorization": f"Bearer {READ_TOKEN}"},
        json={"q": "<keyword>", "limit": 20, "cursor": page["next_cursor"]},
    )
    response.raise_for_status()
    page = response.json()
for hit in page["items"]:
    print(hit["conversation_observation_id"], hit["snippet"], hit["score"])
```

Search is read-only: the query is not written and is not logged. The [MCP client](../../mcp/README.md) wraps this
endpoint as a tool for agent hosts.

## Non-goals

This client is read-only. It has no write or ingest method, and adding one is not planned — ingest goes through the
Gateway import API. Agent hosts that want tools (search, read, ingest) use the separate
[MCP client](../../mcp/README.md), which is a different process speaking JSON-RPC, not a library.
