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

## Start the last working version

If the updated version has already failed to start and you are at the boot menu, use the arrow keys to highlight the version that last worked. If the menu groups older versions under **Advanced options**, open that entry first. Press the Enter key on the working version. If you already started that version, skip to the next section.

<details>
<summary>See the boot menu</summary>

![HexOS boot menu with the operating system version and Advanced options](/installation-guide/first-boot-menu.png){.medium .framed}

</details>

Wait for the TrueNAS console menu and its web address. If the previous version is missing, it also fails, or you are stuck at an error prompt, take a photo of the message and contact [HexOS support](mailto:support@hexos.com). Leave the drives connected as they are.

## Keep the working version for the next restart

Choosing a version at the boot menu can get you online for one session. Check which version TrueNAS will use after a restart or power outage.

1. Sign in to the TrueNAS web interface at the address shown on the console. Open **System** > **Boot**.
2. Find the version you just started. In the **Active** column, **Now** means it is running. If it already says **Now/Reboot**, you are done.

<details>
<summary>Find the running version in the boot environment list</summary>

![TrueNAS Boot Environments list with Name and Active columns](/troubleshooting/start-after-update/boot-environments.png){.large .framed}

</details>

3. If a different version is selected for the next restart, choose **Activate** on the row for the working version. Check **Confirm**, then click **Activate**.
4. Check that the working version now shows **Now/Reboot**. You can keep using your server without restarting it again. If the action is unavailable or the result is different, send HexOS support a screenshot of the boot list before making further changes.

<details>
<summary>See the activation confirmation</summary>

![TrueNAS confirmation dialog with Confirm and Activate](/troubleshooting/start-after-update/confirm-activation.png){.small .framed}

</details>

The TrueNAS screenshots are from the [TrueNAS boot environment guide](https://www.truenas.com/docs/scale/25.10/scaletutorials/systemsettings/managebootenvironscale/). They are reproduced unchanged under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). Version numbers on your server will differ.
