---
title: Decide what moves
description: "Turn the extracts into approved decisions: which records migrate (disposition rules), how each field and value maps to S/4HANA (mappings), and how numbers move (number ranges)."
---

# Decide what moves

A load file is built only from **approved** decisions:

| Decision | Says | Proposed by |
|---|---|---|
| **Disposition rules** | which records migrate, and why the others don't | Propose Disposition Rules (the migration time window) |
| **Mappings** | for each field of the target's load template, where its value comes from, and for coded fields which source value becomes which target value | Propose Mappings |
| **Transfer logic** | for open items, what moves and how (open quantity, open amount) | Propose Transfer Logic |
| **Number ranges and key maps** | whether a record keeps its number in the target, gets an offset or a new number | Analyse Number Ranges |

Workflows and agents propose; the domain's **owner** approves. Nobody approves their own proposal: when the person who started the workflow is also an owner, a second owner approves.

This page follows the suppliers of Northwind Foods (object LFA1, domain Vendors).

> In every screenshot, the red box shows where to focus.

## Which records migrate: the time window

Most of a legacy system's suppliers have not been used for years. **Propose Disposition Rules (time window)** measures, for every window from a few quarters to two years, how many suppliers had a posting in it, and what the choice leaves behind.

1. On the **Objects** tab, select **Propose Disposition Rules (time window)** on the object's row.
2. **Select scope**: the domain, the phase and the **reference date** the activity counts back from (the planned cutover).

   ![The domain and the reference date](/img/data-migration/decide-rules/1.png)

3. **Check the inputs**. The method counts activity from the open and cleared items, so the source needs an **Extract for Consolidation** (posting history). If it has none, the step says so. Here the history reaches back to 2025-01-01, so windows up to 7 quarters are within the evidence.

   ![The evidence the method reads](/img/data-migration/decide-rules/2.png)

4. **Run the time window method**. An agent chooses which windows to compare and says why; the method computes, for each window, how many suppliers migrate, how many don't, and the open items and amounts it leaves uncovered.

   ![The windows compared](/img/data-migration/decide-rules/3.png)

5. **Write the decision brief**. The brief states what was observed, the breakpoint where adding a quarter stops adding suppliers, and what the evidence cannot tell.

   ![The decision brief](/img/data-migration/decide-rules/4.png)

6. The domain owner decides in **Decisions**: choose a window, and for each group of open items it leaves behind, whether to close them in the source, migrate those suppliers as an exception, or write them off.

   ![Choose the window](/img/data-migration/decide-rules/5.png)

   Northwind chose **4 quarters**: 55 of 80 suppliers migrate.

7. **Check the decision** in the workflow. The decision created two draft rules ("migrate suppliers active within 4 quarters", "do not migrate suppliers inactive for 4 quarters") and an **action** for each group of open items to close in the source, with its worklist.

   ![The draft rules and the close-in-source actions](/img/data-migration/decide-rules/6.png)

### Approve the rules

Open the domain (**Objects › Vendors**, **Disposition rules** tab), open each draft rule and select **Submit for approval**.

![A draft rule](/img/data-migration/decide-rules/7.png)

Another owner of the domain opens the rule and selects **Approve** (or **Return for revision** or **Reject**).

![Approve the rule](/img/data-migration/decide-rules/8.png)

## How each field maps: mappings

1. On the **Objects** tab, select **Propose Mappings** on the object's row.
2. **Select the objects** and **Profile the source values**: Adri reads every row of the extracts and, from the ABAP Dictionary the bundles carry, finds the coded fields (those with a check table or fixed values), their distinct values, and whether the target's values are known.

   ![The source values profiled](/img/data-migration/decide-mappings/1.png)

3. **Propose the mappings**: an agent matches each field of the target's load template (here the Migration Cockpit's supplier template) to a source field, a default, or "not used", and proposes value maps for coded fields. Each proposal has a confidence and the observations behind it; gaps are flagged.

   ![The proposed mappings](/img/data-migration/decide-mappings/2.png)

4. **Post the drafts to the workbench**. Each target field becomes a draft mapping on the domain's **Mappings** tab.

### Complete the value maps

The agent flags what it cannot know. Here the business partner grouping and the account group had no target values yet, and Northwind's own payment terms and reconciliation account don't exist in S/4HANA. Open each mapping, select **Edit draft**, and give each source value its target value:

| Field | Source values | Target value | Why |
|---|---|---|---|
| Business partner grouping | NWVN, NWOT, NWLG | GPEX | external numbering: suppliers keep their numbers |
| Account group | NWVN, NWOT, NWLG | LIEF | S/4HANA derives it from the grouping |
| Reconciliation account | 0000160000 | 0021100000 | the S/4HANA chart of accounts |
| Payment terms | NW30, NW45, NWA2 | NT30, NT45, 0002 | the standard terms with the same days |

Set each value's status to **Confirmed** and save the draft.

![A value map completed](/img/data-migration/decide-mappings/3.png)

What the build needs from a mapping:

- **Only confirmed values build.** A value left *proposed* refuses its records ("has no confirmed target value"), and so does a source value with two targets.
- **Target values come from the target's own table.** The grouping takes values of TB001, not the account groups of T077K; an industry takes the target's T016 keys. When the agent proposes a value the target doesn't have, the draft keeps the source value without a target and says why. Read the target's table, or extract it, before confirming.
- **The account group follows the grouping.** In S/4HANA the business partner grouping decides the supplier account group (TBC001) and whether the supplier gets the business partner's number. A grouping for records renumbered at the load needs an account group that takes that number.
- **A rule is cases, not words.** A rule mapping gives each record its value from cases checked in order (*where `SPRAS` is filled, take `SPRAS`; where the country is `DE`, `D`*), then an otherwise value. A rule only in words gives no record a value.
- **A blank optional field stays blank.** For a required field, a blank source value needs a decision: add a value-map entry for the blank (for example blank payment terms → `NT30`).

A mapping that can give no record a value can't be submitted or approved: a rule with no cases and no otherwise value, a default without its value, a construct without its template, or a cross-reference without values. The editor says which.

Then submit every draft for approval, and a second owner approves them, as for the rules.

![Approve a mapping](/img/data-migration/decide-mappings/4.png)

## How numbers move: number ranges

Customers and suppliers become **business partners** in S/4HANA, so their numbers share one namespace. Before anything loads, decide for every range whether its records keep their numbers, get an offset, or get new numbers.

1. Run **Extract Number Ranges** for the source and, read as **Target**, for the target system.
2. Open **Conflicts › Number ranges** and select **Analyse with a workflow**.

   ![Analyse the number ranges](/img/data-migration/numranges/3.png)

3. **Analyse the number range layout** projects every source range into the target's namespaces and counts the intervals, overlaps, collisions and ranges nearly full.

   ![The number range layout](/img/data-migration/numranges/4.png)

4. **Check the target accepts the kept numbers** asks the target system whether it would accept each record's number if it were kept. The target answers with its own checks: grouping, then account group or material type, then the number range interval. It checks suppliers, customers and materials of every domain, using the current build or, before one exists, the source extract with the approved mappings. It writes nothing in SAP and uses your own SAP access.

   ![The target's answer for the kept numbers](/img/data-migration/numranges/10.png)

   In the Northwind migration, E81 refused:
   - 2,127 material numbers: the ECC numbers are numeric, and the only external material interval, 02, is alphanumeric (A–ZZZZZZZZ);
   - 4 materials of type ZHHR, which has no external number range;
   - the 55 suppliers, which already existed from an earlier load.

   Customers show **Not checked yet**: their target grouping has no approved mapping, so the target can't be asked.

5. **Propose a strategy per range** asks an agent to propose keep, offset, renumber or merge for each target namespace. It shows what each choice costs (records renumbered, references remapped) and how much room is left. It decides nothing; it writes a brief for the domain owner.

   ![The agent's proposal per range](/img/data-migration/numranges/5.png)

   The agent reads the target's answer. It doesn't propose **keep** for a range the target refuses unless it names the configuration that makes the target accept the numbers. It also says the owner may instead accept the risk at Preload Readiness. In the brief, the keep option for a refused range says so, and the brief adds the target's tables:

   ![The keep option names the refusal](/img/data-migration/numranges/12.png)

   ![The target's answer in the brief](/img/data-migration/numranges/11.png)

6. The owner opens the brief under **Decisions** and picks an option. **Decide each range** preselects the agent's proposal and lets you change it range by range. The whole-layout options keep every source's numbers, or give every record a new number in the target.

   In the Northwind migration the suppliers are numbered NW00001 onwards, an alphanumeric range the target doesn't use for its own business partners. The owner chose **Keep every origin's numbers** for BU_PARTNER and for MATERIALNR.

   :::caution
   Keeping numbers is a promise about the target: its business partner grouping, its supplier or customer account group and their number ranges must accept the kept numbers. In the Northwind mock the target's supplier account group only allowed 351–399, and the load failed on every supplier (see [Load and validate](./load-and-validate.md#when-a-load-fails)). Step 4 now catches this before the decision. When the target refuses a kept range, choosing **keep** creates a configure action, **Make the target accept the kept … numbers**, listing the refusals. Apply it before the load, or accept the risk at Preload Readiness.
   :::

   ![Decide per range](/img/data-migration/numranges/6.png)

7. **Read the decision** lists what the decision created: a **key map draft** per object and source, and **configure actions**. The actions set up the target's number ranges so the kept numbers fit, for example an external interval for the NW suppliers.

   ![What the decision created](/img/data-migration/numranges/7.png)

:::note
The analysis looks at every number range in the source client, not only the records in scope. On a system with years of history it can count tens of thousands of collisions that the migration never loads. Check the collisions against the records your rules select before you accept a renumbering.
:::

### Approve the key map

A key map records, for every source record, the number it will have in the target. Build Load Files refuses an object until its key map is approved.

1. Open the key map draft (under **Decisions**, or from the object's **Key maps** list). With **keep**, the rationale reads *Kept: the target number is the source number*. Select **Submit for approval**.

   ![Submit the key map](/img/data-migration/numranges/8.png)

2. A second owner opens it and selects **Approve**.

   ![Approve the key map](/img/data-migration/numranges/9.png)

When an object's rules, mappings and key map are all approved, its row under **Load files** reads **Ready to build**.
