---
title: Build and check the load files
description: Build each object's load files from its current extracts and approved decisions, in the load order, and read what moves, what is excluded and what could not be built.
---

# Build and check the load files

A load file holds the records of one object as the target will receive them. Each one is built from the object's **current extracts** and its **approved decisions**: the disposition rules pick the records, the mappings fill the target fields and the key map gives each record its target number. The workbench builds; it doesn't post anything to SAP.

> In every screenshot, the red box shows where to focus.

## See what is ready

Open the migration's **Load files** tab. Objects are listed in the **load order**, which the workbench derives from the references in their mappings: an open item waits for its supplier, a purchase order for its material.

Each object shows its status. A **Blocked** object lists exactly what it is missing, for example *No approved key map for KNA1 from ed8-800* or *No current extract of EKPO for this object*. Fix those on the earlier pages and the object turns **Ready to build**.

![The load order and each object's status](/img/data-migration/build/1.png)

In the Northwind migration the suppliers (LFA1) have approved rules, mappings and a key map, so LFA1 is ready.

## Build with a workflow

Select **Build with a workflow**. The workflow runs **Dm Build Load Files**:

1. **Choose the objects.** Enter the objects' keys (here `LFA1`). Leave the sources empty to build from every source. Tick **Build again** only to rebuild files that are already current; the same inputs give the same digest.

   ![Choose the objects](/img/data-migration/build/2.png)

2. **Readiness and load order** reads the load plan for the chosen objects: their order, the references between them, and for each one whether it will build, is blocked or is already current.

   ![Readiness and load order](/img/data-migration/build/3.png)

3. **Build in order** builds each object in the load order, one at a time, and waits for each build to finish. Each build records the expected population, the files, the key index and any discrepancies.

   ![Build in order](/img/data-migration/build/4.png)

4. **Review the builds** reads each build: per source, how many records there are, how many are expected to move, how many are excluded, undecided or inconclusive, and which files were written. With **Ask the agent to explain the main causes** ticked, an agent explains why records weren't built and which decision would fix each cause.

   ![Review the builds](/img/data-migration/build/5.png)

   The causes you'll meet most often, and where each is fixed:

   | Cause | What it means | Fix |
   |---|---|---|
   | *X has no target value* | a source value the value map doesn't cover | add the value to the mapping, with its target |
   | *X has no confirmed target value* | the value map has it, but not confirmed (or with two targets) | confirm one target in the mapping |
   | *No rule case applies* | a rule mapping whose cases don't cover the record | add a case or an otherwise value |
   | *merges into … which is not in the extract* | a duplicate whose surviving record the rules cut | decide the survivor again, or keep the survivor with an exception |
   | waiting for numbers | a record the target numbers at the load | nothing: Postload Validation reads its number back |

   A blank in an optional field isn't a cause: it stays blank.

## Read the result

For the Northwind suppliers the build reads:

| | Records |
|---|---|
| Suppliers in the source extract | 67 |
| Built, expected to move | 55 |
| Excluded by a rule | 1 |
| Not built: no rule decides them | 11 |

For the 11 undecided suppliers the evidence fits none of the approved rules (*insufficient evidence: no rule decides it*), so nothing says whether they move. They are not silently dropped: they stay **undecided** until somebody adds or changes a rule (see [Decide what moves](./decide-what-moves.md)), and the next build picks them up.

The build writes one file per target table, with one row per record, plus two files the workbench keeps for itself:

| File | Holds |
|---|---|
| `BUT000.csv`, `LFA1.csv`, `ADRC.csv` | one row per supplier: the business partner, the supplier's general data, its address |
| `LFB1.csv` | one row per supplier and company code |
| `LFM1.csv` | one row per supplier and purchasing organization |
| `population.csv` | every source record and what happened to it (built, excluded, undecided) |
| `keys.csv` | every source key and the target key it loads under |

Every row carries `SOURCE`, `SOURCE_KEY` and `TARGET_KEY`, then the target fields as `TABLE-FIELD` (for example `LFB1-AKONT`). Download the files from the object's row under **Load files**.

## When the inputs change

A build is tied to the extracts and decision versions it read. When a new extraction arrives or a decision changes, the object's files show **Out of date**, and the next **Build with a workflow** rebuilds them. A file built from the same inputs keeps the same digest, so an unchanged object isn't rebuilt.

Next: [Load and validate](./load-and-validate.md).
