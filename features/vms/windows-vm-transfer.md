---
title: Move PDF reader settings to a fresh Windows VM
description: Copy a PDF and your reader preferences from an old PC, keep the new settings as a backup and check the result after a restart.
published: true
isPublished: true
date: 2026-12-20T03:48:00.000Z
tags: vms, windows, settings, files, sumatrapdf
editor: markdown
dateCreated: 2026-12-20T03:48:00.000Z
---

# Move PDF reader settings to a fresh Windows VM

You can bring familiar settings into a new Windows virtual machine (VM) without starting from scratch in every app. In this example, we move a PDF and the dark theme used to read it. We installed SumatraPDF separately on each computer.

We tested these steps on two Windows 11 Pro systems with the installed version of SumatraPDF 3.6.1. This moves one app’s preferences and a document. It does not transfer Windows itself or install your other programs. For another app, check its own instructions for exporting settings.

<details>
<summary> The original PDF and dark toolbar on the old PC </summary>

![A PDF open in SumatraPDF with a dark toolbar on the old PC](/windows-vm-transfer/original.png?v=1){.large .framed}
</details>

## Before you start

- Have your old PC and your [new Windows VM](/features/vms) ready, with SumatraPDF installed on both.
- Use a private shared folder you can write to from your old PC and read from the VM. We called ours **Move**. See [Open shared folders from a Virtual Machine](/features/vms/network-shares).
- Keep the original files and a separate backup until you have checked the new copies.

> **Warning:** The settings file can include your recent document history. Use a folder only you can access. If Windows asks to replace a file at any point, cancel and check the names before continuing.
{.is-warning}

## On the old PC

1. Close SumatraPDF. Press `Windows + R`, enter `%localappdata%\SumatraPDF` and press `Enter`. Click **SumatraPDF-settings.txt** and press `Ctrl + C` to copy it. If Windows hides the extension, look for **SumatraPDF-settings** with the type **Text Document**.

<details>
<summary> Select the settings text file </summary>

![The settings text file selected below the SumatraPDF application in File Explorer](/windows-vm-transfer/select-settings.png){.large .framed}
</details>

2. Open your private shared folder and press `Ctrl + V` to paste. Go to **Documents**, click a PDF and press `Ctrl + C`. Return to the shared folder and press `Ctrl + V`. You should see both files.

<details>
<summary> Check both files in the shared folder </summary>

![The sample PDF and the settings text file in the Move folder](/windows-vm-transfer/staged.png){.large .framed}
</details>

## In the new VM

1. Open SumatraPDF once, then close it. Press `Windows + R`, enter `%localappdata%\SumatraPDF` and press `Enter`. Click the settings text file and press `F2`. Rename it to **original-settings** and press `Enter`. Keep the **.txt** extension if you see it. This saves the new VM’s settings in case you want them back.

<details>
<summary> Keep the new VM’s original settings </summary>

![The new settings file renamed to original-settings in the VM](/windows-vm-transfer/keep-default.png){.large .framed}
</details>

If you cannot find the file or already have one named **original-settings**, stop here. Check the [SumatraPDF settings location](https://www.sumatrapdfreader.org/docs/How-we-store-settings) for your installation.

2. Open the shared folder from the VM. Copy **SumatraPDF-settings.txt** with `Ctrl + C`. Return to `%localappdata%\SumatraPDF` and press `Ctrl + V`. You should see both **original-settings** and **SumatraPDF-settings**.

<details>
<summary> Check that both settings files are present </summary>

![The saved original settings and the copied SumatraPDF settings side by side in the file list](/windows-vm-transfer/restored-settings.png){.large .framed}
</details>

3. Return to the shared folder. Click the PDF and press `Ctrl + C`. Open **Documents** inside the VM and press `Ctrl + V`. This gives the VM its own copy.

<details>
<summary> Find the local PDF in Documents </summary>

![The copied sample PDF selected in the VM’s Documents folder](/windows-vm-transfer/restored-file.png){.large .framed}
</details>

## Check the result

Restart the VM and sign back in if asked. Open SumatraPDF, press `Ctrl + O` and open the PDF from **Documents**. Check the document and compare the reader’s appearance with the old PC.

In our test the dark toolbar returned and the PDF opened with the old PC turned off.

<details>
<summary> The same document and theme after restarting the VM </summary>

![SumatraPDF showing the local PDF with the dark toolbar after the restart](/windows-vm-transfer/after-reboot.png){.large .framed}
</details>
