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

## Navigate the Adri Data Migration Workbench

When you open a migration project in Adri, you land on the **Overview** tab. Use the tabs across the top to manage different parts of your migration.

| Tab            | What you can do                                                                                                                           |
| -------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| **Overview**   | See the overall migration progress, what needs your attention, and how ready each business domain is.                                     |
| **Setup**      | Configure your migration's SAP systems, scope, business domains, people and roles, phases, and the org structure.                         |
| **Extracts**   | Import extraction bundles, upload tables, and review the data collected during each extraction run.                                       |
| **Objects**    | Catalog migration objects, define how much data to migrate for each, and track their progress through each stage.                         |
| **Decisions**  | Review and approve proposed rules, mappings, transfer logic, exceptions, and other items awaiting your decision.                          |
| **Conflicts**  | Investigate and resolve conflicting number ranges, duplicate identities, codes, and record placement across systems.                      |
| **Actions**    | Assign and track tasks that need to be completed outside the workbench, such as cleaning up source data or configuring the target system. |
| **Load files** | Check the order in which objects must be loaded, build and inspect load files, and populate SAP Migration Cockpit templates.              |
| **Flows**      | Define how each target is built, the custom logic, manage computing resources, and configure extraction, loading, and reconciliation.     |
| **Validation** | Investigate discrepancies, and track their resolution.                                                                                    |
| **Readiness**  | Run pre-load and post-load checks, sign off on domain readiness, and compare results across migration phases.                             |
| **Report**     | Review an audit trail of migration decisions, supporting evidence, and exceptions.                                                        |

The workflows a migration runs are not in the sidebar. The **Runs** button in the migration's header shows the latest bundles, builds and workflow runs, and **All workflow runs** lists every workflow run started for the migration, finished or not, even one that stopped before it produced anything. Open a run there to continue it where it stopped. A bundle on **Extracts** also links to the run that brought it in. Workflow runs started without choosing a migration are listed on the Data Migration Workbench page, below the migrations.
