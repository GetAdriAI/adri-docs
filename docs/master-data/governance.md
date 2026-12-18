---
title: Governance
description: Version every change to a domain, decide who approves it, and add required approvals to the requests that match a policy.
---

# Governance

Two kinds of decisions keep master data under control: changes to a **domain** (its model, rules, workflows, roles and access) and the **requests** that change records. The workbench keeps both with people: every change to a domain is a version that someone else approves, and policies add required approvals to the requests that match them.

> In every screenshot, the red box shows where to focus.

## Domain versions

A domain is never changed in place. Select **Start a new version** on an active domain, make your changes, and select **Ask to activate**. The draft version is checked, then goes to its approvers; the author never approves their own change. Until it is approved, the active version stays in force.

To drop a draft you no longer want, select **Discard draft**. The draft and all its changes are deleted; if it was waiting for approval, its request for approval is withdrawn. The active version is not touched. A domain's first version can't be discarded, because there is no earlier version to go back to.

The domain's **History** tab lists each governance change with who asked, its status and when; select one to see what the version holds and who approved it. See [Set up a domain](./set-up-a-domain.md#activate-the-domain) for an approval step by step.

## Governance workflows

**Master Data › Workflows** lists the data workflows of every domain and the **governance workflows**: who approves which change to the setup. **Activate a domain version** goes to the domain owner, then a steward, never the author. The changes each workflow has handled are listed under it.

![Governance workflows and the changes they handled](/img/master-data/governance/2.png)

## Who approves what

**Master Data › Settings › Governance** decides who takes part:

| Group | Approves |
|---|---|
| **Governance board** | every domain version, with a quorum (how many of them must approve) |
| **SAP security** | changes to a domain's access mapping: which SAP authorizations give access to which views |
| **Steward lead** | changes to matching rules, which decide what counts as a duplicate |

## Policies

A **policy** adds a required approval to every data workflow that matches it, before the record is posted. Give it a name, the request types and domains it applies to, and its approvers. A request keeps the policies that applied when it started.

Northwind sets up a board of the admin and Lena Lead with a quorum of one, makes Lena Lead SAP security and steward lead, and adds a policy: every change to a supplier gets a second look from the steward.

![Northwind's governance](/img/master-data/governance/1.png)

Governance settings are themselves governed. Write why you are changing them, and select **Ask to change**: another project Admin approves the change before it applies. If you are the only Admin, the workbench says so, and nothing changes until there is a second one.

## Org structure

**Settings › Org structure** lists SAP's org units per system and org level: company codes, controlling areas, plants, purchasing and sales organizations, and so on. Adri copies them when a domain's model is read from SAP and at each sync. Which units Adri manages is the project's scope; changing it is a governance change that an Admin and a board member approve.

Adri also copies how SAP assigns the levels to each other: which company codes a controlling area covers, which plants a purchasing organization buys for, which plants a sales organization and distribution channel deliver from. It finds these assignments in SAP's own configuration, so they need no setup. The **Assigned to** column shows them for each unit. A level that a domain doesn't use itself but that its levels are assigned to, such as the company codes of a cost center domain's controlling areas, is copied too.

When units of one level are already in scope, the other levels show only the units SAP assigns to them, for example the controlling areas of the company codes in scope. Clear **Show only these** to see every unit, or select **Tick these** to choose all of the suggested units at once, then **Ask to change the scope**.

## Add people from SAP

Under **Add people from SAP**, pick a system and search its SAP roles to see who holds them today. Inviting sends the project's invitation email; each person links their own SAP user when they first sign in (see [Before you start](./before-you-start.md#5-link-your-sap-user-and-let-adri-read-your-sap-access)).

Next: [Landscapes](./landscapes.md).
