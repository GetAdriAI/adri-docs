---
title: Map the org structure
description: Decide where each source org unit goes in the target, approve the mapping, and create the missing org units in S/4HANA.
---

# Map the org structure

Before any record can be loaded, every org unit it refers to (company code, plant, storage location, purchasing organization) needs a home in the target. The **org structure** of a migration says, for each source org unit, what happens to it:

| Treatment | Meaning |
|---|---|
| **Keep** | The unit moves under the same key. |
| **Rename** | The unit moves under a new key. |
| **Merge** | The unit joins another unit in the target. |
| **Split** | The unit's records go to several target units, by a condition. |
| **Not migrated** | The unit does not move, and neither do its records. |

Every org field in every load file reads the **approved** version. Only the migration lead approves it.

You need the org structure extracts of the source and of the target first (see [Extract from the source](./extract-from-the-source.md)).

> In every screenshot, the red box shows where to focus.

## The target design

At the top of **Setup › Org structure**, **Target design** shows the org structure the target system should have at go-live, as a tree. Each unit says whether the target has it (**in target**), whether it still has to be created (**to create**), or whether the target has it somewhere else in the tree (**changed**), and where it comes from in the source: "from ECC NW11 · kept", "merged in", "new: no source unit".

To start a design without the workflow, choose where it starts from:

- **Copy the source structure**: every unit of the migration's scope (Setup › Scope) on the source system, with what it belongs to, each kept under its own code. This is the usual start for a target that holds no data yet.
- **Start blank**.
- **What the target has**: the target system's own units.

Each start posts a new draft version for the lead, like the workflow does. The **Checks** beside the tree say what is wrong in sentences: a unit that belongs to nothing, a code longer than the target allows, company codes that share a controlling area (SAP checks their fiscal years and currencies when the configuration runs). **Creating it** lists what the target still needs, in SAP's order.

When the lead approves a version, the units to create also appear in Master Data's org structure for the target system, marked **planned in a migration**, until **Configure the target** has created them and Adri reads them back.

## Propose the mapping

1. Open **Setup › Org structure** and select **Propose with a workflow**.

   ![Propose the org mapping with a workflow](/img/data-migration/org-structure/1.png)

2. In the first step, say in your own words what should happen. Northwind keeps its company code, its Chicago and Atlanta plants and its purchasing organization, and closes the Dallas factory before go-live:

   > Keep company code NWF1, plants NW10 and NW30 and purchasing organization NW00 under their own codes: they already exist in S/4HANA. The Dallas factory NW20 closes before go-live and its work moves to the Chicago factory, so NW20 merges into NW10.

   ![Your words for the agent](/img/data-migration/org-structure/2.png)

   You can also name an earlier org structure run per source, or add **scope documents** under **Setup › Scope** for the agent to read.

3. Run the steps in turn:
   - **Read the org structures and volumes** reads the extracts of every source and of the target.
   - **Draft the mapping** starts from "keep every unit": a key the target already has is used as it is.
   - **Propose the target design and treatments**: an agent reads your words and the extracts, checks facts in SAP where it needs to, and proposes the treatments. Every treatment's reasons must cite facts that resolve, or it is not taken.

   ![The agent's treatments and its reasons](/img/data-migration/org-structure/3.png)

   Here the agent merges plant NW20 into NW10. It found that NW20 still holds material plant views, valuation records, storage location stock and purchase order items, so the merge must carry them. The storage locations of NW20 follow their plant, and so do its valuation areas where valuation is at plant level: a plant that doesn't migrate takes its valuation area with it.

   - **Run the structural checks** checks the whole mapping: every assignment, every kind, every split, and the units that hold data in scope.
   - **Post the draft for the lead** posts it as a draft version.

## Approve it

The draft appears under **Setup › Org structure › Versions**, with its checks and the **target design**: every unit the target needs, whether the target already has it, and its assignments.

1. Read the treatments and the target design.
2. Select **Approve version 1** (or **Reject**). A newer draft replaces an older one. Approving checks the version again against the current extracts, which can take a few minutes; the page says so while it works, and you can leave it.

A version whose checks fail can't be approved until its errors are fixed. A merge into a unit the target already has needs that unit in the target design: when a purchasing organization merges into the target's `1710`, the design lists `1710` too.

### Change the mapping later

When a later step shows the mapping is wrong, for example Preload Readiness finds that a unit you kept doesn't exist in the target, post a new version and the lead approves it again. Run **Propose with a workflow** with the correction in your words; or, without the agent, an analyst posts the corrected version through the workbench's API. Every org field of every object reads the new approved version at the next build.

![Approve the org structure](/img/data-migration/org-structure/4.png)

![The approved version](/img/data-migration/org-structure/5.png)

## Create the missing units in the target

The approved version may need units the target does not have yet. Here, 38 storage locations of the plants that stay are missing in S/4HANA.

1. Select **Configure the target with a workflow** (Apply Org Configuration).

   ![Configure the target](/img/data-migration/org-structure/6.png)

2. Choose the target system, your SAP connection to it, a modifiable **customizing request**, and the domain whose owner approves the change.

   ![The target, the request and the approver](/img/data-migration/org-structure/7.png)

3. **Read the target and plan the change** reads the target again and plans each unit. Purchasing organizations and storage locations are written through the SAP Enabler, with SAP's own view maintenance; company codes, plants, sales organizations and the rest go to a **configuration workbook** for your functional team. No existing unit is changed or deleted.

   ![The planned change](/img/data-migration/org-structure/8.png)

4. **Post the change for approval**. Nothing is written yet.
5. The approver opens the workbench's **Decisions** tab, reads the brief (every unit, its SAP activity and why) and records the decision.

   ![Approve the configuration change](/img/data-migration/decide/1.png)

6. Back in the workflow, **Read the approval**, then **Apply the approved change**. The workflow checks that the approved change is exactly the planned one (by its SHA-256), writes each unit, records it on your task under the request and reads it back.
7. **Verify against the target's org structure** compares the target with the approved design.

:::tip If the apply stops halfway
If SAP stops answering during the apply, the units already written stay written and recorded on the request. Run the step again: it reads the target first and writes only what is still missing.
:::
