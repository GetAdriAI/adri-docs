---
title: Write a policy
description: Start a policy from a template, a file, another project or a blank page, add common rules, and read a rule part by part.
---

# Write a policy

A policy is a list of **rules** plus a **default** for each kind of action that no rule covers. You edit a **draft**; agents keep following the **active policy** until you activate the draft.

> In every screenshot, the red box shows where to focus.

## Before you start

- You are a **policy manager**: an Admin of the project, or the Project Owner while the project has no Admin.
- You are signed in to the web app. Policies can't be changed with access tokens, scripts or agents.

## 1. Open the Policy tab

Go to **Project settings › Agent Actions**. The **Policy** tab shows the active policy in words at the top, then the **Draft** you edit.

## 2. Start from something

The **Start from** area offers:

- a **template**: SAP transport governance, Two people for production changes, Read-only agents, or Confirm before any change (see [Policy templates](./templates.md));
- **another project's policy**: one you also manage, or a reference demo;
- a **blank policy**;
- **Load a YAML or JSON file**, for example a policy exported from another project or kept in git.

Each one loads into the form for you to review; nothing changes until you save. People named in a copied approval flow are left out, because they belong to the other project.

![Start from a template, a blank policy or a file](/img/agent-actions/write-a-policy/1.png)

## 3. Add common rules

**Add a common rule** adds a ready-made rule with one click:

| Common rule | What it does |
|---|---|
| Releases toward production need approval | Releasing a transport from a system whose role is production (or unknown) waits for approval. |
| Agents never delete SAP objects | Deleting SAP development objects is refused. |
| Confirm before running code | The person the agent works for confirms each script in the chat. |
| Confirm every change | Any change or deletion asks the requester first; reads run. |
| Access changes need approval | Changing roles, users or permissions waits for approval. |
| No browser automation | Agents may not drive a browser in this project. |
| Approval after reading outside content | A release or promotion after the conversation read web pages or third-party tools waits for approval. |

A rule you already have shows **Added**.

![Common rules, one click each](/img/agent-actions/write-a-policy/2.png)

To write your own, select **Add a rule** under the rules.

## 4. Read a rule, part by part

Every rule is a card. The top of the card says what it is and what it covers:

![The top of a rule: name, In words, Applies to and Covers](/img/agent-actions/write-a-policy/3.png)

| Part | What it does |
|---|---|
| **On / Off** | Switch a rule off without deleting it. |
| **In words** | The rule as a sentence, kept up to date as you edit. Read it before you save. |
| **Rule name** | What people see in the policy summary, the audit trail and the approval requests. |
| **Applies to** | What the rule covers: kinds, actions and single operations, shown as chips (× removes one). **Add actions** opens the picker; see [Choose what a rule covers](./choose-what-a-rule-covers.md). |
| **Covers** | A one-line summary: "Full" for whole kinds, "Limited" for some actions of a kind, then any single operations by route. |

The rest of the card says when it applies and what happens:

![Only when, Then, Approved by](/img/agent-actions/write-a-policy/4.png)

| Part | What it does |
|---|---|
| **Only when** (optional) | Conditions that must all hold, for example the system's landscape role **is one of** `prd, other` ("other" means the role isn't known). Without conditions the rule applies to every matching call. |
| **Then** | The outcome. **Needs approval** asks which approval flow decides (**Approved by**); **Refuse** asks for the reason the agent and the person are told. |
| **Emergency access cannot skip this rule** | Tick it for rules that must hold even during an [emergency window](../use/emergency-access.md). |

## 5. The YAML view

The **YAML** tab shows the same draft as a document: handy for reviews, or for copying a policy between projects. Changes in either tab show in the other, and problems show beside the field they belong to before anything is sent.

![The draft as YAML](/img/agent-actions/write-a-policy/5.png)

## What happens next

Set the [defaults and approval flows](./defaults-and-approval-flows.md), then [test and activate](./test-and-activate.md) the draft.
