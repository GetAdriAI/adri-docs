---
title: Audit trail and export
description: See how often each rule decided, read the audit trail, export it, and know how long it is kept.
---

# Audit trail and export

> In every screenshot, the red box shows where to focus.

## The Activity tab

Go to **Project settings › Agent Actions › Activity** (policy managers).

- **Decisions per rule, last 30 days** counts how often each rule refused, asked, or sent a call for approval. In log-only mode it counts what the rules *would* have done.
- **Audit trail** lists every check, request, decision, run, draft save, activation and enforcement change, emergency window and MCP tool review, with who did it. **Show** narrows it to requests and decisions, policy changes, emergency access or MCP tools.

![Decisions per rule and the audit trail](/img/agent-actions/audit-trail/1.png)

Arguments are never kept in the audit trail. Each entry keeps a fingerprint of the exact call instead, so it still ties to what ran, and for SAP the object it touched (the transport number, for example), so an auditor can match it to SAP's own logs.

## Export

**Export all (JSON Lines)** downloads the whole trail, one event per line. The entries are chained: each carries a fingerprint of the one before. Adri checks the chain as it exports and tells you whether it holds, and an auditor can check the file the same way, to show nothing was edited or removed.

## How long it is kept

- By default **seven years** (2,555 days), set under **More settings › Keep the audit trail (days)**; at least one year. Raising it tightens the policy; lowering it loosens it.
- The audit trail is **kept when a conversation is deleted**.
- For a project that has had an active policy, it is also **kept when the project is deleted**, until the retention period ends. The delete dialog offers the export first.
- A project that never had an active policy (every Personal project, for example) deletes its audit trail with the project.
