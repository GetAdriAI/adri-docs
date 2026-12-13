---
title: Load and validate
description: Load the built files into S/4HANA with SAP's Migrate Your Data app, then check the load in Adri with Postload Validation and record the postload gate. Includes what to do when a load fails.
---

# Load and validate

Adri builds the load files and checks the load; it doesn't post into the target itself. The load runs in the target's own tool, here SAP's **Migrate Your Data** app (Migration Cockpit) with the staging-table approach. After the load, **Postload Validation** reads the target back and compares it with the build, record by record.

This page follows the 55 Northwind suppliers built on the [previous page](./build-and-check-load-files.md) into E81: a first load that failed, how it was finished, and what Postload Validation found each time.

> In every screenshot, the red box shows where to focus.

## Before you load

- The object's load files are **built and current** (see [Build and check the load files](./build-and-check-load-files.md)).
- **Run Preload Readiness** for the domain and have the lead approve the preload gate (**Readiness** tab). Postload Validation checks for it, and fails when there is none. Preload Readiness also asks the target whether it accepts the load files (see [Check that the target accepts the load files](#check-that-the-target-accepts-the-load-files)).
- The target is configured for what your decisions assume. In particular, when the number range decision **keeps** the source numbers, the target must be able to hold them: the business partner grouping, the supplier (or customer) account group and its number range must accept them. See [When a load fails](#when-a-load-fails).
- In S/4HANA you need the role for the Migration Cockpit (for example SAP_BR_CONFIG_EXPERT_DATA_MIG) in the target client.

## Check that the target accepts the load files

Before the load, **Preload Readiness** asks the target system whether it would accept the load files, using SAP's own checks. It writes nothing in SAP and uses your own SAP access: add the target under **My profile › SAP access**, with its SAP Enabler, before you run it. Without that access the check records **not checked** and says why; it never counts as a pass.

Open the **Readiness** tab and, under the domain, select **Run Preload Readiness**. The step **Check the target accepts the load files** checks every object of the domain that has a finished build:

- **Number range**: for suppliers and customers, each kept number through the business partner grouping, then the account group, then its interval. Records the target numbers at the load are checked too, by their grouping: if the grouping's account group has an external number range and doesn't take the business partner's number, SAP would ask for a supplier number the record doesn't have. For materials, through the material type.
- **Check tables and fixed values**: every coded value of the load files against the target's own customizing (countries, purchasing organizations, currencies and so on). Each distinct value is asked once, however many records carry it.
- **Payment terms**, **reconciliation accounts** (the G/L account exists in the company code and is a reconciliation account), **postal codes and regions**, and **IBANs**.
- **Incoterms locations**: an Incoterm the target requires a location for, with no location in the load file.

![The target's answer for the load files](/img/data-migration/preload/1.png)

In this run, all 55 Northwind suppliers were refused, *Business partner NW00001 already exists in the target*: they had been loaded earlier in the same mock. Every value the load files carry was accepted. The gate check **The target accepts the load files** fails while a refusal isn't covered:

![The gate check fails](/img/data-migration/preload/2.png)

### Fix the cause, or accept the risk

A refusal is best fixed where it comes from: the decision (a number range strategy, a value mapping) or the target's configuration (an account group, a grouping, an interval). When the load must go ahead anyway, **owners accept the risk**, refusal group by refusal group. People decide; agents and API tokens can't.

1. An owner or analyst opens the gate on the **Readiness** tab. Under **The target accepts the load files**, they select **Accept the risk** on a refusal group, choose what happens to those records, write why, and select **Request**.

   ![Request a risk acceptance](/img/data-migration/preload/3.png)

2. **Another owner** approves it; the person who asked can't. A refusal about org-wide customizing (number ranges, account groups, groupings), or one covering more than 5 % of a run's records, also needs the **migration lead's co-signature**. The lead must be someone who neither requested nor approved it.

   ![Approved, waiting for the lead](/img/data-migration/preload/4.png)

3. The lead selects **Co-sign**:

   ![The lead co-signs](/img/data-migration/preload/5.png)

   ![Risk accepted](/img/data-migration/preload/6.png)

4. Run **Check readiness** again (or Preload Readiness). The check is now a **warning, risk accepted**: a decided warning that doesn't block the gate. Other checks may still block it.

   ![The check after the risk is accepted](/img/data-migration/preload/7.png)

An acceptance covers the build it was made on. When a new build changes the records, the gate shows it as *accepted on an earlier build*, and the owner confirms it again on the new build or lets it lapse. Every accepted risk is also listed on the domain's **Target changes** tab, so Postload Validation and the agents know about it.

## Create the migration project

In the target's Fiori launchpad, open **Migrate Your Data**.

1. Select **Create › Migrate Data Using Staging Tables**.

   ![The migration projects](/img/data-migration/load/1.png)

2. Name the project after the mock, choose **Display Next Available** for the mass transfer ID, and keep the local database connection.

   ![General data](/img/data-migration/load/2.png)

3. Choose the development package. A local package (`$TMP`) is enough for a mock; choose a transportable package when the project must move to other systems.

   ![Development package](/img/data-migration/load/3.png)

4. Search for the migration object and move it to **Selected Migration Objects**: for the suppliers, **Supplier**. When SAP offers predecessor objects, add them only when your load includes them.

   ![Choose the migration objects](/img/data-migration/load/4.png)

5. Review and select **Create Project**.

   ![Review](/img/data-migration/load/5.png)

SAP copies and prepares the object in the background (a few minutes); the project shows **Running Activities** until it is ready.

![The new project](/img/data-migration/load/6.png)

![The object while it is prepared](/img/data-migration/load/7.png)

## Put the load files into SAP's template

The staging approach takes SAP's own template for each migration object. Select the object, then **Download Template › Download XML File**.

![Download the template](/img/data-migration/load/8.png)

Then let the workbench fill it. On the **Load files** page, a finished build of a supported object (suppliers today) has **Fill Cockpit template**. Pick the XML file you downloaded and select **Fill the template**. The file is filled with the build's load files in your browser, ready for **Upload File**:

| Template sheet | From the load file |
|---|---|
| General Data | `BUT000.csv`, `LFA1.csv`, `ADRC.csv`: the key (`TARGET_KEY`, or the source key for records the target numbers), BP grouping, account group, name, search term, address, language as its ISO code (`E` → `EN`) |
| BP Roles | `FLVN00` (supplier) and `FLVN01` (purchasing) for every supplier |
| Company Data | `LFB1.csv`: company code, reconciliation account, payment terms, every payment method, sort key |
| Purchasing Organization Data | `LFM1.csv`: purchasing organization, currency, payment terms, Incoterms, GR-based invoice verification |
| Industries | `LFA1-BRSCH`, with the target's industry system (enter it on the page) |
| Tax Numbers | `LFA1-STCD1`, `STCD2`, `STCEG`, one row each, with the tax number category for the country |

The source number stays visible in the target: the business partner's **External BP number** (`BPEXT`) gets `SOURCE:SOURCE_KEY` (for example `ek8-800:0000000605`) and **Previous account number** (`LFB1-ALTKN`) the source number. Postload Validation reads these back when records are renumbered at the load.

Every value that can't go into the template is listed with the reason instead of being dropped, and the download says how many gaps there are. For example: industries when no industry system is given, or a VAT number whose country has no tax number category. A template that isn't the object's, already holds data, or misses a field is refused.

:::caution
- Every role needs its supplier in the same file: you can't upload the roles alone afterwards.
- Download the template again for each project: it belongs to its migration object.
:::

## Upload, map and simulate

1. Open the object's staging tables (the **Tables** count), go to **Upload Files** and upload the filled template. SAP validates it and transfers it to the staging tables; the file shows **Data Successfully Transferred to Staging Tables** and its number of instances.

   ![The staging tables](/img/data-migration/load/11.png)

   ![The uploaded file](/img/data-migration/load/12.png)

2. Confirm the object's control parameter. For the suppliers, **Use Supplier ID for Integration w Ext. Systems** is `00001` (No Integration): the number comes from the business partner grouping.

   ![The control parameter](/img/data-migration/load/13.png)

3. Select the object and **Actions › Simulate › All Instances**. The simulation runs the whole load and rolls it back.

   ![Simulate](/img/data-migration/load/14.png)

4. The first simulation creates the **value mapping tasks**: one per coded field it found in the file.

   ![Value mapping tasks created by the simulation](/img/data-migration/load/15.png)

   Adri's load files already hold target values (your approved mappings produced them), so each source value maps to itself. Open **Mapping Tasks**, check the values, select all, and **Confirm**.

   ![The value mapping tasks](/img/data-migration/load/16.png)

   ![Confirm the mapping values](/img/data-migration/load/17.png)

   A value the target doesn't accept stays **To be Confirmed**: correct its target and confirm. (In this screenshot the language came as `E`, from a hand-filled template; the workbench's template writes the ISO code.) When a list is long, the last values load further down: scroll to the end before confirming, or a value stays open and the simulation refuses its records.

   ![Correct a value](/img/data-migration/load/18.png)

5. Simulate again. When every instance simulates successfully, the object's next action is **Migrate**.

   ![The simulation succeeds](/img/data-migration/load/19.png)

## Migrate

Select **Migrate**, keep **All Instances** and **Start Migration**. SAP warns that a migration can't be undone; select **OK**.

![Start the migration](/img/data-migration/load/20.png)

![The warning](/img/data-migration/load/21.png)

When the migration finishes, the object shows how many instances were migrated and how many failed. **Monitoring › Show Messages** lists every record's messages.

In the Northwind mock, all 55 failed:

![All 55 failed](/img/data-migration/load/22.png)

![The migration messages](/img/data-migration/load/23.png)

The message for each supplier was *Vendor number is not within interval 0000000351 - 0000000399*. The owner decided to **keep** the NW numbers, but in the target the grouping (GPEX) creates suppliers in account group LIEF, whose number range only holds 351–399. The simulation doesn't check this, so it only shows at the real migration. Worse, SAP had already created the 55 business partners before refusing the supplier part. A second run after fixing the account group and the value mappings stops on *BP role FLVN00 already exists for partner*.

![Remap the grouping](/img/data-migration/load/24.png)

![Migrate the instances with errors](/img/data-migration/load/25.png)

![The second run](/img/data-migration/load/26.png)

## Validate the load in Adri

Postload Validation compares the target with the build. Run it after every load, also (especially) one that failed.

### Read the target

Run **Extract Master Data** with **Read the client as: Target**, the target system and its SAP connection, the company codes and purchasing organizations of the load, and the objects you loaded. The bundle becomes the target's extract.

![Extract the target](/img/data-migration/load/27.png)

![The extraction runs in the target](/img/data-migration/load/28.png)

### Run Postload Validation

Open the **Readiness** tab and, under the domain, select **Run Postload Validation**.

![Readiness](/img/data-migration/load/29.png)

1. **Select scope**: the domain and phase. The expected population is the latest build's.

   ![Select scope](/img/data-migration/load/30.png)

2. **Observe the loaded records** finds the target's current extract (else a registered target extract, else an agent reads the target with your SAP access).

   ![Observe the target](/img/data-migration/load/31.png)

3. **Read back the assigned numbers** pairs records renumbered at the load with the target record that keeps their old number. With **keep**, there is nothing to read back.

4. **Compare with the load files** checks that every record the build built is in the target under its target key, that nothing excluded was loaded, one record per key, and that the loaded values match the build.

   ![Compare with the load files](/img/data-migration/load/33.png)

   For the Northwind load: **expected 55, present 0, missing 55**, and no approved preload gate in this phase.

5. **Complete the key maps** submits, for renumbered records, the next key map version with the numbers read back. An owner of the domain approves it; from then on every object and flow that refers to those records reads the new numbers.

6. **Check the target's number levels** checks each internal interval that holds loaded keys has its level above the highest loaded key. It reads the target's number range extract: when that extract is older than the target observation, a level below a loaded key is **inconclusive**, not a failure (the level may predate the load). Run **Extract Number Ranges** on the target after the load and check again.

7. **Record the postload gate** records the checks and opens a discrepancy per finding. The gate is **Blocked** until they are resolved.

   ![The postload gate](/img/data-migration/load/34.png)

The gate stays blocked while its discrepancies are open. When the load is right, the gate passes, the owners sign off and the lead accepts the phase on the **Readiness** page (**Record acceptance**).

## Finish the load and validate again

E81 couldn't be reset, so the Northwind suppliers were finished in place (step 4 of [When a load fails](#when-a-load-fails)):

1. **Give the target somewhere for the kept numbers.** A supplier account group `ZNWS`, copied from LIEF but numbered from the existing external alphanumeric range `XX`, and the grouping GPEX marked **flexible** so a partner can use it (customizing, on the migration's customizing request).
2. **Add the supplier data to each partner.** For each of the 55 business partners, the supplier role with its company code (`NWF1`) and purchasing organization (`NW00`) data from the load files, through SAP's customer/vendor integration: transaction BP, or the same through the API. A test run first, then for real.

Then read the target again and run Postload Validation again.

![The target, read again](/img/data-migration/load/35.png)

**Observe the loaded records** now finds all 55 suppliers:

![55 suppliers in the target](/img/data-migration/load/36.png)

**Compare with the load files**: every record the build built is in the target (**expected 55, present 55, missing 0**), nothing excluded was loaded, one record per key. The field comparison finds what still differs from the build:

![The comparison after the load](/img/data-migration/load/37.png)

| Check | What it means | Who settles it |
|---|---|---|
| `LFA1-KTOKK` differs in 55 | the build says account group LIEF (the approved value mapping), the target holds ZNWS, the group that can keep the numbers. Once the change is recorded as a measure (below), Postload Validation explains it instead of opening a discrepancy | the domain owner: a new version of the account group mapping (LIEF → ZNWS), approved by a second owner, so the next build says ZNWS |
| `LFA1-STCD1` / `STCD2` differ in 48 | the source keeps the tax number in Tax Number 1; the template's tax category US01 files it under Tax Number 2 in this target (category US1 would have filled Tax Number 1) | the domain owner: map it to the field the business wants, or approve an exception |
| Preload readiness was approved: Fail | no preload gate was recorded before this mock's load | the lead, from the next mock on: run Preload Readiness before loading |

![The postload gate](/img/data-migration/load/38.png)

The gate stays **Blocked** until these are settled. That is the point of the gate: the suppliers are in S/4HANA, and Adri shows exactly where they don't match what was decided, so the next mock starts from corrected decisions.

### Record what you changed in the target

Every change made to the target or to how a load runs, outside a workflow, should be recorded on the domain's **Target changes** tab: customizing, load-tool settings, records completed, corrected or blocked, reversals. Postload Validation reads these before it reports a difference. An intended change is then explained instead of opened as a discrepancy, and the next person or agent can see why the target looks the way it does.

1. Open the domain (**Objects** › the domain) and the **Target changes** tab. Select **Record a measure**.
2. Choose the kind, then say what was changed and why. Add the transport request for customizing, and the fields and records it touched. If the change makes an approved mapping out of date, name the mapping field, the value the mapping gives and the value the target needs. Select **Record**.

   ![Record a measure](/img/data-migration/load/39.png)

   ![The domain's target changes](/img/data-migration/load/40.png)

3. Run Postload Validation again. **Compare with the load files** lists the differences the measure explains under **Explained by**:

   ![The difference explained by the measure](/img/data-migration/load/41.png)

   A measure that only explains a difference makes the field check pass. A measure that makes a decision out of date, as the ZNWS account group does for the LIEF mapping, leaves the check as a **warning**: the owner still has to approve the new mapping version so the next build is right.

   ![The field check is a warning, not a failure](/img/data-migration/load/42.png)

Missing records that an accepted risk said the target would refuse are reported the same way: **refused as accepted**, counted but not opened as discrepancies. For suppliers and customers still missing with no accepted risk, Postload Validation asks the target why. The finding then carries SAP's reason, for example *the number is not within the account group's interval*, instead of a bare "missing".

## When a load fails

A mock is a rehearsal. Don't repair a failed mock in place: find the cause, fix it where it was made, and run the next mock against a target that has been reset.

1. **Record it.** Run Postload Validation as above. The blocked gate and its discrepancies are the evidence of what went wrong, with the build and the extract it was checked against.
2. **Find the cause in the decisions, not in the target.** In the Northwind mock, the cause was the number range decision: *keep* was approved without the target able to hold the numbers. Change the decision or add the configuration it needs (an account group or grouping on an external alphanumeric range) as a configure action, and apply it with its approval, so it's on the transport for the next mock.
3. **Reset the target and run the next mock.** Ask the basis team for a client copy or refresh of the target before the next mock, then **Start next phase** on the **Readiness** page. Approved rules and mappings carry forward; a fresh extraction applies them to the new data.
4. **Only when the target can't be reset** (a shared test client, or at cutover), finish the records in SAP: for business partners created without their supplier data, add the supplier role data in transaction BP or through the API. Track this as an action with an owner, and run Postload Validation again afterwards.

Next: start the next mock from the **Readiness** page, or see [Data Migration](./index.md) for the whole journey.
