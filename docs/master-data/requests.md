---
title: Requests
description: Ask for a new SAP record, let each team fill in its part, approve, check against SAP and post.
---

# Requests

A **request** asks for a new record or a change to one. The domain's workflow decides who fills in which part: here, the requester fills in the address, Finance the company code data, Purchasing the purchasing organization data. A steward approves the merged record, SAP checks it in a test run, and the workbench posts it to SAP.

> In every screenshot, the red box shows where to focus.

This page follows Northwind's request for a new spice supplier, **XADRI SPICE TRADERS** in Savannah, from the request to supplier 0000100658 in SAP.

## 1. Ask for a record

1. Open **Master Data** and select **New request**.
2. Choose the **Domain** and the **Request type** (create, change…), and give it a title.
3. Enter the org units the record needs: here, **Company code** 3000 and **Purchasing organization** 3000.
4. Select **Create request**.

![A new supplier request](/img/master-data/requests/1.png)

The request gets a number (SUP-REQ-0001) and opens with its workflow and tasks.

## 2. Fill in your part

The first task is yours as the requester. Only the views your step grants are open for editing; the others are read only.

1. Fill in the **Address** and **Control** views: name, search term, street, city, postal code, country, region, language, and the account group (KRED).
2. Select **Submit request**. Your part is checked against the domain's rules; an error has to be fixed before the request goes on.

![The requester's part](/img/master-data/requests/2.png)

Each person's values are kept with their name: the **Values so far** table shows who entered what.

## 3. Each team fills in its part

The workflow now creates a task for each team and org unit: **Finance · 3000** and **Purchasing · 3000**. They run at the same time. Each person opens their task from **Master Data › Inbox** and fills in only their views.

Finance enters the reconciliation account, planning group, payment terms and payment methods for company code 3000:

![Finance's part for company code 3000](/img/master-data/requests/3.png)

Purchasing enters the order currency, payment terms, Incoterms, GR-based invoice verification and purchasing group for purchasing organization 3000:

![Purchasing's part for purchasing organization 3000](/img/master-data/requests/4.png)

## 4. Approvals

In this workflow, Finance's part is approved by a steward before the parts are merged. The task appears in the steward's inbox:

![Lena Lead's approval task](/img/master-data/requests/5.png)

The steward sees the whole record, with each value's author, and approves or returns the part with a reason.

![Approving Finance's part](/img/master-data/requests/6.png)

When every part is in, the workbench **merges** them into one record and runs the rules again. With **SAP field status** on, it also checks the record against SAP's field status for the account group: a field SAP requires that is empty goes back to whoever fills it. The check reads SAP with the SAP connection of whoever finishes the step before the merge; if they have none, it is left for the simulation and the posting, which check it again with the poster's connection.

Then the steward approves the merged record.

![The merged record, with who entered each value](/img/master-data/requests/7.png)

Nobody approves their own work: the requester and the people who filled in a part don't approve it.

## 5. Check against SAP, then post

The request is now **Ready to post**. Open the **Post to SAP** task.

1. Select **Simulate in SAP**. SAP runs the posting as a test run and rolls it back; the workbench compares SAP's tables before and after to show nothing was saved. Every value is checked against SAP's check tables: country, account group, payment terms, purchasing group, Incoterms, currency, reconciliation account. With SAP field status on, the record is also checked against SAP's field status once more.

   ![SAP's test run](/img/master-data/requests/8.png)

2. Select **Post to SAP**. The record is written through SAP's own interfaces, as the person who posts, with their SAP authorizations.

The request shows **Posted** with the new supplier number, and every step of the workflow is done.

![SUP-REQ-0001 posted as supplier 0000100658](/img/master-data/requests/9.png)

If SAP refuses the record, the request shows SAP's message. A steward returns the part that needs fixing to the person who filled it in, and the request can be posted again.

## Changes

To change a record that exists in SAP, choose the request type **change**. The domain's change workflow (**Change supplier** here) decides who fills in and approves it, and the change is posted the same way.

To add org levels to a record, block it, or flag it for deletion, choose **extend**, **block** or **delete**, or start them from the record's page with **Extend…**, **Block…** and **Flag for deletion…**. See [Block, delete and extend](./workflow-steps.md#block-delete-and-extend).

When a workflow tells you about a request, the message is on **Master data › Home**, under **Messages**.

Next: [Data quality and duplicates](./data-quality-and-duplicates.md).
