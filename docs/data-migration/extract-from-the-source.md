---
title: Extract from the source
description: Run extraction programs in the source SAP system and bring their bundles into the migration.
---

# Extract from the source

Every decision in a migration rests on **extracts**: what the source system actually holds, read in SAP and brought into the workbench. Adri reads SAP with small extraction programs (the **technical kit**) that run as background jobs in the source system, under your own SAP user. Each run writes a ZIP **bundle** on the SAP application server, and the workflow brings it into the migration's **Extracts**.

A migration usually extracts, in this order:

| Extraction | What it reads | Used for |
|---|---|---|
| **Extract Org Structure** | company codes, plants, storage locations, purchasing and sales organizations and how they belong together | the org structure and its mapping to the target |
| **Extract Master Data** | suppliers, customers, materials and their usage (the last activity per record) | rules, mappings and load files for master data |
| **Extract Open Items** | open purchase orders, requisitions, receivables and payables at a key date | load files for open items, and the reconciliation with SAP's own reports |
| **Extract Number Ranges** | number ranges, what assigns them and the keys in use | keeping, changing or reassigning numbers in the target |

> In every screenshot, the red box shows where to focus.

## Start an extraction

1. Open the migration's **Extracts** tab.
2. Select **Run an extraction** and choose the extraction.

![The extraction workflows](/img/data-migration/extract/1.png)

The extraction opens as a **workflow**: a row of steps you run one after another. Select a step to open it, fill in its parameters on the left, run it, and read its result on the right. **Next** moves to the following step.

![An extraction workflow and its steps](/img/data-migration/extract-org/1.png)

Every extraction has the same five steps.

### 1. Select the source and scope

Choose the **source system**, **your SAP connection** to it and the **company codes** to read. The step shows the system's **source id**, the key it has in the migration (for example `ed8-800`, its SID and client). It is written into the bundle, so the workbench can tell which system the bundle came from.

![Choose the source and the company codes](/img/data-migration/extract-org/2.png)

Select **Use this source**. The result lists the programs that will run and the directory on the application server where the bundle is written. If the directory does not exist yet, the programs create it.

![What the extraction will run](/img/data-migration/extract-org/3.png)

### 2. Check the kit programs

Select **Check**. Adri compares every program of the kit with what is installed in SAP. Nothing is written unless you ask it to deploy.

If a program is missing or outdated, the check says where a deployment would go. Tick **Deploy missing or outdated kit programs** and select **Check** again. Adri deploys the programs into the package they already have on the system, and records them on your own open workbench request: the one that already holds kit programs, else your latest. To use others, enter the **package** or the **transport request**. For a first installation, enter the package; a local package such as `$TMP` needs no request. If you have no open request for a transportable package, create one in SAP (SE09 or SE10) first.

![Deploy the missing kit programs](/img/data-migration/extract-org/4.png)

When the check says **Can run: Yes**, every program is the kit's own version.

![The kit programs, deployed](/img/data-migration/extract-org/5.png)

### 3. Run the extraction in SAP

Select **Run**. The programs run as background jobs in SAP, one after another, and the step follows each job. If you leave the page, the jobs keep running in SAP; opening the step again follows them instead of starting new ones.

![The SAP jobs and the bundle they wrote](/img/data-migration/extract-org/6.png)

### 4. Bring the bundle into the workbench

Select **Bring in**. Adri reads the ZIP from the application server, checks it (system, client, source id, digests and row counts), and registers every table it holds as a dataset of the migration. Bringing the same ZIP in again resumes the same run rather than duplicating it.

![The bundle's datasets in the workbench](/img/data-migration/extract-org/7.png)

### 5. Review

The last step summarises what came in. For the org structure, **Review the scope** shows how many org units of each kind the source has, how many are in the migration's scope, and any without a text.

![The org units in scope](/img/data-migration/extract-org/8.png)

## Read the target too

The org structure and the number ranges are also read in the **target** system: choose **Target** under **Read the client as** in the first step. The target's extract tells Adri which org units and ranges already exist there. After a load, read the target's master data the same way (**Extract Master Data**, objects such as Suppliers and Business partners): Postload Validation compares it with the build. Read the number ranges again too, so the number-level check sees the levels after the load.

## Extract master data

**Extract Master Data** has the same steps. In the first step, also choose:

- the **plants** and **purchasing organizations** (and sales organizations, if customers' sales data moves);
- the **key date**: records are read as open at this date;
- the **objects** to read: suppliers, customers, materials (business partners only on S/4HANA);
- **Read usage evidence**: the last activity of each record by type (orders, invoices, postings). The disposition rules later use it to leave inactive records behind.

![Choose the objects to extract](/img/data-migration/extract-master/1.png)

![The master data programs in SAP](/img/data-migration/extract-master/2.png)

Bringing the bundle in lists every table it delivered, how many rows, and why a table is empty when it is. Here: 80 suppliers, 23 customers and 120 materials, with their usage evidence.

![The master data extract](/img/data-migration/extract-master/3.png)

## Every run is kept

Each extraction run keeps its own id. A newer run of the same source and kind becomes the **current** one, and the older runs stay in **Extracts** for comparison. Rerun an extraction before every rehearsal: the decisions you made apply again to the new data, and what changed is visible.
