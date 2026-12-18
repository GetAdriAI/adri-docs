---
title: Master Data
description: Govern SAP master data with the Master Data workbench, from your SAP system's own data to records posted in SAP, across every landscape you run.
---

# Master Data

The **Master Data workbench** governs the master data of your SAP systems: suppliers, customers, materials and the domains you define yourself. People ask for new records and changes, the teams that own each part fill it in, approvers sign off, and the workbench posts the result to SAP and checks it landed.

## What sets it apart

- **No unified data model first.** Other master data tools make you design one data model for every system before you can govern anything. Here you start with the system you have. When a domain needs to cover another landscape (from SAP ECC to S/4HANA, or another S/4HANA release), the workbench works out the differences itself: the fields SAP changed between releases, the codes and org units each side uses, which records are the same in both, and the interfaces that already move data between them. People review what it found and decide what is left.
- **It starts from your SAP system, without an MDM hub.** Onboarding reads your SAP system and drafts domains, rules and roles from your own data. Nothing has to be installed in front of SAP.
- **Governance that works the way SAP does.** A request follows SAP's own views (Basic data, Purchasing, Accounting, Sales…), and each view goes to the team that owns it. What a person may see and change follows their own SAP authorizations, down to the field groups SAP protects. Records are written through SAP's own interfaces, after SAP has checked them in a test run.
- **Agents propose, people decide.** Programs do what can be counted and checked; one agent per workflow proposes what needs judgement, with its reasons. Agents never approve a request or post a record. Four-eyes approval, board, SAP security and policy approvals, and a version for every change to a domain keep the decisions with people. Everything you can do on screen you can also do from the command line, the API or an agent.

## The journey

This guide follows one company: **Northwind Foods** governs its suppliers on its SAP ECC system (ED8), then brings the same domain to its new SAP S/4HANA system (E81).

| Step | Page |
|---|---|
| 1. The entitlement, roles, SAP systems and your SAP connection | [Before you start](./before-you-start.md) |
| 2. Let onboarding read SAP and draft the domains | [Onboard from your SAP system](./onboard-from-sap.md) |
| 3. Shape a domain: model, views, rules, roles, workflows, access | [Set up a domain](./set-up-a-domain.md) |
| 4. Ask for a record, fill in your part, approve, post to SAP | [Requests](./requests.md) |
| 5. Find gaps and duplicates in the records you have | [Data quality and duplicates](./data-quality-and-duplicates.md) |
| 6. Approve changes to domains and set the rules every request follows | [Governance](./governance.md) |
| 7. Bring a domain to another landscape | [Landscapes](./landscapes.md) |
| 8. Keep the workbench in step with SAP | [Keep in sync with SAP](./keep-in-sync.md) |
| 9. Do all of it from the command line | [Use it from the command line](./command-line.md) |

## Where things are

**Master Data** in the sidebar opens the workbench:

| Page | What it holds |
|---|---|
| **Home** | what waits for you, your requests, and the domains |
| **Inbox** | the tasks and approvals assigned to you or your groups |
| **Requests** | every request, with its workflow and where it stands |
| **Records** | the records of each domain, as read from SAP |
| **Data quality** | rule results and duplicate candidates per domain |
| **Domains** | each domain's model, views, rules, roles, workflows, access and landscapes |
| **Workflows** | every domain's data workflows, and the governance workflows with the changes they handled |
| **Settings** | governance: the board, SAP security, policies |
