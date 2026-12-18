---
title: Landscapes
description: Bring a domain to another SAP landscape without designing a unified data model first; the workbench works out the differences.
---

# Landscapes

A domain starts in its **home landscape**: the SAP system it was set up from. When the same master data must also live in another landscape (a new SAP S/4HANA system next to SAP ECC, or another S/4HANA release), you **promote** the domain there. You don't design a common data model first: the workbench reads both systems and works out the differences itself. People review what it found and decide the rest.

> In every screenshot, the red box shows where to focus.

You need the **Master Data Architect** role and your own SAP connection to both systems. Northwind promotes **Supplier Master** from ED8 (SAP ECC 6.0) to E81 (SAP S/4HANA 2023).

## 1. Run the landscape analysis

1. Open the domain and its **Landscapes** tab.
2. Under **Promote to another landscape**, choose the landscape system and how the domain is kept there:
   - **reference**: the workbench reads the records there and compares them;
   - **posted**: the workbench posts requests there too;
   - **replicated**: SAP moves the data itself (for example with DRF or ALE).
3. Select **Run the landscape analysis**.

![Promote Supplier Master to E81](/img/master-data/landscapes/1.png)

The analysis reads both systems through your connections; nothing changes in SAP. It compares the dictionaries, checks SAP's release changes, collects the codes and org units your records use, and works out how records would post there.

## 2. Review the binding

The result is a **binding**: a draft of how the domain maps to the other landscape. Its summary says what the workbench found:

- **Fields**: here, all 33 fields exist on E81 with the same type.
- **Values**: 77 of the 150 values ED8's suppliers use exist on E81 as well.
- **Posting there**: on S/4HANA, a supplier is a business partner with the supplier role, posted through SAP's own interface; the business partner authorization objects apply as well.
- **Interfaces**: whether an ALE model, a DRF replication model or a PI/PO interface already moves suppliers between the two systems.

![The binding to E81](/img/master-data/landscapes/2.png)

Below the summary, every value used in the home system that doesn't exist on the other side is listed by kind: company codes, purchasing organizations, industries, purchasing groups, account groups, currencies, payment terms. For each one, choose its counterpart there, or mark it as not carried. Northwind maps company code 3000 and purchasing organization 3000 to 1710 on E81. Select **Save decisions** as you go.

## 3. Pair the records

Select **Pair records**. The workbench reads the records on the other side and pairs those that are the same record in both systems. Here, 125 of the 2,000 suppliers read from ED8 were paired with suppliers on E81. A change to a paired record can then be posted to both systems; a record without a pair is skipped where it has none.

The **Bindings** table shows each landscape with its mode, coverage, the number of paired records and the binding's status.

![The binding in the Bindings table](/img/master-data/landscapes/3.png)

## 4. Bind

**Ask to bind** becomes available when every gap is decided: each value is mapped or marked as not carried. The binding then goes for approval like a domain version, from the approvals in the inbox. Once it is bound, requests for the domain follow it: in **posted** mode, a posted record is also posted to the other landscape, with its values mapped.

Next: [Keep in sync with SAP](./keep-in-sync.md).
