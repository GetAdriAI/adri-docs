---
title: Two routes into SAP
description: Why a rule should pick an action or a kind rather than a single SAP operation.
---

# Two routes into SAP

Agents reach SAP in two ways:

- through **ADT**, the ABAP Development Tools connection; and
- through the **enabler**, Adri's HTTP services installed in your SAP system.

Many changes can be made either way. A dictionary object, for example, can be deleted through the ADT operation "Delete object" **or** through enabler operations such as `adtdelete`. All of them belong to the same action, **Delete SAP development objects**.

- **A rule on the action (or its kind) covers every route,** including operations Adri adds later.
- **A rule on a single operation covers only that exact call, on its own route.** The same change through the other route is not covered, and gets whatever the rest of the policy says: often the default.

> In every screenshot, the red box shows where to focus.

## The editor warns you

When a rule that refuses, asks or waits for approval picks operations on one route only, the editor says which operations it leaves out and what they get instead. Here a rule meant to stop dictionary deletions picks one ADT operation; the 44 enabler operations of the same action fall to the Deletions default, here **Allow**:

![A rule that covers only one route](/img/agent-actions/two-routes-into-sap/1.png)

It offers two fixes:

- **Use the whole action** replaces the operation with its action, so the rule covers every route, now and later.
- **Show its enabler operations** opens them in the picker so you can pick the matching ones too.

After **Use the whole action**:

![The rule now covers the whole action](/img/agent-actions/two-routes-into-sap/2.png)

Allow rules get no warning: an Allow that covers less than you meant can only leave something stricter in place.

## Picking every operation one by one

If you tick every operation of an action one at a time, the rule covers those operations only. An operation Adri adds to that action later would not be covered, so the editor offers **Use the action instead**.

## When to use single operations

- To **allow** one narrow call when the default for its kind is stricter. (An Allow rule never overrides a stricter *rule*; see [How a decision is made](./how-decisions-are-made.md#the-steps).)
- When you really do mean one route only. Keep the warning in mind: the other route gets the default.
