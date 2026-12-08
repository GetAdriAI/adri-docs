---
title: Policy templates
description: The four templates Adri ships, rule by rule.
---

# Policy templates

Under **Start from a template**, pick one to load it into the draft. Review and adjust it, then [test and activate](./test-and-activate.md) it.

## SAP transport governance

Releases toward production need a Change Approver; releases that skip warnings, locks or ATC are refused; promoting or deleting on production needs two people.

| # | Rule | Outcome |
|---|---|---|
| 1 | Releases that skip warnings, locks or ATC are not allowed | Refuse. Emergency access can't skip it. |
| 2 | Deleting a transport needs a Change Approver | Needs approval: *Change approval* |
| 3 | Creating transports and adding objects to them | Allow |
| 4 | Releasing a request needs a Change Approver unless QA approves imports in TMS | Needs approval: *Change approval* |
| 5 | Releasing someone else's transport needs a Change Approver | Needs approval: *Change approval* |
| 6 | Releases toward production need a Change Approver (system role production, other or unknown) | Needs approval: *Change approval* |
| 7 | Promoting or deleting on production needs two people | Needs approval: *Two-person production change* |
| 8 | Promoting after reading outside content needs a Change Approver | Needs approval: *Change approval*. **Off** until you switch it on. |

Approval flows:

- **Change approval**: one step, any Change Approver; the requester and the custom agent's author excluded; 48 hours to decide, a reminder after 24; a comment needed to deny; expires after 72 hours.
- **Two-person production change**: a Change Approver, then an Admin.

The template also holds new third-party MCP tools for review (see [MCP tool changes](../use/mcp-tool-changes.md)).

A member releasing **their own task**, or a request from a system whose imports QA approves in TMS, matches no approval rule and runs at once.

:::note
SAP's strongest control is still the QA approval when a transport is **imported** into production. Adri's rules govern what agents do before that; they don't replace your import approvals.
:::

## Two people for production changes

Any change, deletion, release or access change on a production system (or one whose role is unknown) needs a Change Approver and then an Admin. Everything else is allowed.

## Read-only agents

Agents may read; every change, deletion, release, access change and outside call is refused. Good for a project where agents should only look.

## Confirm before any change

Reads run; changes, deletions and outside calls ask the requester to confirm in the chat; releases and access changes need a Change Approver.
