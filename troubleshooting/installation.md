---
title: Installation issues
description: USB imaging problems and installer failures
published: true
date: 2026-08-20T19:30:00.000Z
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

2. **If HexOS Imager fails to download the installer**
   - Download the ISO yourself from the [Install HexOS](/getting-started/installation/InstallGuide#alternative-use-your-own-imaging-tool) guide.
   - Open HexOS Imager, click **Flash from file**, select the ISO you downloaded and flash it to the USB drive.

3. **Try a different USB drive**
   - Use a high-quality USB 3.0+ drive (minimum 8GB)
   - Some older or damaged USB drives can cause imaging problems
   - Avoid using cheap or no-name USB drives

4. **Download the ISO again**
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

## Black screen after starting the installer

If the screen goes black after you choose **Start HexOS Installation**, try starting the installer with the `nomodeset` option. This can help on very new hardware or graphics cards.

1. Restart the server and boot from the installation USB drive.
2. In the boot menu, highlight **Start HexOS Installation** and press `e` to edit it.
3. Find the line that starts with `linux`. Add `nomodeset` at the end of that line.
4. Press `Ctrl+x` or `F10` to boot.

This change applies to this start only.

## Freeze during boot on an Intel system with an NVIDIA graphics card

On some Intel systems with an NVIDIA graphics card, HexOS can freeze while it starts. This has been reported with Ampere-generation cards (for example, an RTX 3050) on some Intel chipsets, such as B560. TrueNAS starts with the `iommu=pt` option, which changes how the system handles memory access from PCIe devices, and some of these systems freeze with it.

To start once without it:

1. Restart the server and watch for the boot menu.
2. Highlight the first entry and press `e` to edit it.
3. Find the line that starts with `linux` and remove `iommu=pt` from it. Leave the other options, such as `intel_iommu=on` and `amd_iommu=on`, as they are.
4. Press `Ctrl+x` or `F10` to boot.

This change applies to this start only. If removing `iommu=pt` stops the freeze, ask in the [HexOS Discord Community](https://discord.gg/fCW2htvYdz) before you change any startup settings permanently.

> **Info:** Adding `intel_iommu=igfx_off` has not fixed this freeze in the cases reported so far.
{.is-info}

## Server restarts a few minutes after starting

If your server restarts by itself about 3 minutes after it turns on, during installation or after, check for a hardware watchdog in the BIOS. UGREEN NAS models have one turned on from the factory. See [UGREEN NAS keeps restarting](/troubleshooting/ugreen-watchdog) to turn it off.

**Related:** [Avoid USB drives](/troubleshooting/usb-drives) — why USB drives cause problems and what to use instead
