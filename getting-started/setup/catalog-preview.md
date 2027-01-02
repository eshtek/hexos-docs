---
title: Set up HexOS on a newer TrueNAS version
description: Choose whether to connect an existing TrueNAS server to HexOS before HexOS has approved its installed version.
published: true
date: 2026-12-14T23:00:00.000Z
tags: getting started, setup, truenas, app catalog
editor: markdown
dateCreated: 2026-12-14T23:00:00.000Z
---

# Set up HexOS on a newer TrueNAS version

If you installed HexOS from the TrueNAS app catalog, the app may say **Use a newer TrueNAS version**. This means your server already runs a release newer than the ones HexOS has approved. Some HexOS features may not work as expected on that release.

> **Info:** HexOS does not officially support the TrueNAS 26 beta yet, although some people run it.
{.is-info}

> **Info:** To check whether your TrueNAS version is new enough, open **Activity** in HexOS. If it shows **Server is healthy**, the server is running a new enough TrueNAS version.
{.is-info}

You can leave the app installed and wait for HexOS to approve your version. You can also continue with the warning. You can keep your current TrueNAS installation either way.

## Allow setup for your installed version

1. Sign in to TrueNAS as an administrator. Open **Apps** and select the installed **hexos** app. Under **Application Info**, click **HexOS** to open its setup page.

   <details>
   <summary>HexOS in the installed app's information panel</summary>

   ![Application Info for hexos with the HexOS button beneath the app details](/catalog-preview/open-hexos.png){.medium .framed}

   </details>

2. Read the warning on the setup page. If you want to continue, copy the command shown for your server. Leave the setup page open.

   <details>
   <summary>Warning and command for the installed version</summary>

   ![HexOS offering setup on a newer TrueNAS version and showing the command for that version](/catalog-preview/preview-offer.png){.medium .framed}

   </details>

3. In the TrueNAS tab, find **Workloads** on the installed **hexos** app. Under **Containers**, click the **Shell** icon beside the running **hexos** container.

   <details>
   <summary>Shell icon beside the HexOS container</summary>

   ![Workloads card with the Shell icon highlighted beside the running hexos container](/catalog-preview/open-shell.png){.medium .framed}

   </details>

4. Paste the command into **Container Shell** and press the Enter key. The message **Saved your choice** confirms that you allowed setup for this server and version. Return to the HexOS setup page.

   <details>
   <summary>Confirmation in the HexOS container shell</summary>

   ![Container Shell showing the version-specific command and the reply that the choice was saved](/catalog-preview/allow-version.png){.medium .framed}

   </details>

## Restart if HexOS asks

If you see **Claim this server**, skip ahead to [Claim your server](#claim-your-server).

1. If the page says **Restart your server to continue**, choose a time when you can interrupt your apps, transfers and virtual machines. HexOS waits for you to restart the NAS.

   <details>
   <summary>HexOS asks for a server restart</summary>

   ![HexOS explaining that the server needs a restart before it can be claimed](/catalog-preview/restart-needed.png){.medium .framed}

   </details>

2. In the TrueNAS top bar, open the power menu and click **Restart**. In the confirmation window, click the **Confirm** checkbox, then click **Restart**. Wait for TrueNAS and your apps to start.

   <details>
   <summary>TrueNAS restart confirmation</summary>

   ![Restart dialog with the Confirm checkbox selected and the Restart button available](/catalog-preview/confirm-restart.png){.medium .framed}

   </details>

## Claim your server

1. Return to the HexOS setup page. When **Claim this server** appears, click it. Sign in to your HexOS account if prompted. The Command Deck opens setup for the server you selected.

   <details>
   <summary>Claim button on the connected server</summary>

   ![Claim this server button on the HexOS app setup page](/catalog-preview/claim-server.png){.medium .framed}

   </details>

2. On **Server basics**, select your **TrueNAS admin account** and enter its **Admin password**. Click **Continue**.

   <details>
   <summary>TrueNAS account and password in Server basics</summary>

   ![TrueNAS admin account selector and Admin password field in the Command Deck](/catalog-preview/server-basics.png){.medium .framed}

   </details>

3. Wait for **Your server is ready!**, then click **Go to the dashboard**. You can open **Activity** on the dashboard to see the compatibility warning.

   <details>
   <summary>Server setup is complete</summary>

   ![HexOS showing the completed installation and the Go to the dashboard button](/catalog-preview/server-ready.png){.medium .framed}

   </details>

   <details>
   <summary>TrueNAS compatibility warning in Activity</summary>

   ![Activity explaining that the server is running an unsupported version of TrueNAS](/catalog-preview/activity-warning.png){.medium .framed}

   </details>

## If setup stops

- If the page says **TrueNAS version not supported** and shows no command, this installation cannot offer the preview. You can keep using TrueNAS. Send your TrueNAS version and a screenshot of the message to [HexOS support](mailto:support@hexos.com) if you expected the option.
- If **Shell** is locked, ask the TrueNAS administrator who manages apps and has web shell access to complete the approval.
- If your server does not appear in the Command Deck after you click **Claim this server**, click **Having problems?** Check that the server is online and your computer is on the same local network. Reopen the HexOS setup page. [Restart the server](#restart-if-hexos-asks) only if you see **Restart your server to continue**. If you see **Check the connection**, [follow the connection steps](#check-the-connection-after-a-restart).
- If the page says **TrueNAS connection unavailable** after you restarted, send [HexOS support](mailto:support@hexos.com) your TrueNAS version and a screenshot of that message. Leave passwords out of the screenshot.

### Check the connection after a restart

If the setup page says **Check the connection**, check that your server has internet access. If the message persists after TrueNAS has finished restarting, you can restart just the HexOS app.

1. In **Apps**, find the **hexos** row. Under **Controls**, click **Stop**. Wait for **Stopped**.

   <details>
   <summary>Stop control for the running HexOS app</summary>

   ![Installed Apps row for hexos with the Stop icon highlighted](/catalog-preview/stop-app.png){.medium .framed}

   </details>

2. In the same row, click **Start**. When the app shows **Running**, reopen its setup page from **Application Info**.

   <details>
   <summary>Start control for the stopped HexOS app</summary>

   ![Installed Apps row showing Stopped and the Start icon](/catalog-preview/start-app.png){.medium .framed}

   </details>

For the regular catalog setup, see [Install HexOS from the TrueNAS app catalog](/blog/2026-11-24-truenas-app-catalog#how-to-install-it).
