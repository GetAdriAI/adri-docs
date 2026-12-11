---
title: Customizations and unique requirements
description: How the Data Migration Workbench handles what no standard tool foresees — custom fields and tables, scoping by other objects, business switches, a second source, project-specific analyses and code — told through one migration with many unusual requirements.
---

# Customizations and unique requirements

No two migrations are alike. Every company has its own custom fields and tables, rules that only make sense in its business, data that lives outside SAP, and decisions only its people can make. A tool that handles only the standard path pushes all of that into side spreadsheets and one-off programs, and with it goes the evidence of what was decided.

The workbench takes another route. Most "unique" requirements turn out to be combinations of a few general concepts: **datasets**, **flows** made of steps, **parameters and switches** that people decide, **reconciliations**, and **load methods**. What those cannot express is added on an **extension ladder**, up to SQL and Python that run on the migration's own computers. Each extension is approved like any other decision, and its results are auditable like any built-in step.

This page tells that through one migration with many unusual requirements.

## The story: Northwind Foods and Harbor Provisions

**Northwind Foods**, the food manufacturer of this guide, moves from SAP ECC (ED8) to S/4HANA (E81). Halfway through planning it acquires **Harbor Provisions**, a seafood distributor on its own ECC client. Harbor's data must land in the same S/4HANA system on the same go-live date. The business brings a list of requirements:

| # | Requirement | Where it lands in the workbench |
|---|---|---|
| 1 | Harbor's suppliers carry a halal and organic certificate in a custom field (`LFA1-ZZCERT`, `LFA1-ZZCERT_TO`); it must survive | [Custom fields](#custom-fields-that-must-survive) |
| 2 | Supplier audits live in a custom table, `ZNW_SUPPLIER_AUDIT`, no extraction program knows | [Tables the kit doesn't read](#tables-and-files-the-kit-doesnt-read) |
| 3 | The list of recall-critical cold-store equipment exists only as a spreadsheet | [Tables the kit doesn't read](#tables-and-files-the-kit-doesnt-read) |
| 4 | Customers move only if they had an order or an open item in the last 24 months, in either company | [Scope by other objects](#scope-that-depends-on-other-objects) |
| 5 | Batches that expire before go-live don't move | [Scope by other objects](#scope-that-depends-on-other-objects) |
| 6 | Corrective maintenance history moves for recall-critical equipment only, three years, without costs | [Scope by other objects](#scope-that-depends-on-other-objects) |
| 7 | The prior year's ledger moves as monthly totals, the current year in full | [Reshaping records](#reshaping-what-a-record-becomes) |
| 8 | Only the latest temperature reading per cold-store measuring point moves | [Reshaping records](#reshaping-what-a-record-becomes) |
| 9 | Harbor sells fish by the case; Northwind's S/4HANA sells by the kilogram | [Reshaping records](#reshaping-what-a-record-becomes) |
| 10 | Open sales orders: reprice in S/4HANA, or carry the ECC prices? Sales hasn't decided | [Business switches](#decisions-the-business-hasnt-made-yet-switches) |
| 11 | Harbor's plant `1000` and Northwind's plant `1000` are different plants; payment term `Z030` means 30 days in one company and 45 in the other | [Two sources become one](#two-sources-become-one) |
| 12 | The same supplier exists in both companies under different numbers, and the two companies' supplier numbers collide | [Two sources become one](#two-sources-become-one) |
| 13 | Purchasing wants to see stale purchase orders before deciding what to close in ECC | [Logic no step covers](#logic-no-step-covers-sql-and-python) |
| 14 | Harbor keeps allergen statements as free text; S/4HANA needs them as classification values | [Logic no step covers](#logic-no-step-covers-sql-and-python) |
| 15 | Kept supplier numbers must fit the target's number ranges; and a quality team keeps changing S/4HANA customizing during the mocks | [The target's side](#the-targets-side) |
| 16 | Quality notifications have no Migration Cockpit object; credit limits must load after open items; maintenance scheduling switches on only after the load | [The target's side](#the-targets-side) |
| 17 | Finance signs off every stock and ledger balance, and the external auditor wants to see how custom code was controlled | [Proving it](#proving-it-to-finance-and-the-auditors) |

None of these needed a change to the workbench. Each became either data, a step, a decision or, three times, a small piece of approved code.

## The extension ladder

Every gap is closed on the lowest rung that can close it:

| Rung | What | Written by | Example from the story |
|---|---|---|---|
| **L0** | data: an uploaded table, a parameter, a value map | the business, an analyst | the recall-critical equipment list |
| **L1** | an **expression** in a step | an analyst | "expires before the reference date" |
| **L2** | a **SQL step** (DuckDB SQL) | the data team | stale purchase orders |
| **L3** | a **Python step** | the data team | allergen statements to classification values |

Everything is computed on the **computers assigned to the migration** (**Flows › Compute**), never in your browser and never on Adri's servers. SQL and Python run there isolated: no network, no secrets, no clock (the reference date is a parameter) and no randomness, so the same inputs always give the same result.

## Tables and files the kit doesn't read

**The custom table (requirement 2).** The extraction kit reads the standard tables of each object; `ZNW_SUPPLIER_AUDIT` is Northwind's own. A member of the data team adds it as a **project table definition** (**Flows › Extraction catalog**): the table, its key and identity fields, and how to select it. Here that's by the keys of a table already read: the audits of the suppliers in `LFA1`. The definition is a reviewed change. Its author can't approve it; the lead approves it before it runs against a production client. From then on, **Extract Master Data** reads the table with the rest, and its rows are a dataset like any other.

The lead also selects which **kit families** the migration needs at all. Northwind has no service management, so nobody is asked for inputs it will never use.

**The spreadsheet (requirement 3).** Maintenance keeps the recall-critical equipment in Excel. Someone uploads it under **Extracts › Upload a table**, as a table of the project's own (`CRITICAL_EQUIPMENT`), with its key field and a note on where it came from. The workbench checks it like an extract: rows against the count stated, no blank or repeated keys. A flow can then read it like any SAP table.

The same path takes a whole object that only exists as an export, such as Harbor's legacy cold-store system. Records from an uploaded file never count as evidence of activity: a rule that needs "last activity" on such records is inconclusive, never "old".

## Custom fields that must survive

**Requirement 1.** Harbor's certificate fields are a customer append on the supplier table.

1. **Find them.** **Readiness › Conversion readiness** lists the custom (`Z`/`Y`) fields of the standard tables the migration moves, with how many records fill them. Fields nobody fills don't need a decision.
2. **Read them.** The extraction programs read the ABAP Dictionary with each bundle, appends and custom fields included, so the custom fields arrive with the records.
3. **Map them.** S/4HANA got matching fields on the business partner (a customer extension done by the functional team). In **Decide what moves**, the mapping for the extended template maps `LFA1-ZZCERT` to the target field, like any other mapping, and is approved by the domain owner.
4. **Load them.** The standard Migration Cockpit template has no column for a customer field. The supplier object's load method is therefore a **custom template**: the Cockpit object extended for the new fields (in LTMOM), and the workbench writes the load file in that template's shape. It refuses to build when a mapped field has no source column, rather than writing an empty one the load would accept.

The same holds for Harbor's material numbers, which some custom tables store in 18 characters: Conversion readiness lists material number fields of custom tables shorter than S/4HANA's 40.

## Scope that depends on other objects

A disposition rule decides from the record's own fields. These three requirements need more, so each becomes a **flow**: a graph of steps from inputs to the target. You open it under **Flows › Flows**, start from an object's default flow, and add steps. The editor checks every step's columns before it runs. **Preview** builds it on a computer and shows, per step, rows in, out, left out and rejected.

**Active customers (requirement 4).** The flow takes the customers of both sources and keeps those that appear in the built open items or open sales orders (**match**), or whose last order falls within the window (**filter**). The 24 months are a parameter the domain owner approves; the flow's author doesn't decide them.

**Expiring batches (requirement 5).** A **filter** with an expression: keep the batch when its shelf-life expiration date is after the reference date. Batches that fail it aren't silently dropped. They are listed as *left out* with the step that left them out, so the quality team can check the list.

**Corrective history (requirement 6).** Orders are joined to their equipment (**join**, expecting exactly one match), kept when the equipment is on the uploaded `CRITICAL_EQUIPMENT` list (**match**) and within three years (**filter**). Then the cost fields are blanked (**clear**) and the history flag set (**set**).

Every step guarantees the same things, whoever wrote it:

- **Every row is accounted for.** Rows in equal rows out plus left out plus rejected, at every step. A join that finds no match, or two where one was expected, rejects the row with its cause.
- **Every built row knows where it came from.** Its source keys travel with it, through totals too.
- **Amounts stay in their currency.** A total never adds euros to dollars, or kilograms to cases; the flow is refused before it runs.

## Reshaping what a record becomes

**Prior year as monthly totals (requirement 7).** The ledger object gets two **contributions**: the current year in full, and the prior year through **unpivot** (the period columns of the totals table into one row per period) and **aggregate** (per account, company code, profit center, period and currency). The target is the union of its contributions. A row two contributions both produce is a finding, never a double load.

**The latest reading (requirement 8).** A **window** step keeps the latest reading per measuring point.

**Cases to kilograms (requirement 9).** The order items are joined to Harbor's unit conversions, and a **derive** step computes the quantity in kilograms with an expression. Items whose material has no conversion are rejected with that cause, not loaded with the wrong quantity.

## Decisions the business hasn't made yet: switches

**Requirement 10.** Sales can't yet say whether open orders are repriced in S/4HANA or carry the ECC prices. The data team doesn't wait, and doesn't guess.

A **switch** (**Flows › Switches**) names the decision and its options (*reprice*, *carry the ECC prices*) and has an owner and a due date. The sales-order flow **branches** on it: under *reprice* the price fields are cleared and the pricing conditions don't contribute; under *carry* they do. Both arms are built and previewed. Until the owner decides, the sales orders don't build, and readiness names the missing decision.

## Two sources become one

**Org units (requirement 11).** On **Setup › Org structure**, each source's units are mapped into the one target structure: Harbor's plant `1000` becomes target plant `HP10`, and its company code merges into a new one. The workbench checks the mapping as a whole: a plant's target must belong to its company code's target. Every org field of every object reads this one mapping.

**Code values.** Under **Conflicts › Configuration and code values**, `Z030` is mapped per source: to a 30-day term from Northwind, to a 45-day term from Harbor.

**Duplicates and colliding numbers (requirement 12).** **Analyse Consolidation Conflicts** finds suppliers that are the same business across both sources (tax number, bank account, address, name), and the owner chooses the surviving record under **Conflicts › Master data identity**. **Analyse Number Ranges** projects both sources into the business partner namespace and counts the collisions. The owner decides per range: keep, offset or renumber. The decision creates **key maps**, and every object that refers to a supplier (open items, purchase orders) reads the new keys from them. See [Decide what moves](./decide-what-moves.md#how-numbers-move-number-ranges).

## Logic no step covers: SQL and Python

Three requirements needed code. Code is allowed, including for ledger data, and is controlled like the decisions around it. It is packaged as a **capability** (**Flows › Capabilities**) with:

- a manifest: inputs, parameters with bounds, outputs;
- **worked examples**: small input tables with the expected output, run twice on every version. A version whose examples fail, or that answers differently twice, can't be submitted.

**Stale purchase orders (requirement 13).** An L2 SQL **method**: open items with no goods receipt or invoice for *n* months (a parameter between 3 and 60), per buyer and plant. Its result is a brief with two options for the owner: **close in the source**, which creates an action with the worklist for the buyers, or **migrate as an exception**. Each new extraction measures the worklist again until none remain.

**Allergen statements (requirement 14).** An L3 Python **step**: it reads Harbor's free-text allergen notes and returns the classification values S/4HANA needs. Statements it can't read with confidence aren't guessed: they are left out by the step and listed for quality to classify.

An agent may draft a capability from a description or from the strategy document. A person submits it and becomes its developer. Then:

- **Another member with the Data Migration role reviews and approves the code.** The developer never can.
- **The owner of the target approves using it there.** For a target that must reconcile to the ledger, the lead approves too.
- **A new version is a new approval.** Flows keep the version they were approved with until their owner moves them.
- **Sharing is opt-in.** The developer may share it with the customer's other migrations, which approve it again for their own use. A capability that proves general is taken into Adri's own library as a built-in step.

## The target's side

**Will the target accept it? (requirement 15).** Harbor keeps its supplier numbers. Before anyone decides that, **Analyse Number Ranges** asks S/4HANA, with SAP's own checks, whether it accepts each kept number. **Preload Readiness** asks again before the load, for numbers and for every coded value of the load files. A refusal is fixed at its cause, or its risk is accepted by an owner and co-signed by the lead. See [Check that the target accepts the load files](./load-and-validate.md#check-that-the-target-accepts-the-load-files).

**Changes made in the target.** When the quality team adds an inspection type in S/4HANA, or someone corrects records after a mock, they record it as a **measure** on the domain's **Target changes** tab. Postload Validation then explains the differences it causes instead of opening discrepancies. It also flags a measure that makes an approved mapping out of date. See [Record what you changed in the target](./load-and-validate.md#record-what-you-changed-in-the-target).

**How each object loads (requirement 16).** Under **Flows › Load side**:

| Need | Setting |
|---|---|
| Quality notifications have no Cockpit object, and there are 30 of them | load method **manual entry**: the build writes a worklist with every target value, assigned as an action to its owner. Postload Validation checks the entered records like loaded ones. The workbench proposes this method for low volumes and says why. |
| Credit limits only after open items and orders | **loads after**, on top of the order the references give. A cycle is refused. |
| Maintenance scheduling switches on only after the last completion dates are in | an **after-load step**: an action with an owner, closed only when a reconciliation reads it back from the target |
| Harbor has no rebate agreements | **confirmed empty**: the extracts' zero count is the evidence, the owner signs it, and a later extraction that finds rows reopens it |
| Open orders must be closed in ECC first | **before-load steps** with worklists, measured on each extraction until none remain, or accepted by the owner with the reason |

## Proving it to finance and the auditors

**Requirement 17.** Custom code is acceptable to auditors when the result can be shown complete and accurate *whatever the code does*:

- **Reconciliations** (**Flows › Reconciliations**) compare two sides at a grouping, with a tolerance per currency or unit: stock to the stock accounts per valuation class, the trial balance per company code and account. A reconciliation's source side may not read the custom code whose output it checks. **Finance signs off** each result; a result with differences is signed only with their explanation, and running it again needs a new sign-off.
- **Freeze at sign-off.** When a mock is signed off, its versions are frozen. A change after that needs the lead and re-runs the affected reconciliations.
- **Replay.** Any build can be re-run from its stored inputs and gives the same digest.
- **The evidence pack** (**Flows › Evidence**), exported per mock and for cutover:
  - flows, parameters and capability versions with their code;
  - approvals;
  - worked examples and their results;
  - row accounting per target;
  - reconciliations and sign-offs;
  - replay results.
- **Rehearsals** (**Flows › Rehearsals**) set each mock next to the one before, so growing confidence is something to read, not to claim.

## Starting from the strategy document

Northwind's migration strategy was a deck long before the workbench was set up. **Import Migration Strategy** (**Flows › Strategy**) reads it and posts drafts, each remembering its line in the document:

- the approach per object;
- flows and their contributions, load methods and order;
- switches with their owners;
- planned reconciliations;
- capability drafts for the custom logic it implies;
- the tables still to extract;
- open points as actions.

The lead and the owners then decide the drafts like any other. Nothing the agent proposes is approved until a person approves it.

## In short

| When the requirement is… | Use |
|---|---|
| data that isn't in an extraction program | a project table definition, or an uploaded table |
| a custom field | the Dictionary read with the bundle, a mapping, a custom template |
| "only the records that…" | a flow: filter, match, join, with parameters the owner approves |
| a different shape (totals, latest, converted units) | aggregate, unpivot, window, derive |
| a decision the business hasn't made | a switch, and a branch in the flow |
| two sources | the org mapping, code mappings, survivors, number ranges and key maps |
| a question specific to the project | a custom method, with options that create actions or exceptions |
| logic nothing else covers | a SQL or Python capability, with worked examples and a second person's approval |
| something the target must accept, or that changed in the target | target checks, accepted risks, measures |
| proof | reconciliations with sign-off, freeze, replay and the evidence pack |
