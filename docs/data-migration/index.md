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

## Migration walkthrough

### Example Company

Throughout this guide, we’ll follow **Northwind Foods**, a food manufacturer. Northwood is migrating company code NWF1 from its SAP ECC system (ED8) to a new SAP S/4HANA system (E81). This is a new implementation, so Northwind builds the target system from scratch and loads it with data from the source.

### Migration steps

| Step                                                                                                | Page                                                              |
| --------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------- |
| 1. Check that your roles, SAP systems, connections and computing resources are ready for migration  | [Before you start](./before-you-start.md)                         |
| 2. Create a migration project and define the relevant SAP systems, roles, and scope                 | [Create a migration](./create-a-migration.md)                     |
| 3. Extract data from the source and target SAP systems                                              | [Extract from the source](./extract-from-the-source.md)           |
| 4. Map source org units to the target and create any missing ones                                   | [Map the org structure](./org-structure.md)                       |
| 5. Catalog the migration objects, decide how much data to move for each, and extract the open items | [Objects and approaches](./objects-and-approaches.md)             |
| 6. Define which records move and how their fields, values, and numbers are mapped                   | [Decide what moves](./decide-what-moves.md)                       |
| 7. Build the load files and check that they are ready                                               | [Build and check the load files](./build-and-check-load-files.md) |
| 8. Load the data into S/4HANA and verify that it loaded correctly                                   | [Load and validate](./load-and-validate.md)                       |

### Customizations and unique requirements

Your migration may have requirements beyond the standard steps. For example, you may need to migrate custom fields and tables, bring in data from outside SAP, define rules that depend on other objects, or apply project-specific logic. [Customizations and unique requirements](./customizations-and-unique-requirements.md) shows how the workbench handles these scenarios.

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
