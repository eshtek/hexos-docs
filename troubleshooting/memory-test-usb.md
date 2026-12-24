---
title: Test memory with a USB drive
description: Run a separate memory test and read the result on your server when HexOS returns without a result.
published: true
date: 2026-12-18T00:00:00.000Z
tags: troubleshooting, memory, uefi, usb
editor: markdown
dateCreated: 2026-12-18T00:00:00.000Z
---

# Test memory with a USB drive

If your server comes back quickly from a HexOS memory test with no verified result, you can run Memtest86+ from a spare USB drive. This test shows the result on the server's screen. HexOS does not import it. Use the HexOS report only for what you saw during the original test. If the report asks what you saw and you missed it, click **Didn't see the screen**. Keep the USB result separate.

<details>
<summary> Record what you saw during the original HexOS test </summary>

![Report showing the three choices for the original test](/memory-test-usb/report.png){.medium .framed}
</details>

> **Info:** On some motherboards and BIOSes, the HexOS memory test can lock up at the end of a pass or at the end of the test, so the server does not restart on its own. The cause can be how the test saves its result or how it shows the finished notice and restarts. A stability fix for these boards shipped in a later HexOS release, so update HexOS before you test again. If your server still hangs, the USB drive test below is another way to check your memory.
{.is-info}

> **Requirement:** Use a server with a 64-bit Intel or AMD processor, a display, a keyboard and a one-time UEFI boot menu. You also need a computer and an empty USB drive already formatted as FAT32. Pick a time when everyone can be without the server and its apps.
{.is-success}

## Prepare the USB drive

1. On your computer, open the [Memtest86+ download page](https://memtest.org/). Under **Download**, choose **Binary Files**. Save the ZIP file.

<details>
<summary> Binary Files in the Memtest86+ downloads </summary>

![Binary Files in the list of downloads](/memory-test-usb/download.png){.medium .framed}
</details>

2. Open the ZIP file and extract its contents. Find the file whose name ends exactly in `_x86_64`. For version 9.20, that file is `mt86p_920_x86_64`.

<details>
<summary> The extracted files for version 9.20 </summary>

![Extracted files including mt86p_920_x86_64](/memory-test-usb/extracted-files.png){.medium .framed}
</details>

3. Open the USB drive in your file manager. If it contains files or you are not sure it is FAT32, stop and use another empty FAT32 drive. Create a folder named `EFI`. Inside it, create a folder named `BOOT`. Copy the file from step 2 into `BOOT` and rename the copy to `BOOTX64.EFI`. Check the folder and file names against the picture, then eject the drive from your computer.

<details>
<summary> BOOTX64.EFI inside EFI and BOOT on the USB drive </summary>

![USB drive with EFI/BOOT/BOOTX64.EFI](/memory-test-usb/usb-layout.png){.medium .framed}
</details>

## Run the test

1. Save your work and plug the USB drive into the server. In the Command Deck, click the power icon, then click **Restart server**. Read the confirmation. If HexOS warns about a risk to your storage, cancel and contact support. Otherwise, click **Yes, restart now**.

<details>
<summary> Restart server in the power menu </summary>

![Power menu showing Restart server](/memory-test-usb/power-menu.png){.medium .framed}
</details>

<details>
<summary> The confirmation before a restart </summary>

![Confirmation to restart the server](/memory-test-usb/restart-review.png){.medium .framed}
</details>

2. At the manufacturer's logo, press the one-time boot menu key listed in the server or motherboard manual. Highlight the **UEFI** entry that names your USB drive and press **Enter**. The name varies by server. If the entry is missing or the firmware refuses it, remove the drive and restart normally. Leave Secure Boot and the permanent boot order as they are. Contact HexOS support with the message you saw on the screen.

<details>
<summary> The USB drive selected in an example one-time boot menu </summary>

![UEFI USB drive highlighted in the boot manager](/memory-test-usb/boot-menu.png){.medium .framed}
</details>

3. Wait for the **Memtest86+** screen. The test starts by itself and keeps running until you stop it. The **Pass** counter beside **Errors** shows how many passes have finished. The **Pass** percentage at the top shows progress through the current pass. Let at least two passes finish. The first pass is a shorter, faster pass, so the second is the first complete one. Several hours or an overnight run catches more errors that only appear now and then. Zero errors doesn't prove the memory has no faults. Once the passes you wanted have finished, write down or photograph **Pass** and **Errors**. If **Errors** is above zero, photograph the screen and contact HexOS support before relying on the server for important data. If you stop before a pass, record it as incomplete.

<details>
<summary> One pass completed with zero errors </summary>

![Memtest86+ shows Pass 1 and Errors 0 above the result banner](/memory-test-usb/results.png){.medium .framed}
</details>

4. When you have recorded the result, press **Space** if the result banner is showing. The banner disappears. Press **Esc** to exit, as shown at the bottom of the test screen. Remove the USB drive as the server restarts. Open the Command Deck and check that the **Memory** card shows readings again. Keep the USB result with your notes if you contact support.

<details>
<summary> Memory readings on the Command Deck after the server comes back </summary>

![Memory card showing readings from an online server](/memory-test-usb/deck-memory.png){.medium .framed}
</details>

> **Help:** For memory errors, a boot menu that won't start the USB drive, or a storage warning before the restart, email [support@hexos.com](mailto:support@hexos.com) or ask in the [HexOS Discord Community](https://discord.gg/fCW2htvYdz).
{.is-troubleshooting}
