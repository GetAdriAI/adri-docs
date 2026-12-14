# PI/PO to SAP Integration Suite: new user guide

Use this checklist to go from a new Adri AI account to your first SAP PI/PO-to-SAP Integration Suite migration request.

For the complete illustrated walkthrough, see [Set up PI/PO to Integration Suite migration](https://docs.getadri.ai/integration-suite/set-up/pi-po-to-integration-suite-migration).

## Before you begin

Make sure you have:

- [Visual Studio Code](https://code.visualstudio.com/download) installed;
- the URL and credentials for your SAP PI/PO system;
- an SAP BTP Cloud Foundry technical user that can sign in with a password and does not require multi-factor authentication;
- the Cloud Foundry API endpoint, organization, and space for the target runtime; and
- permission to access the PI/PO interfaces you want to migrate.

## Setup checklist

### 1. Create your Adri AI account

1. [Sign up for Adri AI](https://www.getadri.ai/signup).
2. Complete your user profile.
3. Follow [Use Adri for free](https://docs.getadri.ai/use-adri-for-free) if you need help getting started.

### 2. Create an Adri project

1. Open [Adri projects](https://www.getadri.ai/projects).
2. Create a project for the migration program or landscape.
3. Keep the access, connections, packages, and agent sessions for the migration in this project.

Detailed instructions: [Create a project](https://docs.getadri.ai/project-management/create-a-project).

### 3. Request a free trial

1. In Adri Basecamp, select **Free trial**.
2. Choose the reason for the trial.
3. Enter the requested duration, number of seats, and any useful context.
4. Select **Send request**.
5. Wait until the trial status is **Active**.

You can submit this request directly from the UI; you do not need to email the Adri team. Requests are resolved within 24 hours.

Detailed instructions: [Request SAP Integration Suite access](https://docs.getadri.ai/integration-suite/set-up/request-access).

### 4. Request the SAP Integration Suite Toolkit entitlement

1. Open **Project settings > Entitlements**.
2. Scroll to **Adri packages**.
3. On **SAP Integration Suite Toolkit**, select **Request access**.
4. Add an optional note and select **Send request**.
5. Wait until the entitlement status is **Active**.

The Adri team resolves entitlement requests within 24 hours.

Detailed instructions: [Request SAP Integration Suite access](https://docs.getadri.ai/integration-suite/set-up/request-access#request-the-toolkit-entitlement).

### 5. Install and sign in to Adri AI Foundry

Complete these guides in order:

1. [Install Adri AI Foundry for VS Code](https://docs.getadri.ai/vs-code-extension/install-vs-code-extension).
2. [Open a folder in VS Code](https://docs.getadri.ai/vs-code-extension/open-folder-in-vs-code).
3. [Sign in to Adri AI](https://docs.getadri.ai/vs-code-extension/sign-in-adri-ai).

Use a dedicated workspace folder so that the toolkit and generated integration artifacts remain together.

### 6. Add the SAP Integration Suite Toolkit

1. In Adri AI Foundry, expand **Setup > Packages**.
2. Find the SAP Integration Suite package.
3. Select **Add to Workspace**.
4. Confirm that a green check appears beside the package.

Detailed instructions: [Add the Integration Suite Toolkit](https://docs.getadri.ai/integration-suite/set-up/add-toolkit).

### 7. Connect SAP PI/PO

1. In Adri Basecamp, open **My settings > Connections**.
2. Select **+ PI/PO**.
3. Enter a connection name, PI/PO host URL, username, and password.
4. If the Integration Directory, ESR, and Runtime use different URLs, expand **Advanced: separate service URLs** and enter them.
5. Select **Save connection**.

Detailed instructions: [Connect SAP PI/PO](https://docs.getadri.ai/pi-po/set-up/connect-pi-po).

### 8. Connect SAP BTP Cloud Foundry

First create an authentication profile:

1. On **My settings > Connections**, go to **SAP BTP Connections**.
2. Select **Cloud Foundry technical user** as the authentication profile type.
3. Enter a display name and select or enter the token URL for the subaccount region.
4. Enter the technical user's username and password.
5. Add the identity-provider origin only if you use a custom identity provider.
6. Save the profile.

Then create and validate the target:

1. Select the authentication profile.
2. Select **Cloud Foundry** as the target kind.
3. Enter a display name, Cloud Foundry API URL, organization, and space.
4. Save the target.
5. Select **Validate** and continue only when **Validation passed** appears.

Detailed instructions: [Connect SAP BTP Cloud Foundry](https://docs.getadri.ai/integration-suite/set-up/connect-cloud-foundry).

### 9. Refresh connections in VS Code

1. Return to VS Code.
2. In Adri AI Foundry, expand **BTP** and select **Refresh**.
3. Confirm that the Cloud Foundry authentication profile and target appear under **Synced From Adri**, **Sign-ins**, and **Targets**.
4. In the **Object Tree**, select the connect icon beside the PI/PO system.
5. Confirm that the PI/PO connection status turns green.

You can now [explore PI/PO and work with an agent](https://docs.getadri.ai/pi-po/use/explore-and-develop).

### 10. Link the systems to an agent session

1. Create or open an **Adri Code Agent** session.
2. Select **Link systems**.
3. Enable the PI/PO system.
4. Enable the Cloud Foundry sign-in and target.
5. Apply the selection.
6. Check the linked systems, capabilities, and model shown above the message box.

### 11. Send your first migration request

Describe the source PI/PO interface and the required SAP Integration Suite outcome. For example:

> Extract the batch sales order ICO and migrate it to an iFlow.

Review the agent's proposed work and generated artifacts before deploying them to the target environment.

Detailed instructions: [Migrate a PI/PO interface](https://docs.getadri.ai/integration-suite/use/migrate-pi-po-interface).

## Completion checklist

- [ ] Adri AI account and profile are ready.
- [ ] Adri project is created.
- [ ] Free trial is active.
- [ ] SAP Integration Suite Toolkit entitlement is active.
- [ ] Adri AI Foundry is installed and signed in.
- [ ] SAP Integration Suite Toolkit is added to the VS Code workspace.
- [ ] PI/PO connection is saved and connected.
- [ ] Cloud Foundry profile and target are saved and validated.
- [ ] PI/PO and Cloud Foundry are linked to the Code Agent session.
- [ ] The first migration request has been sent.

## Related links

- [Work with SAP PI/PO](https://docs.getadri.ai/pi-po)
- [Work with SAP Integration Suite](https://docs.getadri.ai/integration-suite)
- [Complete PI/PO-to-Integration Suite setup walkthrough](https://docs.getadri.ai/integration-suite/set-up/pi-po-to-integration-suite-migration)
- [Explore and develop SAP PI/PO integrations](https://docs.getadri.ai/pi-po/use/explore-and-develop)
- [Develop a new SAP Integration Suite integration](https://docs.getadri.ai/integration-suite/use/develop-new-integration)
