---
title: SCIM Provisioning
sidebar_position: 2
---

With provisioning (SCIM 2.0), your identity provider manages your people in Adri:

- **It adds people** when you assign them to the Adri app.
- **It keeps their details up to date.**
- **Its groups give projects and roles.** A group can grant a project role, a persona, a library or a company role.
- **It removes people.** When you deactivate someone or take away their access, every kind of access they had to Adri ends within seconds: web sign-ins, VS Code, access tokens and AI tools.

This guide uses **Okta**. Microsoft Entra ID and other SCIM 2.0 providers use the same base URL and token.

> In every screenshot, the red box shows where to focus.

## Before you start

- Set up [Single Sign-On](./single-sign-on.md) first. Provisioning lives in the same settings page and uses the same identity-provider app.
- Provisioning must be part of your Adri contract. If the page says *"Your Adri contract doesn't include provisioning"*, contact Adri.

## 1. Create a SCIM token in Adri

1. Go to **Project settings › Single Sign-on** and scroll to **Provisioning (SCIM)**.
2. Copy the **SCIM base URL**, then select **Create token**.

![The SCIM base URL and Create token](/img/security-and-access/scim-provisioning/1.png)

3. Copy the token now: Adri shows it only once. If you rotate the token later, the previous one keeps working for 24 hours, so you can update your identity provider without a gap.

![Copy the token: Adri shows it only once](/img/security-and-access/scim-provisioning/2.png)

## 2. Turn on provisioning in Okta

1. Open the Adri app in Okta. On **General › App Settings**, select **Edit**, choose **SCIM** under **Provisioning**, and save.

![Choose SCIM provisioning](/img/security-and-access/scim-provisioning/3.png)

2. On the new **Provisioning** tab, under **Integration**, select **Edit** and enter:

| Okta field | Value |
|---|---|
| SCIM connector base URL | Adri's **SCIM base URL** |
| Unique identifier field for users | `userName` |
| Supported provisioning actions | **Push New Users**, **Push Profile Updates**, **Push Groups** |
| Authentication Mode | **HTTP Header** |
| Authorization (Bearer) | the token from step 1 |

![The SCIM connection settings in Okta](/img/security-and-access/scim-provisioning/4.png)

3. Select **Test Connector Configuration**. Okta should report **Connector configured successfully**. Then save.

![Okta reaches Adri's SCIM endpoint](/img/security-and-access/scim-provisioning/5.png)

4. Under **Provisioning › To App**, select **Edit**, enable **Create Users**, **Update User Attributes** and **Deactivate Users**, and save.

![Let Okta create, update and deactivate people in Adri](/img/security-and-access/scim-provisioning/6.png)

:::note People assigned earlier
Okta pushes people when they are assigned to the app. If you assigned people **before** you turned on provisioning, remove and re-add their group assignment so that Okta pushes them.
:::

## 3. Give groups projects and roles

1. In Okta, on the app's **Push Groups** tab, push the groups you want Adri to know about.
2. In Adri, under **Provisioning › Groups**, each pushed group appears with its people. Choose what it grants, for example **Project role › your project › Context Miner**, and select **Add**.

![Map a group to a project role](/img/security-and-access/scim-provisioning/7.png)

![The group now grants the role](/img/security-and-access/scim-provisioning/8.png)

3. Within a minute, the **People** list shows each person's access.

![Each provisioned person and their access](/img/security-and-access/scim-provisioning/9.png)

Other settings in the same section:

- **Your identity provider manages all access**: for people it provisions, only its groups decide projects and roles. Roles given by hand in Adri are removed.
- **Map groups by name**: a group named `adri:<project>:<role>` grants that role without a mapping here.
- **Accept roles from user attributes**: roles sent as `project:<project ID>:<role>` in a person's `roles` attribute.
- **Give your people Personal projects**: provisioned people also get a Personal project to try Adri on their own.
- **Governance tool access**: tools such as SailPoint can read projects and the roles, personas and libraries they may request. They never see secrets.

People who were added to a project by hand, not by your identity provider, are listed separately. They keep their access until you remove them under **Members**.

## When someone leaves

Deactivate the person in your identity provider, or remove them from the Adri app. Adri receives the change within seconds:

- the person shows as **Removed**, with no access;
- their web sign-ins, VS Code sign-in, access tokens and AI-tool connections stop working.

![A deactivated person is removed from Adri](/img/security-and-access/scim-provisioning/10.png)

Removing someone by hand under **Project settings › Members** ends their access to that project the same way.

## Troubleshooting

**Test Connector Configuration fails.**
Check that the base URL ends in `/scim/v2`, that the authentication mode is **HTTP Header**, and that the token is current. A revoked token, or a rotated one older than 24 hours, is refused.

**A pushed group grants nothing.**
A group grants access only after you map it in Adri (step 3), or when its name follows `adri:<project>:<role>` and **Map groups by name** is on.

**Recent requests**
The bottom of the Provisioning section lists the last requests your identity provider sent to Adri, with their results. Use it to see whether a change reached Adri.
