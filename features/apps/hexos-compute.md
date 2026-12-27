---
title: Run Local AI on an Intel Arc B580 with HexOS Compute
description: Let Hexi and your other Local AI apps use an Intel Arc B580, and give the card back whenever you want.
published: true
date: 2026-12-23T00:00:00.000Z
tags: apps, local ai, gpu, ollama, hexos compute
editor: markdown
dateCreated: 2026-12-23T00:00:00.000Z
---

# Run Local AI on an Intel Arc B580 with HexOS Compute

This page shows you how to turn on HexOS Compute, so your Local AI apps can use an Intel Arc B580 graphics card. It also shows you how to give the card back.

> **Info:** HexOS Compute is new. HexOS is turning it on for a few servers at a time. If you don't see a **HexOS Compute** row in **Settings** > **Graphics cards**, check two things first. Exactly one Intel Arc B580 must be in the server, and IOMMU must be turned on in the server's firmware. [What you need](#what-you-need) explains IOMMU. HexOS can't show the row without both. If both are right and there is still no row, reload the page. If it still doesn't show, your server most likely doesn't have HexOS Compute yet. HexOS support can check that for you.
{.is-info}

## What HexOS Compute does

Local AI runs AI models, like the one behind Hexi, on your server's graphics card. An app called Ollama does this work. The Ollama app can use an Intel Arc B580 on TrueNAS 27. However, Hexi's Local AI setup doesn't offer Intel cards yet. See [Graphics cards for Local AI](/features/apps/local-ai-graphics-cards) for more about which cards work.

HexOS Compute gives Hexi a Local AI engine of its own on the B580. It makes a small virtual machine and gives it the B580. A virtual machine is a separate computer that runs inside your server. HexOS sets it up and looks after it for you. Inside it, HexOS runs a fixed version of the Local AI engine that HexOS has tested on the B580. Before Hexi uses it, HexOS checks that the model runs on the card and gives a correct answer.

HexOS Compute isn't about speed. HexOS doesn't promise that answers come faster with it.

While HexOS Compute runs:

- HexOS Compute answers at the same address the Ollama app used. Apps already using that address can keep their connection settings.
- Your models stay where they are. HexOS Compute uses the Ollama app's own models folder, so nothing is downloaded twice.
- TrueNAS keeps your other graphics, such as the graphics built into your processor.
- The B580 is used by HexOS Compute only. Other apps and virtual machines can't use it until you give it back.

## What you need

HexOS checks your server before it lets you turn HexOS Compute on. It needs all of these:

- **TrueNAS 27.**
- **Exactly one Intel Arc B580.** HexOS Compute takes one card for now.
- **Other graphics for TrueNAS.** This can be the graphics built into your processor or a second graphics card. TrueNAS needs graphics of its own while HexOS Compute has the B580.
- **IOMMU turned on.** IOMMU is a setting in your server's firmware, the setup screen you can open while the server starts. It is often called VT-d on Intel processors and AMD-Vi on AMD processors. It lets a graphics card be handed to a virtual machine.
- **The B580 free for HexOS Compute.** No virtual machine and no app other than Ollama can use the card.
- **Room for the virtual machine's disk.** The pool that holds virtual machine disks must be healthy and have 90 GB free.
- **Enough memory.** HexOS Compute uses 8 GB of memory. After that, and after your other virtual machines, TrueNAS must still have at least 8 GB or a quarter of the server's memory, whichever is more.

> **Requirement:** Install the Ollama app on this server before you turn on HexOS Compute. HexOS Compute takes over the Ollama app's address and uses its models folder, so it can't start without it.
{.is-success}

If the B580 is the only graphics card your server can use for Local AI, Hexi's setup won't let you pick it. Install the Ollama app from the **Apps** screen instead. Choose a model when you install Ollama. Wait for the download to finish before turning on HexOS Compute. HexOS checks that the model runs on the card and can answer a question.

## Open the graphics cards screen

1. Click **Settings** in the sidebar.
2. Click **Graphics cards**.

<details>
<summary> Graphics cards tile in Settings </summary>

![settings-graphics-cards-tile.png](/features/apps/hexos-compute/settings-graphics-cards-tile.png){.medium .framed}
</details>

3. Find your Intel Arc B580 in the list. On its card, look for the **HexOS Compute** row with a **Turn on** button.

<details>
<summary> HexOS Compute row on the Intel Arc B580 </summary>

![compute-offer.png](/features/apps/hexos-compute/compute-offer.png){.medium .framed}
</details>

## When your server isn't ready yet

When your server isn't ready yet, **Turn on** is grayed out. Under it, **What still needs to change** lists each check that didn't pass, with the reason under it.

<details>
<summary> What still needs to change, with one check listed </summary>

![compute-checks.png](/features/apps/hexos-compute/compute-checks.png){.medium .framed}
</details>

Fix each item in the list, then open **Settings** > **Graphics cards** again. These are the checks you may see, and what to do for each:

| Check | What to do |
|---|---|
| **TrueNAS 27** | Update TrueNAS to version 27. |
| **An Intel Arc B580 on the Xe driver** | The card isn't using the driver TrueNAS has for it. Restart your server. If the check still doesn't pass, contact HexOS support. If you have more than one B580, the **HexOS Compute** row doesn't show at all. Leave only one in the server. |
| **TrueNAS keeps other graphics** | Use a processor with built-in graphics, or add a second graphics card for TrueNAS. |
| **The card can be handed to a virtual machine** | If the reason says IOMMU is off, turn it on in your server's firmware settings. With IOMMU off, the **HexOS Compute** row may not show at all. If the reason says the card shares its group with hardware TrueNAS needs, HexOS can't hand the card over safely in that slot. If your server has another slot that fits the card, try it there. |
| **No virtual machine uses the card** | Remove the card from the virtual machines the reason names. If the reason says TrueNAS has the card reserved, set **How it's shared** for the B580 back to **Keep for apps**. |
| **No other app uses the card** | Turn off graphics for each app the reason names. If the reason says Ollama isn't installed, install the Ollama app from the **Apps** screen. If **Ollama has no model chosen** appears, open **Apps** > **Ollama**, choose a model and wait for the download to finish. |
| **Room on the pool that holds virtual machine disks** | Free up space until the pool has 90 GB free, or choose a folder on another pool for **Virtual Disks** in **Settings** > **Locations**. |
| **Enough memory for the virtual machine** | Stop a virtual machine you don't need, or add memory to your server. |

<details>
<summary> Ollama has no model chosen </summary>

![compute-no-model.png](/features/apps/hexos-compute/compute-no-model.png){.medium .framed}
</details>

If a reason starts with **HexOS couldn't read**, HexOS didn't get an answer from TrueNAS. Wait a few minutes, then reload the page. A check HexOS couldn't read never counts as passed.

## Turn on HexOS Compute

1. In **Settings** > **Graphics cards**, find the **HexOS Compute** row on your Intel Arc B580. Click **Turn on**.
2. A dialog opens. It tells you what happens while HexOS Compute runs. Read it, then click **Turn on**.

<details>
<summary> Turn on HexOS Compute dialog </summary>

![compute-turn-on-dialog.png](/features/apps/hexos-compute/compute-turn-on-dialog.png){.medium .framed}
</details>

> **Info:** If the Ollama app is running, the dialog says the Ollama app stops. That is expected. HexOS Compute answers at the Ollama app's address instead, so Hexi and Open WebUI keep working.
{.is-info}

3. Wait for setup to finish. The **HexOS Compute** row shows **Setting up. This can take up to 30 minutes.** You can also follow it on the **Activity** card on your dashboard.

<details>
<summary> HexOS Compute setting up </summary>

![compute-setting-up.png](/features/apps/hexos-compute/compute-setting-up.png){.medium .framed}
</details>

When setup is done, the **HexOS Compute** row says **Running Local AI**, and **In use now** says **HexOS Compute**. Your Local AI apps now use the B580.

<details>
<summary> HexOS Compute running Local AI </summary>

![compute-running.png](/features/apps/hexos-compute/compute-running.png){.medium .framed}
</details>

### Check that it works

Open Hexi and ask it a short question. If Hexi answers, Local AI is working through HexOS Compute.

### If setup doesn't finish

HexOS only calls setup done after it checks, inside the virtual machine, that the model runs on the B580 and gives a correct answer. If any step fails, HexOS undoes everything it did. The card goes back to your apps, and the Ollama app starts again if it was running before.

The **HexOS Compute** row then says which step stopped it, for example **The last setup stopped while checking that Local AI answers on the card (model-not-on-card). HexOS undid it, and the card is back with your apps.** You can click **Turn on** to try again. If it stops at the same step again, contact HexOS support and tell them what the row says.

<details>
<summary> A setup that stopped and was undone </summary>

![compute-setup-stopped.png](/features/apps/hexos-compute/compute-setup-stopped.png){.medium .framed}
</details>

## Give the card back

You can give the B580 back to your apps at any time.

1. In **Settings** > **Graphics cards**, find the **HexOS Compute** row on your Intel Arc B580. Click **Give the card back**.
2. A dialog opens. Click **Give it back**.

<details>
<summary> Give the card back dialog </summary>

![compute-give-back-dialog.png](/features/apps/hexos-compute/compute-give-back-dialog.png){.medium .framed}
</details>

HexOS stops its virtual machine and returns the card to TrueNAS. The Ollama app starts again if it was running before. Your models and Hexi's chats stay where they are. You can follow the progress on the **Activity** card on your dashboard.

When it finishes, **How it's shared** appears again. If your server still has access to HexOS Compute, you can click **Turn on** again.

<details>
<summary> HexOS Compute off after giving the card back </summary>

![compute-given-back.png](/features/apps/hexos-compute/compute-given-back.png){.medium .framed}
</details>

### If giving the card back stops short

The row shows a warning that starts with **Giving the card back stopped while** and names the step. HexOS waits at least 30 minutes before trying again on its own. You can also click **Give the card back** again. If it keeps happening, contact HexOS support and tell them what the warning says.

## Common questions

### Do I need HexOS Compute to use my B580?

No. While HexOS Compute is off, the B580 stays with TrueNAS, and your apps can use it as they do today. The Ollama app can run models on it by itself. HexOS Compute is for when you want Hexi to use a Local AI engine on the B580 that HexOS sets up, checks and looks after.

### Do I need to set up Hexi or Open WebUI again?

If your app already uses the Ollama address on your server, keep that address. HexOS Compute uses it too.

### Do I lose my models?

No. HexOS Compute uses the Ollama app's models folder. When you give the card back, the Ollama app uses the same folder again.

### Can I download a new model or change Local AI settings while HexOS Compute runs?

Not yet. While HexOS Compute runs, the Ollama app is stopped, and HexOS refuses changes that need it. Give the card back first, make the change, then turn HexOS Compute on again.

### Can I change how the B580 is shared while HexOS Compute runs?

No. **How it's shared** is hidden for the B580 while HexOS Compute has it. Give the card back first, then change it.

### What happens if my server restarts?

When HexOS starts again, it starts HexOS Compute again and checks that it works. You see this on the **Activity** card. If the check fails, HexOS gives the card back to your apps.

### What happens during a restore?

If you restore the HexOS Compute virtual machine in place, Local AI pauses while HexOS restores the disk. If the virtual machine was running before the restore, HexOS starts it again and checks the model on your graphics card.

In **Settings** > **Graphics cards**, wait for **Starting again** to change to **Running Local AI** before you use Hexi. You don't need to start the virtual machine yourself.

### What happens if HexOS Compute stops answering?

HexOS checks every 5 minutes that HexOS Compute answers. If it doesn't answer on two checks in a row, for example because its virtual machine stopped, HexOS starts it again and checks that it works. If that check fails, HexOS gives the card back to your apps.

While the row says **Starting again**, wait for HexOS to finish. It can take about 10 minutes from the time Local AI stops responding.

<details>
<summary> HexOS Compute restarting automatically </summary>

![compute-restarting.png](/features/apps/hexos-compute/compute-restarting.png){.medium .framed}
</details>

### What happens if HexOS itself stops?

Before HexOS moves the card, it installs a recovery program on the server. The program works even when HexOS isn't running. After a server restart, it can undo an interrupted setup or return as soon as it confirms HexOS is stopped. During normal operation, it waits for two checks in a row to confirm HexOS is stopped.

- If HexOS stopped while turning on HexOS Compute or giving the card back, the program gives the card back to your apps. The Ollama app starts again if it was running before.
- If HexOS Compute is set up but its virtual machine is off, the program gives the card back too.
- If the Local AI virtual machine is running, the program leaves it running.

The program never deletes your models or other data. If the program returned the card, HexOS restores its previous sharing setting when it starts again.

### Does the virtual machine update itself?

No. Automatic updates are turned off inside the virtual machine. It keeps the versions HexOS tested on the B580, because a newer version could stop Local AI from working on the card.

### Why do I see a virtual machine whose name starts with hexoscompute?

That is the virtual machine HexOS Compute runs in. HexOS manages it. It has no password or other way to sign in.

> **Warning:** Don't change, stop or delete this virtual machine yourself. If it stops, HexOS starts it again. To stop HexOS Compute, use **Give the card back** in **Settings** > **Graphics cards**.
{.is-warning}

### Can other devices on my network reach the virtual machine?

No. The virtual machine's firewall only lets your server reach the Local AI engine. Your apps reach it through the server, at the Ollama app's address.

> **Help:** If something on this page doesn't match what you see, ask in the [HexOS Discord Community](https://discord.gg/fCW2htvYdz) or contact HexOS support.
{.is-troubleshooting}
