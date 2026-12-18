---
title: Workflow steps
description: Every kind of step a master data workflow can have — decisions, joins, checks, waits, agents, notifications, sub-workflows and Adri workflows — and how a request moves through them.
---

# Workflow steps

[Build a workflow](./build-a-workflow.md) shows how to put steps on the canvas. This page says what each kind of step does, and how a request moves from one step to the next.

> In every screenshot, the red box shows where to focus.

## How a request moves on

A step starts when the steps before it are done. A step can be **skipped** instead: it is on a path a Decision didn't take, its condition doesn't hold, or a join no longer needs it. A skipped step counts as finished, so the steps after it can still run; a step whose every incoming path was skipped is skipped too.

A request is finished when every step is done or skipped. It is **Posted** when it posted to SAP, and **Completed** when the path it took had nothing to post.

Every step after the first can have a condition under **Runs only if**: an expression on the record's fields by their SAP names, such as `LAND1 == 'DE'`. When it doesn't hold as the step would start, the step is skipped. Conditions use `==`, `!=`, `<`, `>`, `in`, `and`, `or`, `not`, `len()` and text methods such as `startswith()`; a field compared with a number is read as a number (`KLIMK > 100000`). Each org level of the request is a list of its values, so `'3000' in company_code` asks whether the request covers company code 3000. `request_type` names the request type.

## People's steps

| Step | What it does |
|---|---|
| **Contribute** | Someone fills in the views the step may edit, once or once per org level in the request. |
| **Contribute + approve** | The same, then someone else approves that part. |
| **Approve** | Someone approves the whole request, or returns it. With **Four eyes**, it can't be the requester or someone who filled it in. |
| **Merge** | The contributions become one record; the domain's rules and SAP's field status are checked, and problems go back to whoever filled the field. |
| **Post to SAP** | Someone simulates, then posts the record to SAP. The steps after it run once it has posted. |

## Decision

A Decision takes one of its paths and skips the others. Link it to the steps it chooses between; each link is a path. Select the Decision to name each path and give it a condition. The first path whose condition holds is taken; the path with no condition is taken otherwise. The canvas shows each path's name on its link.

Northwind's **Block supplier** workflow asks a steward to approve a block for the whole supplier, but posts a block for some company codes straight away. The **Scope** decision takes **Everywhere** when the request names no company code (`len(company_code) == 0`), and **Some company codes** otherwise.

![A decision with two paths](/img/master-data/workflow-steps/1.png)

## Joins

A step with several incoming links waits for them as its **Starts when** setting says:

- **every incoming step is done or skipped** (the default): it goes on once nothing it waits for is still open;
- **any one incoming step is done**: the first one finished is enough;
- **2 of the 3 incoming steps are done** (and so on): that many are enough.

With any one or a number, the steps still open on the other incoming paths are skipped as soon as the step starts: an approval nobody needs any more leaves people's inboxes. A **Join** step does nothing else; use it to bring paths together before several steps, or to make the waiting visible on the canvas.

In the Block supplier workflow, **Post to SAP** comes after both the decision and the steward. Whichever path the decision took, the other one is skipped, so posting waits for every incoming step to be done or skipped.

![A step waiting for its incoming paths](/img/master-data/workflow-steps/2.png)

## Check

A Check runs checks on the record as it stands: the domain's rules, its code rules, the duplicate check (on create requests), whether coded values exist in SAP, and SAP's own test run of the posting. Choose which under **Checks**. If SAP can't be reached, the check says the record wasn't checked there.

When a check finds errors, the step does what **When it finds errors** says:

- **someone reviews the findings**: the people under **Who reviews** get a task. They select **Go on** to continue anyway, or return the request to the requester with a reason;
- **return the request to the requester**: the requester's step opens again with the findings; the check runs again once they resubmit;
- **go on, keeping the findings**: the request continues, and the findings stay on the step.

## Wait

A Wait holds the request for a number of days, until a date, or until a date in the record (such as a valid-from field). A date that has passed, or an empty date field, doesn't wait. While it waits, the request page says until when; a steward of the domain can select **Stop waiting** to go on at once.

## Agent

An Agent step does a step's work with the project's AI model, and a person always reviews it:

- **fills the views it may edit**: give it views in the grants grid and say in **Instructions** what to fill and from what. Its values go to the people under **Who reviews its work** as a task of their own: they change what's wrong and submit;
- **checks the record**: it reads the record against the instructions. Problems it reports go to the reviewers, who go on or return the request; with none, the request goes on.

The agent only sees the views the step may read. If it can't run, the reviewers get the step to do themselves.

## Notify

A Notify step tells people that the request got this far: the requester, everyone who filled in views, everyone who approved, the domain's stewards, or a role. Write the **Message**; it can name `{request}`, `{record}`, `{title}`, `{domain}`, `{system}` and `{status}`. People find their messages on **Master data › Home**, linked to the request. With **Also email them a notice**, they get an email that names the request and links to it; what the message says is read after signing in.

![A notification after posting](/img/master-data/workflow-steps/3.png)

## Sub-workflow

A Sub-workflow step starts a request of another workflow of the same domain, for the same record, with the values so far, and waits for it. When that request is posted or completed, the step is done. When it is rejected or cancelled, the request that started it is rejected too. When the other workflow is a block or delete, the step also says what it blocks (or that it removes the block or flag). If the other request can't start, the domain's stewards get the step: they go on without it, or reject the request.

## Adri workflow

An Adri workflow step asks someone to run one of the project's Adri workflows, such as code mining, as part of the request. The task links to the workflow. The step is done when a run of it completes after the step started, or when that person selects **Mark done**.

## Block, delete and extend

A domain comes with workflows for block and delete requests; domains drafted by onboarding also have one for extend requests (add it in the **Workflows** tab otherwise):

- **Extend**: the requester names the record and the new org levels (company codes, purchasing organizations, plants, sales areas). The departments that fill those views on create fill them for the new org levels; a merge, a steward's approval and posting follow. An org level the record already has is refused: change it with a change request.
- **Block**: the requester names the record, what to block and where. Suppliers are blocked for posting (per company code) and purchasing (per purchasing organization); customers for posting, and for sales orders, deliveries, billing and sales support (per sales area); materials by a purchasing status, for all plants or per plant. Leave the org levels empty to block everywhere. **Remove the block instead** lifts it.
- **Delete**: sets the deletion flag, everywhere or for the org levels named; **Remove the deletion flag instead** removes it.

A steward approves, the block or flag is posted to SAP, and the requester is told. After posting, the request shows the block and deletion fields as SAP has them now. On a record's page, **Extend…**, **Block…** and **Flag for deletion…** start these requests.

![A block request](/img/master-data/workflow-steps/4.png)

The request page shows the path each request took: here the request named company code 3000, so the decision took **Some company codes**, the steward's approval was skipped, and the block was posted and the requester told.

![The path a request took](/img/master-data/workflow-steps/5.png)

Next: [Requests](./requests.md).
