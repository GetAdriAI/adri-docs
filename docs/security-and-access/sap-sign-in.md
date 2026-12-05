---
title: SAP Sign-in
sidebar_position: 3
---

SAP Sign-in lets Adri and its agents work in SAP **as each person's own SAP user**, with no SAP passwords to store and no SAP sessions that expire.

It uses principal propagation:

- SAP trusts a **certificate authority** that Adri keeps for your project.
- When someone works through Adri, Adri issues a short-lived certificate for their SAP user.
- SAP signs them in as that user and records it on every change, so your audit trail names the real person, not a shared technical user.

> In every screenshot, the red box shows where to focus.

## Before you start

- You are an **admin** of the project.
- The SAP system is in your landscape under **Context Engine › Systems**, with its HTTPS address. If it isn't there yet, add it with **Add system**: SAP system ID, client, application server, instance number and the enabler URL.

![Add the SAP system to your landscape](/img/security-and-access/sap-sign-in/1.png)

- Someone on your SAP Basis team can change STRUST, the ICM profile and the user mapping on that system (step 2).
- People reach SAP over **HTTPS**. Certificate sign-in doesn't work over plain HTTP.

## 1. Create the certificate authority

1. Go to **Project settings › SAP Sign-in** and, under **Certificate authorities**, select **Create**.

![Create a certificate authority](/img/security-and-access/sap-sign-in/2.png)

2. Give it a name, for example the landscape it serves. Keep the defaults:
   - **Certificate subject** `CN=${sap_user}`: each certificate names the person's SAP user, which is how SAP finds the user.
   - **Certificates last (minutes)**: 10.

![Name the certificate authority](/img/security-and-access/sap-sign-in/3.png)

Adri keeps the authority's key; it never leaves Adri.

## 2. Make SAP trust it

Open **SAP steps** on the new certificate authority. Adri lists exactly what to do on each SAP system, with the authority's SHA-256 fingerprint so your Basis team can check it.

![The SAP steps for this certificate authority](/img/security-and-access/sap-sign-in/4.png)

Download the authority's certificate with the download button in its row.

![Download the certificate authority's certificate](/img/security-and-access/sap-sign-in/5.png)

On each SAP system, your Basis team:

1. **STRUST**: imports the certificate into the **SSL server Standard** PSE's certificate list, and saves.
2. **Profile**: sets `icm/HTTPS/verify_client` to `1` (accept) or `2` (require) on the ICM HTTPS port, then restarts ICM.
3. **Maps certificates to SAP users**:
   - With `login/certificate_mapping_rulebased = 1`: in **CERTRULE**, a rule for the subject `CN=<SAP user>` issued by this authority.
   - Otherwise: in SM30 view **VUSREXTID**, one entry of type **DN** per user, with the subject and this authority as issuer. Under **Certificate for SAP's user mapping**, Adri gives you a certificate for any SAP user to import there. It has no private key, so it can't sign anyone in.
4. **SICF**: checks that the services' logon procedure allows **Logon Through SSL Certificate**. It is in SAP's standard logon order.

## 3. Choose each person's SAP user

Under **People**, pick the SAP system, then enter each member's SAP user and select **Save**.

![Map a member to their SAP user](/img/security-and-access/sap-sign-in/6.png)

Once the first person is mapped, the system shows **Per person**. From then on, members without a SAP user here are refused on connections that use SAP Sign-in. Adri never signs them in as someone else.

![The system now signs people in per person](/img/security-and-access/sap-sign-in/7.png)

If your identity provider sends each person's SAP user (through [SCIM](./scim-provisioning.md)), choose **Your identity provider** under **Where SAP users come from** instead of typing them here.

## 4. Each person switches their connection

Each person, under **My settings › Connections**, adds their connection to the system (**From landscape system**) as usual, then selects **SAP Sign-in** on it.

![The SAP Sign-in action on a connection](/img/security-and-access/sap-sign-in/8.png)

They choose the certificate authority and select **Use principal propagation**. This replaces the connection's stored password.

![Switch the connection to principal propagation](/img/security-and-access/sap-sign-in/9.png)

The dialog then confirms which SAP user they sign in as, after the admin's mapping.

![The connection now signs in as the person's SAP user](/img/security-and-access/sap-sign-in/10.png)

From now on, Adri's agents work in SAP through this connection as that SAP user.

## Good to know

- **SAP's clock matters.** Certificates are short-lived. If the SAP server's clock is far off, SAP sees them as not yet valid or already expired, and sign-in fails with a TLS error.
- **Revoking** the certificate authority (the button in its row) means Adri issues no more certificates from it. Remove it from STRUST too.
- **Service accounts on the same system.** On a system that signs people in per person, members without their own connection can't fall back to a shared [SAP service account](./sap-service-accounts.md). Background jobs, custom agents and the context engine can still use one.
