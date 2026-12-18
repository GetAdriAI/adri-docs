---
title: Keep in sync with SAP
description: Read a domain's records from SAP, run the rules on them, and pick up the changes people make in SAP directly.
---

# Keep in sync with SAP

SAP stays the system of record. The workbench keeps a copy of each domain's records, read from SAP with your own SAP user, so it can run the rules, find duplicates and show the records. Two workflows keep that copy current: **MD Refresh** reads the domain again, and **MD Change detection** reads only what changed. Both are programs: no agent takes part, and nothing is written to SAP.

> In every screenshot, the red box shows where to focus.

Open the domain in **Master Data › Domains**. **Sync with SAP** is at the bottom of the **General** tab. Choose your connection to the domain's home system, then select **Refresh from SAP** or **Detect changes**. The run opens on its workflow page; open each step and run it.

![Sync with SAP on the domain's General tab](/img/master-data/keep-in-sync/1.png)

## Refresh from SAP

1. **Choose the domain and system.** The step is filled in: the domain, your SAP connection, and the most records to read (2,000 by default). Select **Use these**.
2. **Read the domain from SAP.** Select **Read**. A program reads the header table up to the limit, then the company code and purchasing organization data of those records. On ED8 it read 2,000 of 2,676 suppliers, with 2,298 company code rows and 1,999 purchasing organization rows.

   ![What the refresh read](/img/master-data/keep-in-sync/2.png)

3. **Check and store, run the rules.** Select **Store and check**. The read is checked first (a sudden drop in records stops the refresh, unless you tick **Store even when far fewer records were read than last time**), then the records are stored and the domain's rules run on them.

   ![Records stored and open findings](/img/master-data/keep-in-sync/3.png)

The findings appear in [Data quality](./data-quality-and-duplicates.md).

## Detect changes

People keep changing records in SAP directly. **Detect changes** reads SAP's change documents for the domain's object since the last run, and tells the changes the workbench posted from those made in SAP.

1. **Choose the domain and system.** Optionally enter a start date (YYYYMMDD); otherwise the run starts where the last one stopped.
2. **Read change documents.** Select **Read changes**. Each change shows the record, who made it, when, and the SAP transaction. The **Workbench** column says whether it came from a request: supplier 0000100658, posted by SUP-REQ-0001, shows **yes**.

   ![Changes in SAP since the last run](/img/master-data/keep-in-sync/4.png)

3. **Refresh the changed records.** Select **Refresh**. Only the changed records are read again, stored and checked. The step shows where the next run starts.

   ![The changed records refreshed](/img/master-data/keep-in-sync/5.png)

## Records

**Master Data › Records** shows each domain's records as read from SAP, with their score and facets such as country and account group. Search by key or name; opening a record can read it live from SAP. Select **New request** to raise a request from here.

![Supplier 0000100658 among the records](/img/master-data/keep-in-sync/6.png)

Next: [Use it from the command line](./command-line.md).
