---
title: Before you start
description: The roles, SAP systems, SAP connections and computer a migration needs before its first extraction.
---

# Before you start

A migration reads data from a source SAP system and prepares it for a target system. Before you create one, four things must be in place:

1. the people who run it have the right **roles**;
2. the source and target systems are registered in the project's **SAP landscape**;
3. each person who runs extractions has their own **SAP connection** to those systems;
4. the project has a **computer** that does the heavy work.

> In every screenshot, the red box shows where to focus.

The example throughout this guide is Northwind Foods, a food manufacturer. Northwind is moving company code NWF1 from an SAP ECC system (ED8) to a new SAP S/4HANA system (E81).

## 1. Roles

Two project roles cover data migration work. An Admin gives them on **Project settings › Members**.

| Role | Lets a person |
|---|---|
| **Data Migration Lead** | Start migrations. The lead also decides the migration's gates and approves its org structure. |
| **Data Migration** | Assign and remove the migration's computers, and run work on them. |

Inside a migration, the migration's own roles decide who approves what: the **lead**, and per domain an **owner**, **analysts**, the **SI** (delivery partner) and **reviewers**. You give these on the migration's **Setup** page (see [Create a migration](./create-a-migration.md)).

## 2. Register the SAP systems

Every SAP system the migration reads from or loads into is registered once for the whole project, without any user or password.

1. Open **Context Engine › Systems** and select **Add system**.
2. Enter the system's name, SAP system ID, client, product, application server and instance number. Add the **Enabler URL**: extractions run through the Adri Enabler on that system.

   ![Add the legacy ECC system](/img/data-migration/before-you-start/1.png)

3. Give each system a **landscape** and a **role**. Systems connected by transports share a landscape; an unrelated system gets its own. Here the ECC system is in `NORTHWIND-ECC` and the new S/4HANA system in `NORTHWIND-S4`.
4. Select **Add system**. Repeat for the target system.

![Both systems in the project's landscape](/img/data-migration/before-you-start/2.png)

## 3. Connect your own SAP user

Extractions run in SAP **as you**: your SAP authorizations decide what may be read. Each person who runs extractions adds their own connection.

1. Open **My settings › Connections**, and select **ECC** (or **S/4** for an S/4HANA system).
2. Under **From landscape system**, choose the system you registered. Its details are filled in for you.

   ![Choose the landscape system](/img/data-migration/before-you-start/3.png)

3. Select **Next**, enter your SAP user and password, and keep **Save Password** on. Workflows run in the background, so they need the stored credentials.

   ![Your SAP user for the connection](/img/data-migration/before-you-start/4.png)

4. Select **Finish**. Adri checks the logon before it saves the connection.

![Both connections, with stored credentials](/img/data-migration/before-you-start/5.png)

:::caution
A wrong password counts as a failed logon in SAP, and repeated failures lock the user. If a connection fails, check the password before you try again.
:::

## 4. Give the migration a computer

Everything a migration computes runs on a **computer**: a cloud machine with its own disk, assigned to the migration. The workbench never computes rows in your browser or in Adri's servers.

1. Open **Computers**, select **New computer**, give it a name and a size, and create it.
2. In the migration, open **Flows › Compute**, choose the computer and select **Assign**.

   ![Assign a computer to the migration](/img/data-migration/before-you-start/6.png)

The computer stays assigned until a member with the **Data Migration** role removes it. It stops when idle and starts again on its next job.

![The migration's computer](/img/data-migration/before-you-start/7.png)

You can assign the computer only once the migration exists. Create the migration next.
