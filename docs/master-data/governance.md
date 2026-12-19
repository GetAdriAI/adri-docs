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

**Settings › Org structure** shows each SAP system's org units as a tree, nested the way SAP assigns them: a controlling area holds its company codes, a company code its plants, purchasing and sales organizations, a plant its storage locations. Each row shows the unit's name, its code and its level in words. Other assignments, such as the plants a purchasing organization buys for, show as notes on the row. Adri finds all of this in SAP's own configuration, so it needs no setup, and copies it when a domain's model is read from SAP and at each sync. Select **Read SAP again** to copy it now.

Which units Adri manages is the project's scope. To change it:

1. Tick the units. Ticking a unit offers to include what sits under it; unticking offers to untick it.
2. A unit can't be managed without the unit it belongs to. If you tick a plant whose company code isn't ticked, a note says so and offers to add the company code or untick the plant; you can't ask for the change until it is resolved.
3. Select **Review and ask to change the scope** at the top. The review says the change in sentences, such as "Adds company code Northwind Canada (NW20), with its plant Toronto (NW14)", and what removed units still have (records, open requests). Say why, then select **Ask for approval**. An Admin and a board member approve it, and see the same sentences.

Use the counts per level to show only one level, the search to find a unit by name or code at any level, and **Everything**, **In scope** or **Suggested by SAP** to narrow the tree. When units of one level are already in scope, Adri suggests the units SAP assigns to them, for example the controlling areas of the company codes in scope; **Tick these** chooses them all.

### Before SAP is connected

Clients often approve the connection to SAP late. You can prepare a system's org structure before that:

1. Select **+ Add a system without a connection**, name it, and say whether it is S/4HANA or ECC.
2. Add its units by hand: **Add a unit**, or **+ Add under it** on a row (shown when you point at it). Each field says what SAP expects, such as up to 4 letters or digits for a plant, and a unit is always added under the unit it belongs to.
3. Or select **Download the workbook** and give it to the client's SAP team. It has one sheet per SAP table, with the transaction to use (SE16N) and the columns to copy. When it comes back, select **Bring in a workbook**. Adri shows what it holds and the problems it found, by sheet and row (a plant whose company code isn't in the workbook, a code that is too long, the same code twice). Nothing changes until you select **Bring in**; leave out what you can't fix yet.

Units entered by hand or from a workbook are marked as such, and are *planned* until SAP has them. When the connection arrives, choose the connected system on the prepared system's tab and select **Move and read SAP**. Adri reads SAP, turns the units SAP has into SAP's, and lists every difference for you to decide: a planned unit SAP doesn't have (keep it as planned, or remove it), a different name, or a different place in the tree. Nothing is overwritten until you apply your decisions. **Remove this system** removes a prepared system and everything entered for it.

Units a data migration plans to create in a target system appear there too, marked **planned in a migration**, until they are created and read back.

## Add people from SAP

Under **Add people from SAP**, pick a system and search its SAP roles to see who holds them today. Inviting sends the project's invitation email; each person links their own SAP user when they first sign in (see [Before you start](./before-you-start.md#5-link-your-sap-user-and-let-adri-read-your-sap-access)).

Next: [Landscapes](./landscapes.md).
