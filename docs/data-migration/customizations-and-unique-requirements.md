---
title: Customizations and unique requirements
description: How the Data Migration Workbench handles what no standard tool foresees (custom fields and tables, a second source company, source-specific decisions, a target that is configured its own way), shown on a real consolidation of two SAP ECC companies into one S/4HANA system.
---

# Customizations and unique requirements

No two migrations are alike. Every company has its own custom fields and tables, rules that make sense only in its business, and a target system configured its own way. A tool that handles only the standard path pushes all of that into side spreadsheets and one-off programs, and the evidence of what was decided goes with it.

The workbench takes another route. A requirement that looks unique is usually a combination of a few general concepts: **datasets**, **decisions** a named person approves (rules, mappings, number strategies, org mappings), **checks against the target**, and **validation after the load**. Anything those concepts can't express is added as an approved extension, such as a project table definition. Each extension is reviewed like any other decision.

This page shows that on a real run: the supplier master of two companies consolidated into one S/4HANA system, including what went wrong and how it was put right.

> In every screenshot, the red box shows where to focus.

## The run behind this page

**Northwind Foods** moves from SAP ECC (ED8) to S/4HANA (E81). Halfway through planning it acquires **Harbor Provisions**, whose data sits in its own ECC client (EK8, client 800, company code 3000). Harbor's suppliers must land in the same S/4HANA system, in the same mock.

| Requirement | Where it was handled |
|---|---|
| Harbor has custom fields and custom tables of its own | [Custom fields](#custom-fields-and-short-material-numbers) |
| Harbor keeps its suppliers' Ariba IDs in a custom table no extraction program reads | [A table no program reads](#a-table-no-extraction-program-reads) |
| The same suppliers exist in both companies, and Harbor's account groups mean nothing in Northwind's | [Two sources become one](#two-sources-become-one) |
| Harbor's company code and purchasing organization merge into existing S/4HANA units | [The org structure](#the-org-structure) |
| Northwind keeps its supplier numbers; Harbor's collide with them | [Numbers](#numbers-keep-for-one-source-renumber-the-other) |
| Only suppliers active in the last 24 months move, plus every one with an open item | [Which suppliers move](#which-suppliers-move) |
| Several fields map differently per source, and some rules exist only in words | [Mappings that differ by source](#mappings-that-differ-by-source) |
| S/4HANA is configured its own way: groupings, number ranges, Incoterms | [The target's side](#the-targets-side) |

## Custom fields and short material numbers

**Readiness › Conversion readiness** extracts each source's Dictionary and reads it before anyone maps a field. On Harbor's client it found 107 custom fields on standard tables, 50 of them filled. The review separates SAP-standard Z names (`ZTERM`, `ZUONR`) from real customer appends: sales-item fields `Z_PRS_*`, `ZZDEA_LICENSE` on sales items, `ZZ_FUL` on the business partner.

![Custom fields found on Harbor's client](/img/data-migration/customizations/1.png)

It also lists the material number fields of custom tables that are shorter than S/4HANA's 40 characters: 431 on Harbor, none of them filled. That is a code change for the developers, not a data problem.

![Short material number fields in custom tables](/img/data-migration/customizations/2.png)

Because the extraction programs read the Dictionary with each bundle, custom fields arrive with their records. A field that must survive is then mapped like any other (see [Decide what moves](./decide-what-moves.md#how-each-field-maps-mappings)).

## A table no extraction program reads

Harbor's purchasing team keeps each supplier's Ariba ID in its own table, `ZARIBA_VENDOR`. The extraction kit reads the standard tables of each object, not Harbor's.

A data-team member adds the table as a **project table definition**: the table, its role (a dependent of the supplier), how to select it (by the supplier keys already read, `LFA1-LIFNR` into its `VENDOR` field), and its identity fields. The definition is a reviewed change. Its author can't approve it. Approving it takes another member with the **Data Migration** project role, and because it runs against a production client, a **migration lead**: here, Lena.

![The table definition, submitted for review](/img/data-migration/customizations/3.png)

![The lead approves the definition](/img/data-migration/customizations/4.png)

From then on **Extract Master Data** writes the definition into the kit's catalog on the SAP application server and reads the table with the rest. Its 13 rows are a dataset like any other.

![ZARIBA_VENDOR read with the standard tables](/img/data-migration/customizations/5.png)

:::tip
Approving an extraction definition needs both: a reviewer with the Data Migration role, and a lead. Give the reviewers the role under **Project settings › Members** before you ask them; otherwise the approval is refused, one requirement at a time.
:::

## Two sources become one

**Extract for Consolidation** reads both companies' suppliers side by side. Of the 894 suppliers in scope, **Analyse Consolidation Conflicts** groups what needs a decision: suppliers that are the same business in both companies (tax number, bank account, address, name), and code values one company uses that the approved mappings don't cover.

![The consolidation extract](/img/data-migration/customizations/6.png)

![The conflicts brief](/img/data-migration/customizations/7.png)

Harbor brought 23 supplier account groups the Northwind mapping didn't know. The owner chose to add them to the business partner grouping mapping as a new draft version.

![The decision recorded](/img/data-migration/customizations/8.png)

:::note
Account groups and business partner groupings are different code lists: `LIEF` is an account group (T077K), `BP02` a grouping (TB001). The conflicts analysis proposes values of the *target* field from the target's own table; a proposed value the table doesn't have lands in the draft without a target, with a note, for the owner to decide.
:::

## The org structure

**Propose Org Mapping** proposed where each unit of each source goes. Northwind keeps its units (company code `NWF1`, purchasing organization `NW00`). Harbor's company code `3000` merges into E81's `1710`; Harbor's 49 demo plants don't migrate, and their valuation areas follow them. The lead approves the mapping as a whole, and every org field of every object reads it.

![The org mapping](/img/data-migration/customizations/9.png)

The first proposal kept Harbor's purchasing organization `3000` as a new unit, with "merge into 1710" left as an open question. The target answered it: Preload Readiness found that E81 has no purchasing organization `3000` and refused the 47 suppliers that used it. The analyst posted a version that merges it into `1710`, the checks passed, and the lead approved it.

![The revised org mapping, waiting for the lead](/img/data-migration/customizations/10.png)

## Numbers: keep for one source, renumber the other

**Analyse Number Ranges** projected both companies into S/4HANA's business partner namespace: 2,505 supplier numbers collide. The decision creates one **key map** per source:

- Northwind **keeps** its numbers (`NW00001`…).
- Harbor is **renumbered at the load**; Postload Validation reads the new numbers back.

![The number range decision](/img/data-migration/customizations/11.png)

Each key map is approved by an owner of the domain, never the person who proposed it.

![An owner approves Harbor's key map](/img/data-migration/customizations/12.png)

## Which suppliers move

The time window rule moves suppliers with activity in the last 24 months. The owner added an exception: every supplier with an open item moves, however old its last activity. The rule says which evidence decides activity (FI items, both open and cleared), so the build doesn't guess.

Of Harbor's 966 suppliers, 78 move; 888 are cut. Of Northwind's 80, 67 move.

![The time window, per source](/img/data-migration/customizations/13.png)

## Mappings that differ by source

**Propose Mappings** drafts every target field of the supplier template; the domain owner approves them. Several needed the owner's hand.

**Grouping and account group per source.** A value map can map the same field differently per source. Northwind's groups go to the grouping that keeps their numbers; Harbor's go to an internally numbered grouping, because Harbor is renumbered. The owner corrected the targets and confirmed each value; only confirmed values build.

![The business partner grouping, per source](/img/data-migration/customizations/14.png)

**A rule the build can run.** A rule maps values through cases, checked in order. The language mapping started as a rule in words only ("copy the key where filled, else the country's language"), which gives no record a value: the register shows it with the gap **No rule cases**, and it can't be submitted or approved until the gap is closed.

![A rule in words only](/img/data-migration/customizations/15.png)

The owner wrote it as cases: copy `SPRAS` where it is filled, `D` for Germany, `S` for Spain, otherwise `E`.

![The rule as cases](/img/data-migration/customizations/16.png)

:::note
The same holds for every kind of mapping that gives no record a value: a rule with no cases or otherwise value, a default without its value, a construct without a template, a cross-reference without values. Propose Mappings drafts rules as cases, or as manual input with the words kept for the owner.
:::

**Values of the target, not the source.** Harbor's industry keys (`FOOD`, `TRAD`…) don't exist in E81. A value map can only propose target values from tables it has read, so the owner read E81's T016 and mapped each key to its counterpart.

![Industries mapped to E81's keys](/img/data-migration/customizations/17.png)

**A blank that needs a business decision.** 31 Harbor suppliers have no payment terms, and the field is required. The owner decided they load with `NT30` (net 30) and the buyers review them after the load: a value-map entry for the blank source value. An *optional* field left blank, like the industry of 117 suppliers, simply stays blank.

![Blank payment terms load as NT30](/img/data-migration/customizations/18.png)

Each revision goes to the owner, Milo, with what changed from the approved version.

![The owner approves a revision](/img/data-migration/customizations/19.png)

## Build

**Build Load Files** builds every record that moves from the current extracts and the approved decisions. A record that can't be built is a discrepancy with its cause, never a guess. Across the decisions above, the count of records that couldn't be built went from 78 to 145 to 32 to 1: the last is a Harbor duplicate whose surviving record was cut by the time window, and it stays on the worklist.

![All suppliers to move are built](/img/data-migration/customizations/20.png)

![The build history](/img/data-migration/customizations/21.png)

## The target's side

### Preload Readiness asks the target

Before the load, **Preload Readiness** asks E81, with SAP's own checks, whether it accepts each record. In this run it found three things, each fixed at its cause:

- 50 Northwind suppliers already in E81 from an earlier mock: an owner accepted the risk (they stay out of the load).
- 11 new Northwind numbers that didn't fit the grouping's number range: Northwind moved to E81's grouping and account group set up for kept numbers.
- Harbor's purchasing organization `3000` missing in E81: [merged into 1710](#the-org-structure).

![E81 accepts every value, address, account and payment term](/img/data-migration/customizations/22.png)

### The load: SAP's Migration Cockpit

The load runs in **Migrate Your Data** with staging tables (see [Load and validate](./load-and-validate.md)). The 88 suppliers E81 can take (77 Harbor, 11 new Northwind) went into SAP's template.

![88 suppliers transferred to the staging tables](/img/data-migration/customizations/23.png)

The load files already hold E81's values, so every value mapping task maps a value to itself.

![The mapping tasks](/img/data-migration/customizations/24.png)

Two rules of the target decide whether a record loads, and the simulation shows what SAP says when they aren't met. Preload Readiness checks both before the load:

- **Renumbered suppliers need a grouping that gives them the business partner's number.** E81's grouping `BP02` creates the supplier in account group `SUPL`, whose number range is external (351–399): SAP asks for a supplier number the records don't have (*Enter the external supplier number*, 76 Harbor suppliers).
- **Some Incoterms need a location.** E81 requires one for those Incoterms (*Enter part 2 of the Incoterms*, 29 suppliers): map the location (`LFM1-INCO2`) or leave those suppliers for a later mock.

![What the simulation refused](/img/data-migration/customizations/25.png)

The owner moved Harbor to E81's grouping whose suppliers take the business partner's own number, and the Cockpit's value mapping followed the approved mapping.

![The Cockpit's grouping mapping follows the decision](/img/data-migration/customizations/26.png)

58 suppliers migrated: 11 Northwind with their numbers, 47 Harbor renumbered. The 30 without an Incoterms location wait for the next mock.

![58 suppliers migrated](/img/data-migration/customizations/27.png)


### Fill SAP's template from the build

On a finished build, the **Load files** page's **Fill Cockpit template** takes the XML template downloaded from Migrate Your Data and fills it from the build's load files, in your browser. Every value it can't place is listed with the reason instead of being dropped. Here: 21 industries (the target's industry system isn't given) and 2 VAT numbers on US suppliers. SAP accepted the filled file: all 138 suppliers transferred to the staging tables.

![SAP accepts the template the workbench filled](/img/data-migration/customizations/30.png)

### Postload Validation reads the target back

**Extract Master Data** with **Read the client as: Target** read E81's suppliers back, and **Postload Validation** compared them with the build:

- **Read back:** all 47 renumbered Harbor suppliers, from their old number in the business partner's external number (`EK8-800:0000000605` → `0020000028`). The key maps are complete; every object that refers to a Harbor supplier now reads its new number.
- **Matches:** the account group, in all 107 compared records.
- **Differences:** tax numbers (49), industry (6) and VAT numbers (2) that reached SAP without the build's values. Postload Validation lists every field that differs from the build, so a value lost between the build and SAP is caught, whichever step lost it.
- **Unknown records:** 97 suppliers E81 already had in those company codes. Record them as a measure, or read the target before the load, so they're expected.

![Postload Validation: what differs from the build](/img/data-migration/customizations/28.png)

![The decisions that landed](/img/data-migration/customizations/29.png)

The postload gate is recorded as **blocked**, with its discrepancies, for the next mock.

## What the next mock takes

- Map the Incoterms location (`LFM1-INCO2`) and load the 30 suppliers waiting for it.
- Fill the Cockpit template from every column of the load files (tax numbers by category, industry, VAT).
- Decide the Harbor duplicate whose survivor was cut.
- Have the lead approve the preload gate before the load.
- Decide whether activity in Ariba counts: every Ariba-linked supplier was cut by the 24-month rule (see below).

## Carry references to the new numbers: a flow

Harbor's Ariba IDs refer to the old supplier numbers. Once Postload Validation has read the new numbers back and an owner has approved the key map, a **flow** carries them over: the `ZARIBA_VENDOR` extract, the approved key map as an input, and a `key_map` step from the old number (`VENDOR`) to the new one (`PARTNER`).

![The flow: ZARIBA_VENDOR through the approved key map](/img/data-migration/customizations/31.png)

The preview runs on the migration's computer and accounts for every row: in, out, left out and rejected, each rejection with its cause. Here all 13 rows were rejected, because none of the Ariba-linked suppliers has a new number: the 24-month rule cut every one of them. That is a business question for purchasing: either they are inactive, or activity in Ariba should count and the rule needs an exception.

![Every row accounted for](/img/data-migration/customizations/32.png)

![Rejected, with the cause](/img/data-migration/customizations/33.png)

## A decision the business hasn't made: a switch

The flow's result is a question only purchasing can answer, so it becomes a **switch** (**Flows › Switches**): its options, an owner (Milo) and a due date. A build that depends on it waits until the owner decides.

![The switch, with its owner and due date](/img/data-migration/customizations/35.png)

## Logic no step covers: a SQL capability

Purchasing wants the list of Ariba IDs whose supplier doesn't move. That is a small piece of SQL, packaged as a **capability** (**Flows › Capabilities**): a manifest (inputs, output), one `SELECT`, and worked examples, small input tables with the expected output. The examples run twice on the migration's computer; a version whose examples fail, or answer differently twice, can't be submitted.

![The capability, submitted with its examples passing](/img/data-migration/customizations/36.png)

### Write the code where it runs

The code is written in a code editor linked to the migration's computer, where the step will run. The line above the code says what runs it, here DuckDB 1.5.6; open it for the rules every step follows. As you type, or with **Ctrl+Space**, the editor completes:

- for SQL: the step's tables (the manifest's inputs) and their columns, the parameters as `getvariable('name')`, and the DuckDB functions the computer has;
- for Python: the inputs inside `inputs['…']`, the parameters inside `params['…']`, the columns inside a row's `['…']`, and the modules a step can import (the standard library and `duckdb`).

![The editor completes a column of the step's input table](/img/data-migration/customizations/40.png)

**Check and run the worked examples on the computer** checks the draft there before you save it. SQL is bound against tables shaped like the manifest's inputs, so a table or column that doesn't exist is marked where it is, with DuckDB's own message. Python is compiled, and an import the computer doesn't have is marked. A parameter the manifest doesn't declare is a warning.

![A misspelt column, marked in the code](/img/data-migration/customizations/41.png)

A draft with no errors runs its worked examples on the computer, twice, and shows the rows each returns.

![The worked example passes, with the row it returns](/img/data-migration/customizations/42.png)

Another member with the Data Migration role reviews the code and approves it; its developer can't.

![Milo reviews and approves the SQL](/img/data-migration/customizations/37.png)

Python works the same way, for logic SQL can't express: here a check that each Ariba ID follows the `AN`-number format, with examples for a good, a malformed and a blank ID. `run(inputs, params)` returns rows, each carrying the lineage of the rows it came from.

![A Python capability with its examples passing](/img/data-migration/customizations/38.png)

## Proving totals: a reconciliation

A **reconciliation** (**Flows › Reconciliations**) totals two sides at one grouping and compares them within a tolerance, on the migration's computer. Here a flow totals Harbor's customer open items per company code, currency and debit/credit, and the reconciliation checks those totals against the extract itself, at tolerance 0. Its source side may not read custom code: a check is independent of what it checks. It passed over all four groups, and was signed off.

![The reconciliation, passed and signed off](/img/data-migration/customizations/39.png)


## The evidence pack

**Flows › Evidence** puts what an auditor asks for into one file: approved flows and capabilities with their code, approvals, worked examples, row accounting of the builds, reconciliations, digests and replays. This mock's pack holds the approved table definition; the Ariba flow is still a draft, so it isn't in it yet.

![The evidence pack](/img/data-migration/customizations/34.png)

## Other ways to extend

What this run didn't need is there for the requirements it doesn't cover:

- **Uploaded tables** for data that exists only as a spreadsheet.
- **Flows** for scope that depends on other objects (join, match, filter, aggregate), and steps that branch on a switch.
- Sign-off of reconciliations, freeze at sign-off and replay, for finance and the auditors.

## In short

| When the requirement is… | Use |
|---|---|
| a custom field | the Dictionary read with the bundle, and a mapping |
| a table no extraction program reads | a project table definition, approved by a reviewer with the Data Migration role and a lead |
| a second company | the consolidation extract, conflicts, the org mapping, and a key map per source |
| a field that maps differently per source | value maps by source, confirmed by the owner |
| a rule | cases the build can run, not words |
| a target configured its own way | Preload Readiness's target checks, then the Cockpit's simulation |
| references to renumbered records | a flow with the approved key map as an input |
| proof that the load is right | Postload Validation against the build, the postload gate, and the evidence pack |
