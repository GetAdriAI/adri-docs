---
title: Before you start
description: The entitlement, roles, SAP systems and SAP connections the Master Data workbench needs before you set up your first domain.
---

# Before you start

The Master Data workbench reads and writes your SAP systems through the Adri Enabler, as the person who is signed in. Before you set up a domain, five things must be in place:

1. the project has the **Master Data** entitlement;
2. the people who design and look after the data have the right **roles**;
3. the SAP systems are registered in the project's **SAP landscape**;
4. each person who reads or posts data has their own **SAP connection** to those systems;
5. each person has **linked their SAP user**, so the workbench knows what SAP lets them do.

> In every screenshot, the red box shows where to focus.

The example throughout this guide is Northwind Foods, a food manufacturer. Northwind governs its suppliers on an SAP ECC system (ED8, client 800), then brings the same domain to its new SAP S/4HANA system (E81, client 100).

## 1. The Master Data entitlement

Master Data is part of a project's plan. Open **Project settings › Entitlements**: under **Adri features**, **Master Data** shows **Active** when the project has it.

![The Master Data entitlement](/img/master-data/before-you-start/1.png)

Without it, the **Master Data** pages say that Master Data isn't part of the project's plan, with a link to **Entitlements**. A project admin can ask for it there.

## 2. Roles

Two project roles cover master data work. An Admin gives them on **Project settings › Members**: select the shield icon next to a member, tick the roles and select **Save roles**.

![The master data roles](/img/master-data/before-you-start/2.png)

| Role | Lets a person |
|---|---|
| **Master Data Architect** | Design domains: their model, views, rules, workflows, roles and access. Every change goes into a draft version that is approved before it applies. An architect can also do everything a steward does. |
| **Master Data Steward** | Approve changes to domains, return requests whose posting failed, and reject requests. |

Everyone else in the project can ask for records and work on requests without either role. What a person fills in or approves in a request follows the domain's workflow and their own SAP authorizations, not their project role.

In the Northwind example, the admin is an architect and a steward, Lena Lead is a steward, and Milo Member asks for new suppliers.

## 3. Register the SAP systems

Every SAP system the workbench reads from or posts to is registered once for the whole project, with its landscape and the URL of its Adri Enabler. Data migration uses the same registration: if your systems are already there, skip this step. Otherwise, follow [Register the SAP systems](../data-migration/before-you-start.md#2-register-the-sap-systems).

Systems connected by transports share a landscape. Here the ECC system is in `NORTHWIND-ECC` and the S/4HANA system in `NORTHWIND-S4`.

## 4. Connect your own SAP user

The workbench reads SAP and posts records **as you**: your SAP authorizations decide what you may see and change, down to the field groups SAP protects. Each person who reads or posts data adds their own connection, with a stored password so workflows can run in the background. Follow [Connect your own SAP user](../data-migration/before-you-start.md#3-connect-your-own-sap-user).

## 5. Link your SAP user and let Adri read your SAP access

What you may see, ask for and change in a domain follows what SAP grants your own SAP user. The workbench needs to know that once per system.

1. Open **My settings › SAP access**.
2. Next to each system, choose your connection and select **Link my SAP user**. The platform proves the SAP user is yours, then reads its roles and authorizations from SAP. Nothing changes in SAP.
3. When the read is done, the system shows your roles and profiles, and the org units you may work in: company codes, purchasing organizations, plants and so on.

![Admin's SAP access on ED8](/img/master-data/before-you-start/3.png)

Business users without an SAP connection sign in with their SAP user and password on the same page. When someone's SAP roles change, select **Refresh** to read them again.

## Check that everything is in place

Open **Master Data › Home**. Until the first domain exists, **Get started** lists each system with the Enabler and your connection, and whether you may design domains.

![Get started on the Master Data home](/img/master-data/before-you-start/4.png)

When every line shows a tick, [let onboarding read your SAP system](./onboard-from-sap.md), or create a domain with **New domain**: Adri reads it from SAP.
