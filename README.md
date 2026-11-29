# Floating Agent Button for SharePoint (SPFx)

A lightweight **SharePoint Framework (SPFx)** web part that adds a customizable floating chatbot button to a modern SharePoint page and opens any SharePoint-deployed **Copilot Studio** `.agent` file directly in **SharePoint's native right-hand side pane** — without needing the built-in Agent Link web part on the page.

![Floating Agent Button on a published SharePoint page](docs/images/06-published-page-floating-button.png)

## Highlights

- **Native SharePoint side pane** — opens your Copilot Studio agent in SharePoint's built-in sidecar panel.
- **Auto-hides when the side pane is open** — fades out cleanly so it never covers the agent's message input box, and reappears as soon as the pane is closed.
- **Zero-hardcoding configuration** — automatically discovers `.agent` files on the current site (`Shared Documents/Copilot Studio Agents` and `SiteAssets/Copilots`), or accepts any `.agent` sharing link / URL / path.
- **Customizable look, logo & placement** — upload your own custom logo (PNG, JPG, WebP, GIF, or SVG) or use the default icon, choose pill or circular style, custom label, accent color (or inherit site theme), bottom-right or bottom-left placement, and adjustable offsets (defaults to `84px` bottom offset so it sits cleanly above SharePoint's built-in Copilot button).
- **Self-contained package** — `floating-agent-button.sppkg` bundles all client-side assets with `skipFeatureDeployment: true` for one-click tenant-wide deployment.

---

## Download & Install

> **Download the SharePoint app package:** [`floating-agent-button.sppkg`](floating-agent-button.sppkg) (or grab it from the [latest GitHub Release](https://github.com/danieag/spfx-floating-agent-button/releases/latest)).

### Prerequisites
- A Copilot Studio agent deployed to SharePoint (creating a `.agent` file in your site's **Documents → Copilot Studio Agents** folder).
- Permission to upload apps to your **SharePoint Tenant App Catalog** (or a Site Collection App Catalog).

### Step 1: Open the SharePoint App Catalog
1. Go to the **SharePoint Admin Center** (`https://<your-tenant>-admin.sharepoint.com`).
2. In the left navigation, select **More features**, find **Apps**, and click **Open**.

![SharePoint Admin Center — More features → Apps → Open](docs/images/01-admin-center-more-features-apps.png)

### Step 2: Upload & Enable `floating-agent-button.sppkg`
1. Click **Upload** and select `floating-agent-button.sppkg`.
2. In the confirmation dialog, choose **Enable this app and add it to all sites** (recommended) and click **Enable app**.
3. Verify the solution appears as **Enabled** in **Apps for SharePoint**.

![Manage apps — floating-agent-button-client-side-solution enabled](docs/images/02-manage-apps-enabled.png)

### Step 3: Add the Web Part to Your SharePoint Page
1. Open your SharePoint page and click **Edit** (top right).
2. Open the **Toolbox**, scroll to **Advanced**, and select **Floating Agent Button**.

![SharePoint Toolbox — Floating Agent Button under Advanced](docs/images/03-toolbox-floating-agent-button.png)

3. Once added to the page, click **Configure** (or the **✏️ Edit web part** icon).

![Floating Agent Button placeholder on the page in Edit mode](docs/images/04-webpart-added-configure.png)

### Step 4: Pick Your Agent & Style the Button
In the **Floating Agent Button** property pane:
1. Select your agent from **Pick an agent from this site** (or paste a `.agent` sharing link / URL / path).
2. Customize **Button label**, **Button style** (`Pill` or `Circle`), **Screen position**, **Accent color**, **Custom logo (optional)** (upload a PNG, JPG, WebP, GIF, or SVG), and **Bottom / Side offsets** (`84px` bottom offset clears SharePoint's default Copilot icon).
3. Click **Publish changes** (or **Republish**).

![Floating Agent Button property pane configuration](docs/images/05-property-pane-configuration.png)

![Custom logo upload and offset controls](docs/images/05b-property-pane-logo-and-offsets.png)

### Step 5: Use It!
- On the published page, the floating button sits cleanly in the bottom-right corner above SharePoint's default Copilot icon.
- Click it to launch your Copilot Studio agent in SharePoint's native side pane — the floating button automatically hides while the pane is open and returns when you close it.

![Copilot Studio agent open in SharePoint native side pane with floating button auto-hidden](docs/images/07-side-pane-open-auto-hidden.png)

---

## Important Notes & Supportability

- **Preview / Legacy SharePoint API:** This web part launches the native side pane using `WebPartContext.sdks.agents.openAgentInSidecar` (`@microsoft/sp-webpart-base`), which Microsoft currently documents as a preview/legacy API not supported for production environments.
- **`.agent` File Lifecycle:** Microsoft has announced changes to SharePoint `.agent` files (planned disabling around April 2027). Treat this package as a showcase / experimental build.

## Disclaimer

**THIS PACKAGE IS PROVIDED _AS IS_ WITHOUT WARRANTY OF ANY KIND, EITHER EXPRESS OR IMPLIED, INCLUDING ANY IMPLIED WARRANTIES OF FITNESS FOR A PARTICULAR PURPOSE, MERCHANTABILITY, OR NON-INFRINGEMENT.**
