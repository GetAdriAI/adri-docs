---
title: Data quality and duplicates
description: See where the records you already have in SAP break the domain's rules, and find and merge duplicate records.
---

# Data quality and duplicates

The rules of a domain don't only check new requests: they also run on the records you already have in SAP. The workbench reads the domain's records from SAP (see [Keep in sync with SAP](./keep-in-sync.md)), runs the rules on them, and finds duplicate candidates with the domain's matching rules.

> In every screenshot, the red box shows where to focus.

Open **Master Data › Data quality** and choose a domain. Only the domains you may see are listed.

## Issues

The **Issues** tab shows the average score of the records, how many were read, and how many score below 70. **Open findings by rule** lists each rule with its severity and how many records break it. Select **Show** to list those records.

On Northwind's ED8 suppliers, the 2,000 records read have 29 without a search term, 8 without an account group and 5 without a reconciliation account.

![Open findings by rule](/img/master-data/data-quality-and-duplicates/1.png)

Select **Run rules again** after you change a domain's rules, to see how the records you have meet the new version.

To fix a record, raise a **change** request for it: the fix goes through the domain's workflow and is posted to SAP like any other change (see [Requests](./requests.md)).

## Duplicates

On the **Duplicates** tab, select **Find duplicates**. The domain's matching rules run over the records read from SAP and list **candidate groups**, each with its score and the rule that matched. On ED8 they found 109 groups, such as two C.E.B. BERLIN suppliers with the same name in the same city.

![Duplicate candidates](/img/master-data/data-quality-and-duplicates/2.png)

For each group, select **Review**, or **Not duplicates** with a reason.

### Review a group

The review shows the records side by side. **Show only differences** hides the fields they agree on. Select **Read usage from SAP** to see how much each record is used: here, one supplier has 10 purchase orders and the other 439. Once usage is read, the review suggests keeping the record SAP uses most; to keep another one, choose it with the button above it.

![The records side by side, with their usage in SAP](/img/master-data/data-quality-and-duplicates/3.png)

### Merge

Select **Merge…** for the **merge preview**. The record you keep is changed and extended with the other records' values; for each field you can click another record's value to use it instead. The other records are blocked and marked for deletion in SAP, pointing to the one you keep: SAP has no merge of its own.

![The merge preview](/img/master-data/data-quality-and-duplicates/4.png)

Select **Create request** to turn the merge into a request. It follows the domain's workflow and approvals, and posting changes the records in SAP, after SAP's test run like any other request.

Next: [Governance](./governance.md).
