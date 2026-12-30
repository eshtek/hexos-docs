---
title: Server did not come back after an update
description: Check the server console and choose the last working TrueNAS version if the updated version cannot start.
published: true
date: 2026-12-10T00:00:00.000Z
tags: troubleshooting, updates, boot
editor: markdown
dateCreated: 2026-12-10T00:00:00.000Z
---

# Server did not come back after an update

The Command Deck can show that your server is offline while TrueNAS is starting. To find out what is happening, check a monitor connected to the server or open its remote console. If an update or startup is still progressing, leave it running. Time offline alone cannot tell you whether an update failed.

If the console shows the usual TrueNAS menu with a web address, the server has started. Open that address in your browser. If TrueNAS opens but the Command Deck still shows the server offline, follow [Connection troubleshooting](/troubleshooting/connection).

## How long should I wait before I restart the server?

We cannot give a safe time limit. Connect a monitor first. If the screen shows that the update or startup is still moving, leave the server running.

If there is no picture and you cannot reach the server, contact [HexOS support](mailto:support@hexos.com) before you cut the power. If you cannot wait, press the power button once, briefly. This asks the server to shut down. Do not hold the button and do not pull the power cable.

> **Warning:** Cutting the power during an update can damage the installation. Keep a separate backup of your files.
{.is-warning}

## Start the last working version

If the updated version fails to start, restart the server and watch for the boot menu. Press an arrow key as soon as it appears to stop the countdown. The menu has one entry for each installed version, with the version number in its name. The version set to start next is at the top, so after an update the new version comes first.

Use the arrow keys to highlight the version that last worked, then press the Enter key. Use the entry named for that version and skip its **Advanced options** entry. If you already started that version, skip to the next section.

<details>
<summary>See the boot menu</summary>

![Boot menu with a HexOS version entry and its Advanced options entry](/installation-guide/first-boot-menu.png){.medium .framed}

</details>

> **Warning:** If you updated to the TrueNAS 26 beta and then started an older version, TrueNAS can end up in an odd state where it does not detect your pools. Restart the server and choose the 26 beta version at the boot menu. TrueNAS then sees the pools again. HexOS does not officially support the TrueNAS 26 beta yet.
{.is-warning}

Wait for the TrueNAS console menu and its web address. If the previous version is missing, it also fails, or you are stuck at an error prompt, take a photo of the message and contact [HexOS support](mailto:support@hexos.com). Leave the drives connected as they are.

## If the update failed because the boot pool is full

An update can fail if the boot pool is running out of space. The new version may then show a `checksum verification failed` error or a kernel panic such as `VFS unable to mount root fs` after the restart, while the older version still starts. To check how full the boot pool is:

1. Start the older version and sign in to the TrueNAS web interface.
2. Open **System** > **Boot**.
3. Click **Stats/Settings** to see how much of the boot pool is used.

## What changes when you use an older version

TrueNAS settings go back to how they were in the older version at the time of the update. Your pools, apps and HexOS data are not affected.

If you changed anything directly in TrueNAS after that point, such as shares, users or scheduled tasks, check that those changes are still there.

## Keep the working version for the next restart

Choosing a version at the boot menu can get you online for one session. Check which version TrueNAS will use after a restart or power outage.

1. Sign in to the TrueNAS web interface at the address shown on the console. Open **System** > **Boot**.
2. Find the version you just started. In the **Active** column, **Now** marks the running version and **Restart** marks the version the server will start next. If no row shows **Restart**, the running version also starts next and you are done.

<details>
<summary>Find the running version in the boot environment list</summary>

![TrueNAS Boot Environments list with Name and Active columns](/troubleshooting/start-after-update/boot-environments.png){.large .framed}

</details>

3. If another row shows **Restart**, click the **Activate** icon (a check mark badge) on the row for the working version. Check **Confirm**, then click **Activate**.
4. Check that the working version still shows **Now** and no row shows **Restart**. You can keep using your server without restarting it again. If the **Activate** icon is missing or the result is different, send HexOS support a screenshot of the boot list before making further changes.

<details>
<summary>See the activation confirmation</summary>

![TrueNAS confirmation dialog with Confirm and Activate](/troubleshooting/start-after-update/confirm-activation.png){.small .framed}

</details>

## Remove failed versions after a failed update

A failed update can leave broken versions in the boot environment list. After the server is running on a working version, you can remove them.

> **Requirement:** Check that the boot pool has free space before you start.
{.is-success}

1. In TrueNAS, open **System** > **Boot**. Click **Scrub Boot Pool**, then click **Confirm & Start Scrub**.
2. When the scrub is done, stay in **System** > **Boot**. Select the failed versions in the list. For example, select `25.10.2.1` and `25.10.3` if those are the ones that failed.
3. Click **Delete** above the list.

The TrueNAS screenshots are from the [TrueNAS boot environment guide](https://www.truenas.com/docs/scale/25.10/scaletutorials/systemsettings/managebootenvironscale/). They are reproduced unchanged under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). Version numbers on your server will differ.
