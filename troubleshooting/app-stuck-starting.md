---
title: App stuck starting
description: Update an app that keeps showing Deploying or Crashed, or stop one that stays on Deploying.
published: true
date: 2027-01-01T00:00:00.000Z
tags: apps
editor: markdown
dateCreated: 2026-11-09T00:00:00.000Z
---

# App stuck starting

Sometimes an app shows **Deploying** for a long time, or **Crashed**, and never starts. This page explains one common cause and how HexOS fixes it with an update.

## Why an app gets stuck

An app has two parts. The app's program comes from TrueNAS. The app's files are kept in your folders on the server.

Some apps, such as Nextcloud, can update their own files from inside the app. After that, the files are newer than the program. The app then refuses to start, because it cannot use files from a newer version. It tries again and again, so HexOS shows **Deploying** or **Crashed**.

The fix is to update the app's program to the newer version. HexOS offers this update when one is available.

## Update the app to fix it

1. In the Command Deck, click **Apps**, then click the app.
2. Next to **An update is available**, click **Update now**.

<details>
<summary> Update now on an app that is stuck </summary>

![update-now-stuck-app.png](/app-stuck-starting/update-now-stuck-app.png){.medium .framed}
</details>

3. The dialog says the app isn't starting and that the update often fixes this. Read the restore point line, then click **Yes, update to fix**.

<details>
<summary> Update to fix dialog </summary>

![update-to-fix-dialog.png](/app-stuck-starting/update-to-fix-dialog.png){.medium .framed}
</details>

> **Info:** When the dialog says **A restore point is saved first.**, HexOS saves your app's folders before it changes anything. If the update makes things worse, you can undo it from the app's **Restore points** tab. When it says **No restore point can be saved for this app.**, the update still runs, but there is nothing to undo it with.
{.is-info}

4. The activity list shows **Updating to fix** while the update runs. Wait until it finishes. The app then starts on its own.

<details>
<summary> Updating to fix in the activity list </summary>

![updating-to-fix-activity.png](/app-stuck-starting/updating-to-fix-activity.png){.medium .framed}
</details>

> **Warning:** A stopped app cannot be updated. If the app shows **Stopped**, click **Start** first.
{.is-warning}

## Stop an app that stays on Deploying

If no update is offered, or you want to fix something first, you can stop the app.

1. In the Command Deck, click **Apps**, then click the app.
2. Leave the app's page open. When the app has been on **Deploying** for one minute, a **Stop** button appears. HexOS waits longer if it is still installing, starting or updating the app.
3. While the app still shows **Deploying**, click **Stop**. Wait until the app shows **Stopped**. Its folders and settings stay as they are. If an error appears and the app still shows **Deploying**, click **Stop** again. If it fails again, ask for help with the link at the end of this page.
4. When you have fixed the cause, click **Start**. **Start** can be missing for a moment while HexOS checks the app.

> **Warning:** Some apps need a long time for their first start or after an update, because they prepare their files or database. If you just installed or updated the app, give it time before you stop it.
{.is-warning}

Sometimes the page shows **Start** and **Stop** together. This means that the last start gave up before every part of the app was running. Click **Start** to try again. The app can show **Deploying** during a healthy start too, so give it time. **Stop** comes back only after the start operation ends and the app then shows **Deploying** for one full minute without a break.

## If the update does not fix it

If the app still does not start after the update, the activity list says **Updated, but it still isn't starting**. The app's page then shows a **Get help** button instead of **Update now**, because there is no newer version to try.

The app has a different problem than the one on this page. Click **Get help** to reach the community and the HexOS team.

> **Help:** Ask on the [HexOS Discord](https://discord.gg/DjEp3WRHKz). Say which app it is and what the app's page shows.
{.is-troubleshooting}
