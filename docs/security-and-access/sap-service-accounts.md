---
title: SAP Service Accounts
sidebar_position: 4
---

A **service account** is a shared SAP user, usually a communication or system (type B) user, that Adri signs in to SAP with when no person's own connection should be used.

You choose exactly where each account is used:

- **Background jobs started by chosen members**: workflow runs (started by hand, on a schedule or after an approval) and approved actions.
- **Custom agents**: everything a chosen custom agent does in SAP.
- **Members without their own connection** to that SAP system.
- **The context engine**: reading only.

An account is used **only where you assign it**.

> In every screenshot, the red box shows where to focus.

## Before you start

- You are an **admin** of the project.
- The SAP system is in your landscape under **Context Engine › Systems**, with its **enabler URL**. Adri uses the enabler to check the account's logon.
- On the SAP system, create the user. Recommended:
  - type **System (B)**, so its password doesn't expire;
  - a role cut for the job. For the context engine, a **display-only** role is enough.

## 1. Add the account

1. Go to **Project settings › SAP Service Accounts** and select **Add account**.

![Add a service account](/img/security-and-access/sap-service-accounts/1.png)

2. Choose the SAP system, give the account a name, and enter the SAP user. Then enter its **password**, or choose **Client certificate** if the user signs in with one.

![The new service account's details](/img/security-and-access/sap-service-accounts/2.png)

Adri stores the password encrypted and never shows it again. Each password has its own encryption key, managed by AWS Key Management Service and tied to your project, and every read is logged.

## 2. Verify the logon

Select **Verify** on the account. Adri signs in to SAP once with it and shows the result.

![Adri signed in with the service account](/img/security-and-access/sap-service-accounts/3.png)

If the SAP user's role doesn't allow it to read its own user record, Verify still confirms the logon but can't show the user type.

## 3. Choose who may use it

Select **Who may use it** and tick where Adri may use the account.

![Choose where Adri uses the account](/img/security-and-access/sap-service-accounts/4.png)

When more than one could apply, Adri decides in this order:

1. The **custom agent's** account, if the agent has one.
2. The account for **background jobs** of the member who started the job.
3. The member's **own connection**.
4. The account for **members without their own connection**.
5. The **context engine's** account, for its reads.

On a SAP system that signs people in per person ([SAP Sign-in](./sap-sign-in.md)), members use their own SAP user, so you can't choose a shared account for members without a connection there.

![On a system with SAP Sign-in per person, members use their own SAP user](/img/security-and-access/sap-service-accounts/5.png)

Save. The account now lists where it is used.

![The account and where it is used](/img/security-and-access/sap-service-accounts/6.png)

## 4. Decide whether workflows may use members' own connections

At the top of the page, **Workflows may use members' own SAP connections** is on by default.

![Workflows may use members' own SAP connections](/img/security-and-access/sap-service-accounts/7.png)

Turn it **off** to make workflow runs reach SAP **only** through service accounts, never through the connection of the member who started them. Members' own chats are not affected.

![Workflows now use only SAP service accounts](/img/security-and-access/sap-service-accounts/8.png)

## When a logon fails

The first time SAP refuses the account's password, Adri marks the account **Logon failed** and stops using it. Repeated failures would lock the SAP user.

To fix it, set the password right in SAP, then select **New secret** on the account, enter the new password, and **Verify** again.

## Changing or removing an account

- **New secret** replaces the password or certificate. Adri never shows the old one.
- The delete button removes the account and all its assignments. Jobs and agents that used it then fall back to the next choice in the order above, or are refused.
- When a member leaves the project, their background-job assignments are removed with them.
