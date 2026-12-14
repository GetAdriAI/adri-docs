---
title: Publish an app
description: Serve a web app from a computer, build a release, publish it to Production through your project's approval flow, and share it.
---

# Publish an app

A computer can serve web apps: a dashboard for your team, a small tool on top of SAP data, or anything else with a web page. Each app gets its own address, and only people signed in to Adri who may open it can reach it. The app never handles passwords: Adri signs people in and tells the app who they are.

An app has three stages:

| Stage | What runs there |
|---|---|
| **Preview** | The app as it is on your computer right now. It changes as soon as you change the files. |
| **Test** | A release you sent **To Test**, for others to try. |
| **Production** | A published release. Publishing can need an approval, depending on your project's [Agent Actions](../agent-actions/index.md) policy. |

A **release** is an unchanging copy of the app's folder. Test and Production always run a release, never the live folder, so what was approved is exactly what runs.

This page follows one example from start to finish: a *Team status* page, built on the computer *agent-tools*, published by the project admin and approved by Lena Lead.

> In every screenshot, the red box shows where to focus.

## 1. Put the app on the computer

Put the app in its own folder under `/work`, for example `/work/apps/team-status`. It must:

- listen on `0.0.0.0` at one port, such as 8080;
- answer a health path, such as `/healthz`, once it is ready;
- have a manifest, `adri-app.yaml`, in its folder, so it can be released.

A minimal manifest for a Node app:

```yaml
name: team-status
runtime: node-20          # or python-3.12
start: node server.js
health: /healthz
build: "true"             # the build command; "true" when there is nothing to build
```

The manifest is also where an app declares the SAP systems, outside hosts, secrets and storage it needs. Everything it declares is shown to whoever approves a release.

Adri tells the app who is looking at it, in request headers:

| Header | Value |
|---|---|
| `X-Adri-User-Name` | The person's name, percent-encoded. Decode it before showing it. |
| `X-Adri-User-Email` | Their email. |
| `X-Adri-User-Id` | Their Adri member ID. |

You can also start from a ready-made app: **Start from a template** on the **Apps** tab.

## 2. Publish the preview

On the computer's **Apps** tab, select **Publish app** and fill in:

- **Name**: it becomes part of the address, here *Team status*;
- **Start command**, **Port** and **Folder it runs in** (relative to `/work`);
- **Health path**.

![The Publish an app dialog, filled in](/img/computers/publish-an-app/1.png)

Select **Publish**. The app appears in the list with its address and state. Only you can open it until you share it.

![The app in the computer's Apps tab](/img/computers/publish-an-app/2.png)

Select **Open** to try it, or **Manage** to open its drawer, with the tabs Status, Access, Releases, SAP systems, Domains and Access log.

## 3. Build a release

In the drawer, open **Releases**, optionally say what changed, and select **Build release**. It packs the app's folder into a release; this can take a few minutes. The release appears under **Releases**, with **To Test** and **Publish**.

![A built release, with To Test and Publish](/img/computers/publish-an-app/3.png)

## 4. Publish to Production

Select **Publish** on the release. If your project's policy needs an approval for publishing apps, nothing changes yet: the Production card says **Waiting for approval**, and a note says who must decide.

![Publishing waits for approval](/img/computers/publish-an-app/4.png)

**See the request** opens the request in **Approvals**.

## 5. Approve it

The approver finds the request in **Approvals › Waiting for you**: *Publish an app release to Production*.

![The publish request in the approver's list](/img/computers/publish-an-app/5.png)

The request shows exactly what will run: the release digest, what changed since the last release, whether the app writes to SAP, the outside hosts it needs, and how many people will be able to open it. The approver can add a comment, then selects **Approve** (or **Deny**, with a reason for the requester).

![The request, with Approve](/img/computers/publish-an-app/6.png)

Who may decide comes from the approval flow in your project's policy; **Who decides** on the request lists them. Once approved, Adri deploys the release within a minute or so. The Production card then shows **Running**, with the release and when it was deployed.

![Production running the approved release](/img/computers/publish-an-app/7.png)

To set who approves app publishing, add a rule for *Publish an app release to Production* in [Agent Actions](../agent-actions/set-up/write-a-policy.md), with an approval flow that names the approvers. Without such a rule, the project's defaults decide.

## 6. Open the app

From now on, the app's address serves the Production release. Signed-in people who may open it see the app, greeted by name:

![The published app, opened by its owner](/img/computers/publish-an-app/8.png)

Anyone else sees that they don't have access:

![Someone without access opening the app](/img/computers/publish-an-app/9.png)

## 7. Share it

In the drawer, open **Access**. You can let:

- **Everyone in the project** view or manage it;
- **Chosen members** view or manage it: pick a member under **Add a member**, select **Add**, and choose **Viewer** or **Manager**;
- **People of the company** view it through your company's own sign-in, without joining the project;
- project members with an **SAP role** view it, checked on the SAP system the app uses.

Select **Save access** when you are done.

![Lena Lead added as a viewer](/img/computers/publish-an-app/10.png)

The next time Lena opens the address, she gets the app:

![The app, opened by Lena Lead](/img/computers/publish-an-app/11.png)

**Access log** shows who opened the app and when.

## Change the app later

Edit the files on the computer: the preview changes straight away. When the change is ready, build a new release and publish it; it goes through the same approval. **Roll back** on the Production card returns to the previous release, and **Stop** takes the stage down.
