---
title: Objects and approaches
description: Catalog what the extracts offer into domains and objects, decide how each object migrates, and extract the open items of the objects that move in their open state.
---

# Objects and approaches

An **object** is one thing the migration loads, such as suppliers, customers, materials or open purchase orders. Each object belongs to a **domain**, whose owner approves its rules and mappings. Each object also has an **approach**: how much of it moves.

| Approach | What moves |
|---|---|
| **Full** | every record |
| **Time-based cutoff** | the records active within a window before the key date (for master data: the last activity, from the usage evidence) |
| **Partial** | the open state at a key date (open purchase orders, open invoices, balances) |
| **Not migrated** | nothing; the records stay in the source or are archived |

The open items are extracted only for the objects decided **partial**, so decide the approaches before you extract them.

> In every screenshot, the red box shows where to focus.

## Catalog the objects

1. Open the **Objects** tab. Below the catalog, **Extracted, not cataloged yet** lists every table the extracts delivered that no domain owns yet.
2. Select **Propose with a workflow** (Catalog Domains and Objects).

   ![Propose the catalog with a workflow](/img/data-migration/objects/1.png)

3. **List the candidates** reads the extracts and, for the migration's kind, lists what could be loaded: each object's root table and key, its org tables and dependent tables, and its records.

   ![The candidates](/img/data-migration/objects/2.png)

4. **Propose domains and objects**: an agent places each candidate in a domain and gives its reasons, citing the evidence (the object, its relations in the ABAP Dictionary, the existing domains).

   ![The agent's proposal](/img/data-migration/objects/3.png)

5. **Post the proposals for the lead**. On the **Objects** tab, the lead reads each proposal under **Proposed for the catalog** and selects **Accept**, **Edit and accept** or **Reject**.

   ![Accept a proposed object](/img/data-migration/objects/4.png)

## Decide each object's approach

The same workflow continues:

1. **Propose each object's migration approach** proposes an approach for every cataloged object, from the footprint, the open-items sizing, the project type and the object's target load object. Missing evidence is named.

   ![The proposed approaches](/img/data-migration/objects/5.png)

2. **Post the approaches for the lead**. The lead decides each one in **Decisions**: **Decide as proposed**, **Edit before deciding** or **Reject**.

   ![Decide an approach](/img/data-migration/objects/6.png)

For Northwind, suppliers, customers and materials migrate with a **24-month activity cutoff**. Propose Disposition Rules then turns the window into rules, with the customer's choice of window (see [Decide what moves](./decide-what-moves.md)).

## Extract the open items

Run **Extract Open Items** from **Extracts › Run an extraction**. Once objects are decided **partial**, the objects to read come from the approaches; choosing other ones then needs a reason. Before any object has a decided approach, as here, the step shows **What to extract**: the kinds of open items the program reads, by workstream, with those the migration's domains suggest already ticked. Tick what to read, here **Open purchase orders**, **Open purchase requisitions** and **Supplier, customer and G/L open items and balances**. No reason is needed.

![Name the open-item objects](/img/data-migration/extract-open/1.png)

The kit check, the run and the bring-in work as for every extraction. The open-items programs also read SAP's own reports for the key date (FBL1N, FBL5N, FBL3N) to reconcile the load files with them later, and scan custom code that touches the open-item tables.

![The open-items programs in SAP](/img/data-migration/extract-open/3.png)

![The open items in the workbench](/img/data-migration/extract-open/4.png)

Here: 55 open purchase orders, 12 open purchase requisitions and 1,275 balance and open-item lines. EWM is *not observable* on this system, which is not the same as empty.

Then run Catalog Domains and Objects again: it now offers the open-item objects. Here the agent proposed a new domain, **Purchasing documents**, for open purchase orders and requisitions, and put `RTR_GL` in **Open items**. A new domain needs an owner: give it one under **Setup › People and roles**. The approaches it proposes for them are **Partial: open at 2026-11-30**.

![The open-item objects proposed](/img/data-migration/objects/7.png)

The **Objects** tab now shows every object with its approach and where it stands: extracted, rules, mappings, load file, validated and loaded.

![Every object and its approach](/img/data-migration/objects/8.png)
