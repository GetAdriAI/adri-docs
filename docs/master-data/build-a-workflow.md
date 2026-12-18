---
title: Build a workflow
description: Build a domain's workflow step by step on the canvas with the + buttons, put a step between two others, and run steps side by side.
---

# Build a workflow

A workflow says who does what, in which order, when someone asks for a change to master data. Each domain has one workflow per request type (create, change, extend, block, delete). This page builds one from an empty canvas with the **+** buttons, then changes it.

> In every screenshot, the red box shows where to focus.

You need the **Master Data Architect** role, and the domain needs a draft version: open the domain and select **Start a new version** (see [Governance](./governance.md)). Nothing you change here applies until the version is approved.

Northwind adds a workflow for **block** requests to its Suppliers domain: the requester says what to block, Purchasing and Finance agree, a steward approves, and the block is posted to SAP.

## 1. Start a workflow

Open the domain's **Workflows** tab. Pick the request type, here **block**, and select **New workflow**.

![Pick the request type and start a workflow](/img/master-data/build-a-workflow/1.png)

The new workflow opens on an empty canvas with one **+** in the middle. Until the workflow has a step, the validation at the top right shows an error. Select the **+** and pick the kind of the first step.

![The + on an empty canvas and the kinds of step](/img/master-data/build-a-workflow/2.png)

The kinds of step are:

- **Contribute**: someone fills in the views the step is given;
- **Contribute + approve**: the same, then someone else approves that part;
- **Approve**: someone approves the whole request;
- **Merge**: the parts become one record, and the rules and SAP's field status are checked;
- **Post to SAP**: the record is written to SAP.

There are also steps the workflow runs itself or hands to others: Check, Decision, Join, Wait, Agent, Notify, Sub-workflow and Adri workflow. [Workflow steps](./workflow-steps.md) says what each does.

## 2. Say who does the step

The new step is selected, and the panel on the right edits it. Northwind names the first step **Requester** and sets **Who fills** to **The requester**.

![The first step and its settings](/img/master-data/build-a-workflow/3.png)

## 3. Add the next steps

Point at a step: a **+** appears below it. Select it and pick a kind to add a step after this one.

![The + below a step](/img/master-data/build-a-workflow/4.png)

Northwind adds **Steward approves** (an Approve step for the master data steward, with **Four eyes** on, so the requester can't approve their own request) after the requester, then **Post to SAP** after that.

![Requester, steward, post](/img/master-data/build-a-workflow/5.png)

## 4. Put a step between two others

Point at the link between two steps: a **+** appears in its middle.

![The + on a link](/img/master-data/build-a-workflow/6.png)

Select it and pick a kind. The new step goes into that link: it comes after the first step, and the second step now waits for it.

![The kinds of step for the link](/img/master-data/build-a-workflow/7.png)

Northwind puts **Purchasing approves**, for the Purchasing role, between the requester and the steward.

![Purchasing approves between the requester and the steward](/img/master-data/build-a-workflow/8.png)

## 5. Run steps side by side

A step can have more than one next step: they start together. Point at the requester and select the **+** below it again. The new step follows the requester and runs alongside Purchasing approves; the requester's other links stay as they are.

Northwind adds **Finance approves**, for the Accounts payable role.

![Finance approves next to Purchasing approves](/img/master-data/build-a-workflow/9.png)

To make the steward wait for Finance as well, drag from the dot at the bottom of **Finance approves** to **Steward approves**. A step with several incoming links starts when all of them are done.

![Both approvals lead to the steward](/img/master-data/build-a-workflow/10.png)

To remove a link, select it and press Delete. To remove a step, select it and select **Delete step**; its links go with it.

## 6. Save and activate

The validation at the top of the canvas says whether the workflow is complete. Select **Save draft**, then **Ask to activate** on the domain. When the version is approved, block requests for this domain follow the new workflow. See [Set up a domain](./set-up-a-domain.md#workflows) for the view grants, which say which views each step may edit, read or not see.
