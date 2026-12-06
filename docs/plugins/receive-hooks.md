---
title: Receive hooks in your service
sidebar_position: 2
---

This page is for developers of the service a [hook](./hooks.md) calls, and of plugins that declare hooks. It covers what Adri sends, how to check that it came from Adri, and how to answer.

## What Adri sends

Adri sends an HTTP `POST` with a JSON body to the hook's URL.

| Header | What it holds |
|---|---|
| `X-Adri-Signature` | `t=<unix time>,k=<key id>,v1=<hex>`: an HMAC-SHA256 of `"<t>." + body` with the hook's secret. During a secret change there is one `v1` per secret. |
| `X-Adri-Hook-Mode` | `async` (told after a change) or `sync` (asked before it) |
| `X-Adri-Hook-Point` | the hook point, such as `personas.update` |
| `X-Adri-Event-Id`, `X-Adri-Delivery-Id` | after a change only: the event, and this delivery of it |

An event can arrive more than once, for example after a retry. Use `X-Adri-Event-Id` to ignore repeats.

### An action

```json
{
  "point": "personas.update",
  "kind": "operation",
  "phase": "after",
  "event_id": "babba0bd-…",
  "project_id": "organization-…",
  "actor": "member-…",
  "resource": {"type": "persona", "id": "571144df-…"},
  "at": "2026-12-06T10:35:44Z",
  "input": {"persona_id": "571144df-…", "spec": {"name": "End user (EU)"}, "version": 3},
  "output": {"id": "571144df-…", "name": "End user (EU)"}
}
```

- `input` is what the person or app sent. `output` is what Adri answered, and only comes after the change.
- A call made before the change has `"phase": "before"` and a `gate_id` instead of an `event_id`.
- `actor` is the member who made the change, `plugin:<installation>` for a plugin, or `system:<kind>` for Adri itself.

### An event

Events carry their details under `data`:

```json
{
  "point": "conversation.created",
  "kind": "domain",
  "phase": "after",
  "resource": {"type": "conversation", "id": "f7164e33-…"},
  "actor": "member-…",
  "data": {
    "conversation_id": "f7164e33-…",
    "display_name": "Plan the Q3 cut-over",
    "workflow_name": "adhoc_agent",
    "user_id": "member-…",
    "handoff_parent": null,
    "forked_from": null
  }
}
```

### What is never sent

- **Secrets.** Passwords, tokens, keys, credentials and cookies arrive as `"[redacted]"`.
- **Large bodies.** A call bigger than 64 KB carries only the fields that say what happened, with `"truncated": true`.

Here, a sample service lists the calls it received. Each signature checked out, and the service refused one change and allowed another:

![A service's list of calls from Adri](/img/plugins/receive-hooks/1.png)

## Check the signature

Check the raw body as received, before you parse the JSON:

```python
import hashlib, hmac, time

def from_adri(secret_text: str, header: str, raw_body: bytes, tolerance: int = 300) -> bool:
    secret = bytes.fromhex(secret_text.removeprefix("whsec_"))
    parts = [p.split("=", 1) for p in header.split(",")]
    t = int(next(v for k, v in parts if k == "t"))
    if abs(time.time() - t) > tolerance:
        return False
    want = hmac.new(secret, f"{t}.".encode() + raw_body, hashlib.sha256).hexdigest()
    return any(hmac.compare_digest(want, v) for k, v in parts if k == "v1")
```

## Answer a call made before a change

Answer `200` with JSON:

```json
{"allow": true, "refs": {"change_ticket": "CHG-101"}}
```

```json
{"allow": false, "reason": "Change freeze: names marked FROZEN can't be changed this week"}
```

- `reason` is shown to the person whose change was stopped, up to 500 characters.
- `refs` is an object of up to 4 KB. Adri keeps it with the changed item, under the hook's name.
- A late answer, a status other than 2xx, or anything that isn't this JSON follows the hook's settings: the change goes ahead or stops.

A call made after a change needs only a `2xx` answer. Anything else counts as a failure, and Adri tries again later.

## Declare hooks in a plugin

A plugin lists its hooks in its manifest. Adri creates them when the plugin is installed, updates them when it is upgraded, pauses them while it is suspended, and removes them when it is uninstalled.

```json
{
  "name": "Audit trail",
  "slug": "audit-trail",
  "surfaces": ["hook.points"],
  "base_url": "https://audit.example.com",
  "scopes": {"installation": ["persona:read"], "user": ["conversation:read"]},
  "hooks": [
    {"name": "audit", "mode": "async", "points": ["personas.*", "conversation.created"],
     "path": "/events"},
    {"name": "guard", "mode": "sync", "points": ["personas.delete"], "path": "/gate",
     "timeout_ms": 3000, "on_timeout": "stop"}
  ]
}
```

- **A plugin can only hook what it asks to read.** A hook on `personas.*` needs `persona:read` among the scopes the plugin asks for, as itself or for users. Otherwise Adri refuses the plugin with `hook_needs_scope`.
- **A plugin is sent only what it may read.** If the installation may not read the changed item, it gets a short event: the hook point, the ids, the actor and the time, with `"thin": true`. Conversations are personal, so a plugin usually gets `conversation.created` this way.
- **Context tokens.** Plugins that use Adri's request JWT (`adri_to_plugin: "jwt"`, the default) also get, for a person's change, a context token naming that person. The plugin can exchange it to read what that person may read.
- **Filters.** `filter` narrows a hook to some events. Each key is a path into the event, and each value what it must equal: `{"resource.id": "571144df-…"}` limits it to one persona.

## The API

Hooks can be managed through the API with an Admin's sign-in:

| Call | What it does |
|---|---|
| `GET /api/plugin-hooks/points` | every hook point (`?kind=operation` or `domain`, `?q=` search words) |
| `GET /api/plugin-hooks/points/{name}` | one hook point, with the shape of what it sends |
| `GET`, `POST /api/plugin-hooks` | the project's hooks; add one (its secret is in the answer, once) |
| `GET`, `PATCH`, `DELETE /api/plugin-hooks/{id}` | one hook |
| `POST /api/plugin-hooks/{id}/rotate-secret` | a new secret; the old one keeps signing for 24 hours |
| `POST /api/plugin-hooks/{id}/test` | send a signed test call |
| `GET /api/plugin-hooks/{id}/deliveries` | what was sent, newest first |
| `POST /api/plugin-hooks/{id}/deliveries/{delivery}/redeliver` | send one again |

When a change goes ahead after a hook was asked first, the API's answer carries what the hooks said in the `X-Adri-Hook-Outcomes` header. When a hook stops a change, the answer is `409` with `{"detail": {"code": "stopped_by_plugin", "message": …}}`.
