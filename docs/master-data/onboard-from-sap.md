---
title: Onboard from your SAP system
description: Let onboarding read your SAP system and draft master data domains, with rules found in your own data, for people to review.
---

# Onboard from your SAP system

You don't have to design a data model before you can govern anything. **MD Onboarding** reads your SAP system and drafts the domains for you: which kinds of master data you have, how much, which custom fields you added, and which rules your data already follows. Programs do what can be counted and checked; the Master Data Agent decides only what needs judgement, and a program checks every answer. Nothing is written to SAP, and nothing applies until people approve it.

> In every screenshot, the red box shows where to focus.

You need the **Master Data Architect** role and your own SAP connection to the system (see [Before you start](./before-you-start.md)).

## 1. Start onboarding

1. Open **Master Data › Domains**.
2. Choose the SAP system to start from. Northwind starts from its ECC system, ED8.
3. Select **Let agents propose domains**.

![Start onboarding from ED8](/img/master-data/onboard-from-sap/1.png)

The run opens on its workflow page, with six steps. Select a step to open it, run it, then select **Next** to go to the next one. Each step runs on the server: you can close the page and come back.

## 2. Scope

The run reads SAP with the connection you started it from, and that system becomes the domains' home. Set how many records to read per domain (1,000 by default).

Under **Anything the agent should know**, tell the agent what matters to your company. Northwind wrote that suppliers are where it starts governing. Select **Use these**.

![The scope of the run](/img/master-data/onboard-from-sap/2.png)

## 3. Discover candidate domains

Select **Discover**. Programs count the records in SAP's master data tables and list the custom fields you added to them. On ED8 they found 2,675 suppliers, 20,367 customers and 24,744 materials, each with its own custom fields.

![What SAP holds](/img/master-data/onboard-from-sap/3.png)

## 4. Domain boundaries

Select **Ask the agent**. The Master Data Agent decides which domains to build and in what order, and says why for each one. A program then checks each choice against what discovery found.

For Northwind, the agent put suppliers first, as Northwind asked and because it is the smallest set; customers second, because they reuse the supplier model; and materials last, because their custom fields need a conversation with the business before a model is fixed.

![The agent's domains, with its reasons](/img/master-data/onboard-from-sap/4.png)

The conversation is listed with the step. Open it to see how the agent got there.

## 5. Read, profile and find observed rules

Select **Profile**. Programs read a sample of each domain from SAP, profile every field and list **rule candidates**: patterns, short lists of values, fields that are always filled. Each candidate comes with its evidence, for example "1,301 of 1,301 filled values have the shape 9999999999". Reading SAP takes a while: on ED8 it took about 15 minutes for the three domains.

![Rule candidates with their evidence](/img/master-data/onboard-from-sap/5.png)

## 6. Judge the observed rules

Not every pattern in the data is a rule. Select **Ask the agent**: the agent accepts or rejects each candidate, with a severity and its reason, and names what a person should decide.

On ED8 it accepted the reconciliation account format for suppliers and customers, and rejected the list of today's Incoterms because that list is open: a new supplier on DAP terms would be blocked. It rejected two checkbox fields that only looked like one-value lists, and asked a person to decide whether the customers' account assignment group should be required.

![Accepted and rejected rules, with reasons](/img/master-data/onboard-from-sap/6.png)

The counts at the top (**Accepted**, **Rejected**) come from the program that checks the agent's answers. The agent's own note follows them.

## 7. Assemble the draft domains

Select **Assemble**. Programs create each domain as a **draft** from its starter template, add the accepted rules with their evidence, and check the result. The table shows what is still to fix before a domain can be activated: usually, the roles its workflows need that nobody has yet.

![The drafts and what is left to fix](/img/master-data/onboard-from-sap/7.png)

## The result

The drafts are listed in **Master Data › Domains**. Nothing is active yet: review each draft, give its roles to people, and ask to activate it.

![The draft domains](/img/master-data/onboard-from-sap/8.png)

Next: [Set up a domain](./set-up-a-domain.md).
