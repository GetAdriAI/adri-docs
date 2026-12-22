---
title: Set up a domain
description: Shape a master data domain (model, views, rules, workflows, roles and access), then activate it with an approval.
---

# Set up a domain

A **domain** describes one kind of master data: which SAP tables and fields it holds, how a request is split into views, which rules every record must meet, who fills in and approves what, and who may see which part. Onboarding drafts one for you ([Onboard from your SAP system](./onboard-from-sap.md)); you can also create one with **New domain**, and Adri reads it from SAP. Either way, a domain is a **draft version** until it is approved.

> In every screenshot, the red box shows where to focus.

You need the **Master Data Architect** role. Open **Master Data › Domains** and select the domain. Northwind sets up **Supplier Master**, which onboarding drafted from ED8.

Make your changes on the tabs, select **Save draft**, then **Ask to activate**. The tabs are described below in the order you'll usually visit them.

## Create a domain

1. On **Domains**, select **New domain**.
2. Choose the **Home system**. It starts as the system selected at the top of the page.
3. Under **Master data**, choose what the domain is for: suppliers, customers, business partners, materials, cost centers, G/L accounts, banks, equipment or functional locations. The list shows what Adri can read from the home system: on SAP S/4HANA, suppliers and customers are read as business partners.
4. Give the domain a name, then select **Create and read from SAP**.

Adri opens one existing record in SAP's display transaction, goes through its screens, and reads the tables and fields, the views with their names in every language, the value helps and SAP's field status. Nothing is changed in SAP. The read can take several minutes and runs on while you leave the page; its progress shows on the **Views** tab under **Read the model from SAP**. The result goes into the draft, with create, change, block and delete workflows to adjust.

If the read can't reach a screen, the Views tab lists it under **Not read**. To read from another record, enter its key there and select **Read from SAP** again; **Show what it changes** lists the differences before you select **Take it into the draft**.

For anything else, choose **Something else**: the domain starts empty. On the **Views** tab, under **Read the model from SAP**, enter the display transaction (for example AS03 for fixed assets) and select **Read from SAP**. Adri opens the transaction, sees what its first screen asks for, finds the table that holds those fields in SAP's dictionary and opens an existing record from it. To read a particular record, select **Add a field** for each field the first screen asks for and enter the record's values. If Adri can't find a table for what the screen asks for, it asks you to name a record this way.

While a read or a field usage analysis runs, the page shows its latest steps, how long it has been running and how many calls it has made to SAP.

## Model

The SAP tables and fields the domain holds, with their business names, lengths and check tables. Suppliers use the general data (LFA1), the company code data (LFB1) and the purchasing organization data (LFM1), each with its key.

![The model: SAP's own tables and fields](/img/master-data/set-up-a-domain/1.png)

## Views

A request is split into **views** that follow SAP's own screens: Address, Control, Accounting information, Payment transactions and Purchasing data. Each view lists the fields it holds and the org level it belongs to: the header, each company code, or each purchasing organization.

![A view and its fields](/img/master-data/set-up-a-domain/2.png)

### Needed first

Under **Needed first**, the Views tab lists what has to be in place before the domain can be activated:

- **Org levels**, such as the controlling area or the company code. Each is set up when its units are synced from SAP and chosen in **Settings › Org structure**.
- **Master data** that the domain's fields refer to, such as customers on a supplier. It is set up when another active domain manages it.

Each open item says what is missing and where to fix it:

- **Units in SAP but none in scope**: the item says how many units SAP has. Select the link to open **Settings › Org structure** on the domain's system and that org level, and choose the units Adri manages there.
- **No units in SAP**: the item names the SAP transaction that sets the org level up, such as OKKP for the controlling area. Adri finds it in SAP's implementation guide (IMG) when it reads the model. Create the units there, then read the model again. Where SAP has no transaction of its own, the item names the view to open in SM30.
- **Master data no domain manages**: create a domain for it.

Defer an item to activate without it, or mark that it won't be created; both ask for a reason. Master data that only optional fields refer to shows as **only if used** and doesn't block activation. It becomes an item to decide when **Field usage** finds one of those fields filled in SAP.

### Configuration it relies on

Some fields take their values from SAP's configuration, such as functional areas on a cost center. The Views tab lists that configuration under **Configuration it relies on**, with the fields that use it and how many values SAP had at the last read. Adri offers those values in the fields. Changes to configuration come into SAP through transports, not through the domain, so there is nothing to decide here.

If SAP has no values for configuration that a required field uses, the validation shows an error: no request could be posted until the configuration is set up in SAP. The error and the list name the SAP transaction that sets it up, when Adri finds one. For an optional field, the list only warns that the field stays empty.

## Rules

Every record is checked against the domain's rules when a part is submitted and when the parts are merged. A rule has a kind (required, pattern, allowed values, expression), a place, a severity (an error stops the request; a warning is shown) and where it applies. The **Source** column says where a rule came from: the template, or **observed** in your data by onboarding, with its evidence.

![The observed rule next to the template's](/img/master-data/set-up-a-domain/3.png)

Select **Add rule** for your own rules, or **Edit** to change one.

## Workflows

Each request type (create, change, extend, block, delete) has a workflow. The editor shows its steps:

- **Contribute**: a role fills in its views;
- **Contribute + approve**: the same, then another role approves that part;
- **Approve**: a role approves the whole record;
- **Merge**: the parts become one record, and the rules and SAP's field status are checked;
- **Post to SAP**: the record is written to SAP.

Steps for an org level, like Finance, run once **for each company code** of the request. Steps without a link between them run at the same time.

![The Create supplier workflow](/img/master-data/set-up-a-domain/4.png)

Under the canvas, **View grants** says who fills which part: select a cell to switch between edit, read and hidden.

To add or rearrange steps with the **+** buttons on the canvas, see [Build a workflow](./build-a-workflow.md).

![Who fills which view](/img/master-data/set-up-a-domain/5.png)

## Roles

Workflow steps give work to the domain's roles. Tick the members of each role. Northwind gives **Purchasing** and **Accounts payable** to the admin, and **Master data steward** to Lena Lead.

![The domain's roles and their members](/img/master-data/set-up-a-domain/6.png)

Who may really edit a view is also limited by each person's SAP authorizations (see Access below).

## People and posting

On **General**, choose the **Domain owner**, who approves changes to the domain, and its **Stewards**. Under **SAP field status**, choose to follow SAP's field status for the record's account group: the merge then sends back fields SAP requires that are empty, and fields SAP hides that are filled. Under **Posting to SAP**, turn **Posting on** so requests can be posted for real (a simulation always works).

![The domain's owner and stewards](/img/master-data/set-up-a-domain/7.png)

## Access

What a person may see and change follows their own SAP authorizations by default: the authorization object behind each view (F_LFA1_GEN for the header, F_LFA1_BUK for company code data, M_LFM1_EKO for purchasing data) and the org units it allows. The most restrictive of the domain's settings and the person's SAP access applies.

Select **Read field groups from SAP** to bring in the fields SAP protects. On ED8 there were no vendor field groups, but ten business partner field groups, such as the reconciliation account and Incoterms: changing those fields needs B_BUPA_FDG with the group.

![SAP's field groups read from ED8](/img/master-data/set-up-a-domain/8.png)

People without an SAP user see nothing of the domain until you give them access under **Workbench-only access**; every grant is part of the domain's version and its approval.

## Activate the domain

When the validation at the top shows no errors, select **Save draft**, then **Ask to activate**. The change goes to the approvers the governance workflow **Activate a domain version** names, starting with the domain owner. The author never approves their own change.

The owner finds it under **Master Data › Inbox**, in **Governance changes**.

![The change waiting in Lena Lead's inbox](/img/master-data/set-up-a-domain/9.png)

The change page shows what the version holds (roles, rules, views, fields, workflows and access) and the checks. Select **Approve**, **Return for revision** with a comment, or **Reject**.

![Approving the domain version](/img/master-data/set-up-a-domain/10.png)

When Lena Lead approved as domain owner, the version was applied and became **active**: requests can use it. To change the domain later, select **Start a new version**; it goes through the same approval. See [Governance](./governance.md).

Next: [Requests](./requests.md).
