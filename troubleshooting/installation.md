---
title: Installation issues
description: USB imaging problems and installer failures
published: true
date: 2026-11-16T12:00:00.000Z
tags: 
editor: markdown
dateCreated: 2026-08-20T18:00:00.000Z
---

# Installation issues

## Finish installing HexOS from the TrueNAS app catalog

If the app says **Use a newer TrueNAS version** before you claim the server, follow [Set up HexOS on a newer TrueNAS version](/getting-started/setup/catalog-preview).

If you claimed your server but HexOS did not finish installing, open the [Command Deck](https://deck.hexos.com) and select your server. If the Command Deck shows an apps storage problem, resolve it first.

Click **Finish installing HexOS**. You can leave the server claimed throughout.

<details>
<summary>Finish installing HexOS in the Command Deck</summary>

![Unavailable server with the Finish installing HexOS button](/troubleshooting/installation/finish-installing-hexos.png){.medium .framed}

</details>

If you do nothing, HexOS finishes the install on its own after about 5 to 15 minutes. It checks your apps storage first, the same as the button does.

While **Installing HexOS** is on screen, leave the server online. Your server opens in the Command Deck when it connects.

<details>
<summary>Installation in progress</summary>

![Installing HexOS message while Command Deck waits for the server](/troubleshooting/installation/installing-hexos.png){.medium .framed}

</details>

If the Command Deck says **Apps aren't running in TrueNAS, so HexOS can't finish installing**, start Apps in TrueNAS first. Then click **Finish installing HexOS** again.

If the Command Deck shows the same error again, send the exact message to [HexOS support](mailto:support@hexos.com).

## Cannot image USB stick with ISO

If you are having trouble creating a bootable USB drive:

1. **Use HexOS Imager**
   - [HexOS Imager](/getting-started/installation/InstallGuide#install-hexos-imager) downloads and verifies the installer for you, then writes it to the USB drive. It is the recommended tool and removes most imaging problems.
   - If you prefer another tool, use [Balena Etcher](https://etcher.balena.io/#download-etcher). Do not use Rufus, which has produced unbootable installers.
   - If HexOS Imager says **This installer could not be verified, so it was not used. You can use the standard installer instead.**, click **Retry**. If it happens again, click **Use the standard installer**. The standard installer needs a monitor and a keyboard connected to the server. See [Install with a monitor and keyboard](/getting-started/installation/InstallGuide#install-with-a-monitor-and-keyboard).

2. **Try a different USB drive**
   - Use a high-quality USB 3.0+ drive (minimum 8GB)
   - Some older or damaged USB drives can cause imaging problems
   - Avoid using cheap or no-name USB drives

3. **Download the ISO again**
   - Sometimes download corruption can cause imaging issues
   - Verify the ISO checksum if provided

## Installation process failures

Installation problems can happen for various reasons:

1. **Hardware compatibility**
   - Check the [system requirements](/getting-started/overview#system-requirements)
   - Ensure your hardware is on the supported hardware list
   - Disable any hardware features that might interfere (virtualization, secure boot)

2. **Corrupted installation media**
   - Re-create your USB installation drive with a fresh ISO download
   - Try a different USB port (preferably USB 2.0 for compatibility)

3. **Memory issues**
   - Run a memory test (memtest86+) if the installer crashes
   - Try installing with minimal RAM configuration

## Problems when you install from your browser

These apply when you started your server from the installation USB and install from [deck.hexos.com](https://deck.hexos.com). The steps are in [Set up from your browser](/getting-started/installation/InstallGuide#set-up-from-your-browser).

1. **Your server is not listed**
   - Wait a few minutes after you turn the server on. Check its ethernet cable and your internet connection.
   - Use a phone or computer on the same network as the server, and turn off any VPN.
   - If the server still does not appear, it may not be starting from the USB drive. See [If your server does not start from the USB drive](/getting-started/installation/InstallGuide#if-your-server-does-not-start-from-the-usb-drive). Some of those fixes need a monitor and a keyboard connected once.
   - From another network, click **Having problems?**, then **entering the code**, and type your [installer code](/getting-started/installation/installer-code).

2. **Check my network cannot confirm your network**
   - The message is **This device could not reach your server. Join the server's network, not guest Wi-Fi, mobile data or a VPN. Then try again.**
   - Join the server's network and click **Try again**, or use one of the cards under **Other ways to show that the server is yours**. See [Show that the server is yours](/getting-started/installation/InstallGuide#show-that-the-server-is-yours).

3. **The page keeps saying Waiting for your server**
   - The server has not started from the USB drive yet, or it has no internet connection. See [Your installer code](/getting-started/installation/installer-code).

4. **The install did not finish, or the install is stuck**
   - The screen gives the reason and a reference such as `HX-4WVZ-4C1B`.
   - For **The install did not finish**, click **Choose a drive again** and try again. If HexOS could not read or write the drive, the drive may be failing or loose.
   - For **The install is stuck**, click **Restart server**. When the server is back on, start the install again.
   - If it fails again, click **Copy reference**, then **Get help**, and give HexOS support the reference.

5. **Your server started from the installer again**
   - The USB drive is still in the server. Remove it. Press the server's power button once to turn the server off, then press it again to turn it on.

6. **HexOS is installed, but your server has not connected yet**
   - Check that the USB drive is removed, that the server is on and that its ethernet cable is connected. Then click **Find my server**.
   - If the server does not appear, connect a monitor and a keyboard and check the [boot device order](/getting-started/installation/InstallGuide#boot-device-order).

7. **Your server was not added by itself**
   - Rarely, HexOS cannot add your server by itself, for example when HexOS was updated while your server was installing. Your server is installed and nothing is lost.
   - Go to [deck.hexos.com](https://deck.hexos.com) from any device and any network. If your account already has a server, click **Add Server**. Your server is listed first as **Your server is almost ready**. Click **Enter password** and type the admin password you chose.
   - This works for 7 days after the install finished. See [If your server is not added by itself](/getting-started/installation/InstallGuide#if-your-server-is-not-added-by-itself).

8. **The installer is too old**
   - The **Install HexOS** screen says that HexOS needs a later version than the one on your USB drive. Nothing was erased. Write the USB drive again with HexOS Imager, then start the server from it again.

## Server restarts a few minutes after starting

If your server restarts by itself about 3 minutes after it turns on, during installation or after, check for a hardware watchdog in the BIOS. UGREEN NAS models have one turned on from the factory. See [UGREEN NAS keeps restarting](/troubleshooting/ugreen-watchdog) to turn it off.

**Related:** [Avoid USB drives](/troubleshooting/usb-drives) — why USB drives cause problems and what to use instead
