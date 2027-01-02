---
title: New server checklist
description: Test your server's memory and drives before you add important data
published: true
date: 2026-10-09T00:00:00.000Z
tags: setup, memory test, deep check, storage
editor: markdown
dateCreated: 2026-10-02T00:00:00.000Z
---

# New server checklist

We recommend testing your hardware before you add important data. You can run the tests after setup. Neither a memory test recommendation nor a drive check locks your storage. You do not need to pass or skip a test to create folders, install apps or create virtual machine disks.

## Choose checks after setup

After setup, the **Welcome to HexOS!** window can offer **Check your memory**. It starts off. Turn it on and click **Restart and test memory** to open the memory test. The server restarts for the test, and you cannot reach it through the Command Deck or TrueNAS until the test ends. It can take a few hours, depending on your hardware. A server installed in legacy boot mode needs [UEFI boot mode](/troubleshooting/uefi-boot-mode) to run the test.

There is no drive check to choose. HexOS can start a [Deep check](/features/storage/deep-check) by itself on a new pool made with previously used or worn drives.

## Run a memory test later

Click the **Memory** card on the dashboard. Its info panel recommends a test until the server has a test on record. Click **Test memory**.

<details>
<summary> The memory test recommendation </summary>

![memory-recommendation.png](/new-server-checklist/memory-recommendation.png){.medium .framed}
</details>

Choose **Standard** or **Deep**, then click **Start**. **Standard** is a quick pass, then a full one. **Deep** is a quick pass, then three full ones. The dialog estimates how long the server will be offline; the time varies with your hardware. The estimate assumes modern memory speeds, about 30 GB/s. Older or slower memory, such as DDR3-1066, moves data at roughly a third of that rate, so each pass can take about 3 times longer than estimated.

<details>
<summary> Choosing a memory test </summary>

![memory-test-choice.png](/new-server-checklist/memory-test-choice.png){.medium .framed}
</details>

Review **Ready to start?**, then click **Confirm & reboot** when you are ready for the server to go offline.

<details>
<summary> Confirming the restart </summary>

![memory-test-confirm.png](/new-server-checklist/memory-test-confirm.png){.medium .framed}
</details>

> **Requirement:** A memory test cannot start while a deep drive check is active. Let the drive check finish before restarting into a memory test.
{.is-success}

> **Warning:** The test screen shows a green PASS after each round. A **Standard** test is only done after the second round. Do not stop it after the first PASS. The server restarts on its own when the test ends.
{.is-warning}

> **Info:** In a virtual machine, the test checks the memory assigned to that virtual machine. It does not test all of the host's physical memory.
{.is-info}

## Read the result

When the server returns, HexOS reads the result. If it cannot confirm the result, for example because the test stopped early, the **Memory test report** asks **What did the server's screen show?** Click **Errors were shown**, **No errors shown** or **Didn't see the screen**.

<details>
<summary> What did the screen show </summary>

![memory-test-what-screen-showed.png](/new-server-checklist/memory-test-what-screen-showed.png){.medium .framed}
</details>

> **Info:** Memory test results stay on your server. They are not sent to HexOS or shared with other users. HexOS only reads the local results to give better run-time estimates in your own Command Deck.
{.is-info}

A failed or unfinished test does not lock your storage. If the test reports errors, resolve the memory problem before trusting the server with important data. You can run another test from the **Memory** info panel.

For drive check progress and results, see [Deep check](/features/storage/deep-check). A new pool with previously used or worn drives may receive a deep check by itself.

> **Help:** Questions about the checklist? Ask in the [HexOS Discord Community](https://discord.gg/fCW2htvYdz).
{.is-troubleshooting}
