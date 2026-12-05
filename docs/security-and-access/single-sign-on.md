---
title: Single Sign-On
sidebar_position: 1
---

import {ADRI_URLS} from '@site/src/constants/urls';

With single sign-on (SSO), your company's people sign in to Adri with their work account, through your identity provider (Okta, Microsoft Entra ID, Google Workspace, ADFS, Keycloak and others).

- **You decide who gets in.** Someone you remove in your identity provider can no longer sign in to your company's projects.
- **No Adri passwords.** People type their work email and sign in at your identity provider.
- **It works everywhere Adri does:** on the web, in the VS Code extension, and for AI tools connected to Adri.

This guide uses **Okta** as the identity provider. Other providers work the same way: you create a SAML app with the two values Adri gives you.

> In every screenshot, the red box shows where to focus.

## Before you start

- You need a **team project** where you are the **Project Owner**. Personal projects can't use SSO.
- You need administrator access to your identity provider.
- You need to be able to add a DNS TXT record for your company's email domain.

Nothing changes for anyone in your company until you have tested the sign-in and verified your email domain.

## 1. Start the setup in Adri

1. Open your project, then go to **Project settings › Single Sign-on**.
2. Enter your **company name** and choose **SAML 2.0**, then select **Set up single sign-on**. You become your company's Adri administrator.

![Enter the company name and choose SAML 2.0](/img/security-and-access/single-sign-on/1.png)

3. Adri shows two values for your identity provider: the **ACS URL** and the **Audience URI**. Keep this page open.

![The ACS URL and Audience URI to copy into your identity provider](/img/security-and-access/single-sign-on/2.png)

## 2. Create the SAML app in Okta

In the Okta Admin Console, go to **Applications › Create App Integration › SAML 2.0** and enter:

| Okta field | Value |
|---|---|
| Single sign-on URL | Adri's **ACS URL** |
| Audience URI (SP Entity ID) | Adri's **Audience URI** |
| Name ID format | **EmailAddress** |
| Application username | **Email** |

Under **Attribute Statements**, add:

| Name | Value |
|---|---|
| `email` | `user.email` |
| `first_name` | `user.firstName` |
| `last_name` | `user.lastName` |

:::warning Send the email attribute
Okta sends no attributes unless you add them. Without the `email` attribute, sign-in fails, and Adri tells you to add it.
:::

Finish the app, then assign it to the people or groups who should use Adri. On the app's **Sign On** tab, copy the **Metadata URL**.

![The Metadata URL on the Okta app's Sign On tab](/img/security-and-access/single-sign-on/3.png)

## 3. Connect Adri to Okta

1. Back in Adri, paste the **Metadata URL** and select **Save identity provider**.

![Paste the metadata URL and save](/img/security-and-access/single-sign-on/4.png)

If your identity provider has no public metadata URL, fill in the entity ID, the single sign-on URL and the signing certificate instead.

2. The identity provider now shows **Connected**.

![The identity provider is connected](/img/security-and-access/single-sign-on/5.png)

## 4. Test the sign-in

Select **Test sign-in** and sign in once with your own work account.

![Select Test sign-in](/img/security-and-access/single-sign-on/6.png)

Your identity provider's sign-in page opens.

![Okta's sign-in page for Adri](/img/security-and-access/single-sign-on/7.png)

You come back to the same page, signed in through single sign-on, and the step shows **Tested**. Adri won't let you require single sign-on until this test has passed, so nobody gets locked out.

![The test sign-in has passed](/img/security-and-access/single-sign-on/8.png)

## 5. Verify your email domain

1. Under **Email domains**, enter your company's email domain and select **Add domain**.
2. Add the **TXT record** that Adri shows at your DNS provider, then select **Verify**.

![The TXT record to add at your DNS provider](/img/security-and-access/single-sign-on/9.png)

3. The domain shows **Verified**. From now on, anyone who signs in or signs up with an email on this domain is sent to your company's sign-in.

![The email domain is verified](/img/security-and-access/single-sign-on/10.png)

DNS changes can take a few minutes to appear. If Verify says the record isn't there yet, wait and try again.

## 6. Add people to the project

Go to **Project settings › Members** and add each person's work email. They need no invitation email: they sign in with their work account.

![Add a member by email](/img/security-and-access/single-sign-on/11.png)

![Adri confirms that no invitation email is needed](/img/security-and-access/single-sign-on/12.png)

If you use provisioning (SCIM), your identity provider can add people and give them roles for you. See [SCIM Provisioning](./scim-provisioning.md).

## 7. Choose the sign-in rules

Under **Sign-in rules**:

- **Require single sign-on**: your company's projects accept only single sign-on, with no passwords or email links. Turning it on signs out anyone who signed in another way. VS Code and AI tools connected to Adri ask them to sign in once more. Personal projects are not affected.
- **Let people join on their first sign-in**: anyone your identity provider lets through becomes one of your company's people in Adri. They still see no project until a Project Owner adds them.

![The sign-in rules](/img/security-and-access/single-sign-on/13.png)

When you turn on **Require single sign-on**, Adri tells you how many sign-ins it ended.

![Adri signs out sign-ins made without single sign-on](/img/security-and-access/single-sign-on/14.png)

## How your people sign in

1. Go to <a href={ADRI_URLS.login}>getadri.ai/login</a> and choose **Sign in with single sign-on (SSO)**.

![Choose Sign in with single sign-on](/img/security-and-access/single-sign-on/15.png)

2. Enter your work email and select **Continue**.

![Enter your work email](/img/security-and-access/single-sign-on/16.png)

3. Sign in at your company's identity provider. You land in your company's project.

![Signed in to the company project](/img/security-and-access/single-sign-on/17.png)

**In VS Code:** run **ADT: Sign In to Adri** and sign in with your work email. The same single sign-on opens in your browser.

## Troubleshooting

**"This project requires your company's single sign-on."**
You signed in with a password (for example, to your Personal project) and then tried to open a company project. Sign out, then choose **Sign in with single sign-on (SSO)**.

![A password sign-in can't open a project that requires single sign-on](/img/security-and-access/single-sign-on/18.png)

**"Ask your administrator for access."**
Your identity provider let you in, but you aren't a member of any of your company's Adri projects yet. A Project Owner adds you under **Members**.

**The identity provider sends no email.**
Add the `email` attribute statement to your SAML app (see step 2).
