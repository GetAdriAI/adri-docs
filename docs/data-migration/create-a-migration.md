---
title: Create a migration
description: Create a migration, then set up its systems, people and scope.
---

# Create a migration

A **migration** is one move of data from one or more source systems to a target system: for example, "Northwind Foods: ECC to S/4HANA". It holds everything the move needs: the systems, the scope, the people and their roles, the extracts, the decisions and the load files.

You need the **Data Migration Lead** role to create one (see [Before you start](./before-you-start.md)).

> In every screenshot, the red box shows where to focus.

## Create it

1. Open **Data Migration Workbench** from the sidebar.
2. Select **Start a new migration project**. Use **Continue an existing migration project** instead when the team has already done part of the work: there you bring in the workbooks, logs and approvals it relies on today.

   ![Start a new migration project](/img/data-migration/create-a-migration/1.png)

3. Fill in the form:
   - **Migration name**: for example `Northwind Foods: ECC to S/4HANA`.
   - **Kind of migration**: this decides which extractions and analyses apply. Northwind replaces its ECC system with a new S/4HANA system, so it is a **System version migration: new implementation**. The other kinds are a system conversion, a carve-out and a consolidation.
   - **Objective**: a sentence on what moves.
   - **First phase name**: for example `Mock 1`. Every job records the phase it ran in, so later rehearsals can be compared with this one.
   - **Domains**: the business areas that move. Select the ones you need, such as **Vendors**, **Customers**, **Materials** and **Open items**. You can add more later.

   ![The new migration form](/img/data-migration/create-a-migration/2.png)

4. Select **Create migration**. The migration opens on **Setup**, which lists what is still missing.

## Set it up

**Setup** has one section for each part of the migration. Work through the list under **Still to set up** until it is empty.

### Systems

Under **Systems**, add each system with its role:

- **Source**: the system the data comes from (the legacy ECC system);
- **Target**: the system the data is loaded into (the new S/4HANA system);
- **Reference**: a system you only compare against.

For each one, choose the **Landscape system** you registered, give it a name and, optionally, a description. Then select **Add system**.

![Add the source system](/img/data-migration/set-up/1.png)

![The source and target systems](/img/data-migration/set-up/2.png)

### People and roles

Under **People and roles**, the creator is already the **Migration lead**. Give every domain an **owner**: the business data owner confirms imported items, approves rules, mappings and exceptions, and signs off gates. Choose the person, the role and the domain, then select **Assign role**.

![Make someone the owner of a domain](/img/data-migration/set-up/3.png)

Nobody approves their own proposal. Proposals come from workflows and agents, and an owner or the lead decides them.

### Scope

Under **Scope**, select **Edit** next to **Organizational scope** and enter the org units that move, one row per org level: here company code `NWF1`, plants `NW10, NW20, NW30` and purchasing organization `NW00`. Every SAP read made for the migration keeps to these org units.

![The org units that move](/img/data-migration/set-up/4.png)

![The saved scope](/img/data-migration/set-up/5.png)

You can also add **scope documents**, such as lists of org units or old-to-new mappings in a spreadsheet. An agent reads them with the source system's org structure and proposes the scope for you to confirm.

### Computer

Assign the migration a computer under **Flows › Compute**, as shown in [Before you start](./before-you-start.md#4-give-the-migration-a-computer).

When nothing is left under **Still to set up**, the migration is ready for its first extraction.
