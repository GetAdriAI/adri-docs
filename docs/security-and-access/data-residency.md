---
title: Data Residency
sidebar_position: 5
---

**Project settings › Data Residency** shows where your project's data is kept:

- **Adri's shared database**, the default. Each project's data is kept apart from every other project's, encrypted with keys Adri manages.
- **Your company's own database**, for companies whose contract includes one. All of your company's team projects use it. It sits in the region you agreed with Adri, and it can be encrypted with **your own key**.

Every member of a project can see this page. Your company's Adri admins can ask for a dedicated database and, once you have one, choose how it is backed up and encrypted.

> In every screenshot, the red box shows where to focus.

## What the page tells you

The top of the page says where the data is: in which region, encrypted with whose key, and since when. With a dedicated database, it also lists your company's projects that use it.

With a dedicated database, **What it covers** lists what it holds (conversations, the context engine, your files and documents, and the rest of your projects' work) and what stays in Adri's shared services (sign-in, billing, and usage records).

![Where the project's data is kept](/img/security-and-access/data-residency/1.png)

## Ask for a dedicated database

Your company's Adri admins can ask. For a project that doesn't belong to a company account yet, its Owner or an Admin can.

1. On **Project settings › Data Residency**, select **Ask about a dedicated database**.
2. Enter your preferred region. Tick whether you want to use your own encryption key, or keep the database in your own cloud account, and add a note if you like.
3. Select **Send**.

![Asking about a dedicated database](/img/security-and-access/data-residency/2.png)

Nothing changes yet. Adri contacts you to agree the details. The page shows the date of your request.

## When your data moves

Moving your projects' data into your dedicated database takes a short window. During it:

- every page of your team projects says **"Read-only until *time* while your data moves to your dedicated database."**;
- you can read everything, but changes are refused until the time shown.

Afterwards the page shows your dedicated database, and everything works as before.

## Backups and encryption

Once you have a dedicated database, **Backups and encryption** on the same page shows its settings. Your company's Adri admins can change them, within what your contract allows. Other members see them.

![Backups and encryption](/img/security-and-access/data-residency/3.png)

| Setting | What it means |
|---|---|
| **Keep daily backups for** | How many days of backups are kept. You can restore your database to any moment in this period. Your contract sets the most (up to 35 days). |
| **Backup time (UTC)** | When the daily backup runs, for example `02:00-02:30`. At least 30 minutes. Leave it empty to let Adri choose. |
| **Copy backups to another region** | Keeps a copy of your backups in a second region your contract includes, in case the first region is unavailable. |
| **Keep the final backup after closing** | If your dedicated database is ever closed, Adri keeps one last backup this many days, then deletes it. |

Select **Save**. The card says **Waiting**, then **Applied** once Adri has applied the change, usually within a few minutes. If Adri can't apply it, the card says why.

## Use your own encryption key

You can encrypt your dedicated database with a key your company controls in AWS KMS. Adri can then use your data only while your key allows it.

**Your cloud team** prepares the key:

1. Create a **symmetric** customer-managed key in AWS KMS, **in the same region as your database**. If you copy backups to another region, create one there too.
2. Add the statement shown under **Key policy statement for your cloud team** to the key's policy. Select **Copy** to copy it. It lets Adri's AWS account use the key for your database only. It doesn't let Adri manage or delete the key.

![The key policy statement](/img/security-and-access/data-residency/4.png)

Then **an Adri admin of your company**:

1. Enters the key's ARN (`arn:aws:kms:<region>:<account>:key/<key id>`) under **Your own encryption key**, and the copy region's key if you copy backups.
2. Selects **Save**. Adri checks that it can use the key. If it can't, the card says what to fix.
3. Confirms with **Encrypt with my key**. Adri copies your database under your key: your projects are **read-only** meanwhile, usually for less than an hour, with the time shown on every page. You can still read everything.

Afterwards the page says your data is encrypted with **your own encryption key**.

:::caution
If you disable or delete your key, Adri can no longer reach your data, and neither can your projects, until you enable it again. To change to another key, contact Adri.
:::

## Troubleshooting

- **"Backups can be kept 1 to *n* days under your contract."** The choice is more than your contract allows. Choose a smaller number, or ask Adri to change your contract.
- **"Adri can't use this key yet."** The key policy doesn't include the statement, or the key is in another region than your database. Add the statement, check the region, and save again.
- **"Only your company's Adri admins can change these settings."** Ask one of your company's Adri admins.
- **The card says *Not applied*.** It shows Adri's reason. Adri has been told; save again once the reason is fixed.
