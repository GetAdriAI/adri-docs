---
title: Data Migration
description: Move master data and open items from a legacy SAP system to S/4HANA with the Data Migration Workbench, from the first extraction to records loaded and checked in the target.
---

# Data Migration

The **Data Migration Workbench** takes a migration from the source system's real data to records loaded and checked in the target. It keeps everything the move depends on in one place: the extracts, the decisions people made, the load files and the evidence that the load is right.

Here’s how the workbench works:

- **Programs read, agents propose, people decide.** Extraction programs read data from SAP. Workflows use programs and agents to propose org mappings, rules, value mappings, and number ranges. Each proposal becomes part of the migration only after its owner or the migration lead approves it.
- **You can trace what moved and why.** Each record can be traced back to its source data and the approved rules and mappings that determined how it was handled.
- **Approved decisions carry forward to each new run.** When you extract fresh data for the next rehearsal, the workbench automatically applies your approved decisions. You can also compare the new run with the earlier ones.

## The journey

This guide follows one migration end to end: **Northwind Foods**, a food manufacturer, moves company code NWF1 from its SAP ECC system (ED8) to a new SAP S/4HANA system (E81). It is a new implementation: the target is built fresh and loaded from the source.

| Step                                                                          | Page                                                              |
| ----------------------------------------------------------------------------- | ----------------------------------------------------------------- |
| 1. Roles, SAP systems, your SAP connections and a computer                    | [Before you start](./before-you-start.md)                         |
| 2. Create the migration, its systems, people and scope                        | [Create a migration](./create-a-migration.md)                     |
| 3. Read the source (and the target) with extraction programs                  | [Extract from the source](./extract-from-the-source.md)           |
| 4. Decide where each org unit goes, and create the missing ones in the target | [Map the org structure](./org-structure.md)                       |
| 5. Catalog the objects, decide each one's approach, extract the open items    | [Objects and approaches](./objects-and-approaches.md)             |
| 6. Decide what moves and how: rules, mappings, transfer logic, number ranges  | [Decide what moves](./decide-what-moves.md)                       |
| 7. Build the load files and check they are ready                              | [Build and check the load files](./build-and-check-load-files.md) |
| 8. Load into S/4HANA and validate the load                                    | [Load and validate](./load-and-validate.md)                       |

Every migration also brings requirements no standard path foresees: custom fields and tables, data outside SAP, rules that depend on other objects, decisions the business hasn't made, a second source, project-specific logic. [Customizations and unique requirements](./customizations-and-unique-requirements.md) shows how the workbench handles them, through one migration with many of them.

## Where things are

A migration opens on its **Overview**. The tabs across the top follow the journey:

| Tab            | What it holds                                                                 |
| -------------- | ----------------------------------------------------------------------------- |
| **Setup**      | systems, scope, domains, people and roles, phases, the org structure          |
| **Extracts**   | every extraction bundle and uploaded table, run by run                        |
| **Objects**    | everything that is loaded, with its approach and where it stands              |
| **Decisions**  | everything waiting on a person: approvals, decision briefs, exceptions, gates |
| **Conflicts**  | number range and duplicate conflicts between sources and the target           |
| **Actions**    | follow-up work, each with an owner and a due date                             |
| **Load files** | the built files, per object                                                   |
| **Flows**      | how each target is built, the migration's computers, the load side            |
| **Validation** | checks of datasets against what was expected, and the discrepancies           |
| **Readiness**  | the gates before and after the load                                           |
| **Report**     | the migration's state for the people who follow it                            |
