---
title: Run Local AI on your graphics card with HexOS Compute
description: Let Hexi and your other Local AI apps use an Intel Arc B580 or an NVIDIA GeForce RTX 3080 12 GB, and give the card back whenever you want.
published: true
date: 2026-12-26T00:00:00.000Z
tags: apps, local ai, gpu, ollama, hexos compute, immich
editor: markdown
dateCreated: 2026-12-23T00:00:00.000Z
---

# Run Local AI on your graphics card with HexOS Compute

This page shows you how to turn on HexOS Compute, so your Local AI apps can use an Intel Arc B580 or an NVIDIA GeForce RTX 3080 12 GB graphics card. It also shows you how to let Immich use the B580, and how to give the card back.

> **Info:** HexOS Compute is new. HexOS is turning it on for a few servers at a time. If you don't see a **HexOS Compute** row in **Settings** > **Graphics cards**, see [If you don't see the HexOS Compute row](#if-you-dont-see-the-hexos-compute-row).
{.is-info}

## Supported cards

HexOS Compute works with two cards. Each one is tested on one version of TrueNAS:

| | Intel Arc B580 | NVIDIA GeForce RTX 3080 12 GB |
|---|---|---|
| TrueNAS version | TrueNAS 27 | TrueNAS 25.10 |
| Hexi and other Local AI apps | Yes | Yes |
| Immich's photo search and face detection | Yes | No |
| Jellyfin's films | No | Yes |

NVIDIA also made an RTX 3080 with 10 GB of memory. HexOS Compute doesn't support that one.

## What HexOS Compute does

Local AI runs AI models, like the one behind Hexi, on your server's graphics card. An app called Ollama does this work. Hexi's Local AI setup can use the RTX 3080 without HexOS Compute. It doesn't offer Intel cards yet, although the Ollama app can use a B580 on TrueNAS 27. See [Graphics cards for Local AI](/features/apps/local-ai-graphics-cards) for more about which cards work.

HexOS Compute gives Hexi a Local AI engine of its own on your graphics card. It makes a small virtual machine and gives it the card. A virtual machine is a separate computer that runs inside your server. HexOS sets it up and looks after it for you. Inside it, HexOS runs a fixed version of the Local AI engine that HexOS has tested on that card. Before Hexi uses it, HexOS checks that the model runs on the card and gives a correct answer.

HexOS Compute isn't about speed. HexOS doesn't promise that answers come faster with it.

While HexOS Compute runs:

- HexOS Compute answers at the same address the Ollama app used. Apps already using that address can keep their connection settings.
- Your models stay where they are. HexOS Compute uses the Ollama app's own models folder, so nothing is downloaded twice.
- TrueNAS keeps your other graphics, such as the graphics built into your processor.
- The card is used by HexOS Compute only. Other apps and virtual machines can't use it until you give it back.
- On a B580, if the Immich app is installed, Immich can use the card for photo search and face detection. See [Let Immich use the card](#let-immich-use-the-card).
- On an RTX 3080, Jellyfin can convert films on the card. See [Convert Jellyfin films on the card](#convert-jellyfin-films-on-the-card).

## What you need

HexOS checks your server before it lets you turn HexOS Compute on. It needs all of these:

- **The TrueNAS version tested with your card.** This is TrueNAS 27 for the B580 and TrueNAS 25.10 for the RTX 3080.
- **Exactly one card tested on your TrueNAS version.** HexOS Compute takes one card for now. If your server has a B580 and an RTX 3080, HexOS uses the one tested on your TrueNAS version. If it has two cards tested on the same version, for example two B580 cards on TrueNAS 27, leave only one in it.
- **Other graphics for TrueNAS.** This can be the graphics built into your processor or a second graphics card. TrueNAS needs graphics of its own while HexOS Compute has the card.
- **IOMMU turned on.** IOMMU is a setting in your server's firmware, the setup screen you can open while the server starts. It is often called VT-d on Intel processors and AMD-Vi on AMD processors. It lets a graphics card be handed to a virtual machine.
- **The card free for HexOS Compute.** No virtual machine and no app other than Ollama can use the card. This includes the Immich app. See [Turn off graphics for the Immich app](#turn-off-graphics-for-the-immich-app). Jellyfin can move to your server's other graphics. See [Move Jellyfin to your other graphics](#move-jellyfin-to-your-other-graphics).
- **Room for the virtual machine's disk.** The pool that holds virtual machine disks must be healthy and have 90 GB free.
- **Enough memory.** HexOS Compute uses 8 GB of memory. After that, and after your other virtual machines, TrueNAS must still have at least 8 GB or a quarter of the server's memory, whichever is more. The 8 GB must also be free when you turn HexOS Compute on, so your other apps keep the memory they use.

> **Requirement:** Install the Ollama app on this server before you turn on HexOS Compute. HexOS Compute takes over the Ollama app's address and uses its models folder, so it can't start without it.
{.is-success}

With an RTX 3080, Hexi's Local AI setup installs Ollama for you. If a B580 is the only graphics card your server can use for Local AI, Hexi's setup won't let you pick it. Install the Ollama app from the **Apps** screen instead. Choose a model when you install Ollama. Wait for the download to finish before turning on HexOS Compute. HexOS checks that the model runs on the card and can answer a question.

## Open the graphics cards screen

1. Click **Settings** in the sidebar.
2. Click **Graphics cards**.

<details>
<summary> Graphics cards tile in Settings </summary>

![settings-graphics-cards-tile.png](/features/apps/hexos-compute/settings-graphics-cards-tile.png){.medium .framed}
</details>

3. Find your graphics card in the list. On its card, look for the **HexOS Compute** row with a **Turn on** button.

<details>
<summary> HexOS Compute row on the Intel Arc B580 </summary>

![compute-offer.png](/features/apps/hexos-compute/compute-offer.png){.medium .framed}
</details>

<details>
<summary> HexOS Compute row on the NVIDIA GeForce RTX 3080 </summary>

![compute-offer-rtx-3080.png](/features/apps/hexos-compute/compute-offer-rtx-3080.png){.medium .framed}
</details>

The other pictures on this page show an Intel Arc B580. The steps are the same for the RTX 3080, except where this page says so.

### If you don't see the HexOS Compute row

Check these in order:

1. One of the [supported cards](#supported-cards) is in the server.
2. The server has only one card tested on its TrueNAS version. If it has two, for example two B580 cards on TrueNAS 27, the row may not show. The same can happen if it has two supported cards and neither is tested on its TrueNAS version. Turn the server off and leave only one of them in it.
3. IOMMU is turned on in your server's firmware settings. When it is off, HexOS may not be able to tell which card it is, and the row may not show. [What you need](#what-you-need) explains IOMMU.
4. Reload the page.

If the row still doesn't show, your server most likely doesn't have HexOS Compute yet. HexOS support can check that for you.

## When your server isn't ready yet

When your server isn't ready yet, **Turn on** is grayed out. Under it, **What still needs to change** lists each check that didn't pass, with the reason under it.

<details>
<summary> What still needs to change, with one check listed </summary>

![compute-checks.png](/features/apps/hexos-compute/compute-checks.png){.medium .framed}
</details>

Fix each item in the list, then open **Settings** > **Graphics cards** again. These are the checks you may see, and what to do for each:

| Check | What to do |
|---|---|
| **A TrueNAS version tested with this card** | The reason names the version your card needs. For a B580 on TrueNAS 25.10, update TrueNAS to version 27. An RTX 3080 needs TrueNAS 25.10, so HexOS Compute can't be turned on with that card on TrueNAS 27 yet. |
| **A supported card on its TrueNAS driver** | The card isn't using the driver TrueNAS has for it. Restart your server. If the check still doesn't pass, contact HexOS support. If the reason says this server has more than one card HexOS Compute supports, leave only one in the server. |
| **TrueNAS keeps other graphics** | Use a processor with built-in graphics, or add a second graphics card for TrueNAS. |
| **The card can be handed to a virtual machine** | If the reason says IOMMU is off, turn it on in your server's firmware settings. [What you need](#what-you-need) explains IOMMU. If the reason says the card shares its group with hardware TrueNAS needs, HexOS can't hand the card over safely in that slot. If your server has another slot that fits the card, try it there. |
| **No virtual machine uses the card** | Remove the card from the virtual machines the reason names. If the reason says TrueNAS has the card reserved, set **How it's shared** for the card back to **Keep for apps**. |
| **No other app uses the card** | Move each app the reason names to other graphics, or turn its graphics off. For Jellyfin, follow [Move Jellyfin to your other graphics](#move-jellyfin-to-your-other-graphics). For Immich, follow [Turn off graphics for the Immich app](#turn-off-graphics-for-the-immich-app). If the reason says Ollama isn't installed, install the Ollama app from the **Apps** screen. If **Ollama has no model chosen** appears, open **Apps** > **Ollama**, choose a model and wait for the download to finish. |
| **Room on the pool that holds virtual machine disks** | Free up space until the pool has 90 GB free, or choose a folder on another pool for **Virtual Disks** in **Settings** > **Locations**. |
| **Enough memory for the virtual machine** | See [If your server doesn't have enough memory](#if-your-server-doesnt-have-enough-memory). |

<details>
<summary> An Intel Arc B580 on TrueNAS 25.10 </summary>

![compute-truenas-25-10.png](/features/apps/hexos-compute/compute-truenas-25-10.png){.medium .framed}
</details>

<details>
<summary> Ollama has no model chosen </summary>

![compute-no-model.png](/features/apps/hexos-compute/compute-no-model.png){.medium .framed}
</details>

If a reason starts with **HexOS couldn't read**, HexOS didn't get an answer from TrueNAS. Wait a few minutes, then reload the page. A check HexOS couldn't read never counts as passed.

### If your server doesn't have enough memory

The reason under **Enough memory for the virtual machine** is one of these three:

| Reason | What it means | What to do |
|---|---|---|
| **HexOS couldn't read the server's memory.** | HexOS didn't get an answer from TrueNAS. It doesn't mean that your server has too little memory. | Wait a few minutes, then reload the page. |
| **The server needs more free memory for an 8 GB virtual machine after what TrueNAS and your other virtual machines use.** | The memory installed in your server is too small for HexOS Compute together with your other virtual machines. Stopping apps doesn't help. | Stop a virtual machine you don't need and turn off its automatic start, or add memory to your server. |
| **HexOS Compute needs 8 GB of free server memory.** The reason also says how much is free now. | Your server has enough memory installed, but too much of it is in use now. | Stop an app or a virtual machine you don't need. Wait a minute, then open the page again. |

A virtual machine that is stopped still counts in the last two cases if it starts with the server. To use its memory, turn off **Start automatically with the server** in its settings.

When too much memory is in use, the reason usually names up to three apps that use the most. HexOS leaves the names out if it couldn't measure the apps, or if each app uses very little.

Ollama counts as an app that uses memory, so stopping it can help. If you stop Ollama yourself before you turn on HexOS Compute, it stays stopped after a setup that fails, and after you give the card back. HexOS only starts Ollama again if it was running when the setup began. To use Ollama without HexOS Compute again, open **Apps** > **Ollama** and start it.

HexOS checks the free memory again right before the virtual machine starts. If another app took the memory in the meantime, the setup stops and HexOS undoes it. The row then says **The last setup stopped while starting the virtual machine (memory-in-use).** Free up memory as described above, then turn HexOS Compute on again. If it says **memory-unread** instead, wait a few minutes and try again.

## Move Jellyfin to your other graphics

Jellyfin uses a graphics card to convert films for phones, tablets and other devices that can't play the original. If Jellyfin uses the card you want for HexOS Compute, move it to the graphics built into your processor, or to a second graphics card that Jellyfin can use. Your films, users and watch history stay as they are.

1. In **Settings** > **Graphics cards**, find **What still needs to change**. Under **No other app uses the card**, click **Open Jellyfin**.

<details>
<summary> Jellyfin uses the card, with the Open Jellyfin link </summary>

![compute-jellyfin-uses-card.png](/features/apps/hexos-compute/compute-jellyfin-uses-card.png){.medium .framed}
</details>

2. The **Customize** tab opens. Under **Graphics card**, choose your other graphics.

<details>
<summary> Graphics card set to the processor's graphics, with the Restart button </summary>

![jellyfin-graphics-card.png](/features/apps/hexos-compute/jellyfin-graphics-card.png){.medium .framed}
</details>

3. Click **Restart**. Jellyfin restarts, and anyone watching may need to press **Play** again.
4. Before you go on, check that films still play. In Jellyfin, play a film, open the player's settings and choose a lower quality, so Jellyfin has to convert it. If it doesn't play, or it stutters, see [If your other graphics don't work for Jellyfin](#if-your-other-graphics-dont-work-for-jellyfin).
5. Go back to **Settings** > **Graphics cards**. Once Jellyfin is set to its new graphics, the check no longer names it. If the check names other apps too, it stays until you have moved those as well.

If your card is an Intel Arc B580 and Jellyfin now uses Intel or AMD graphics, Jellyfin restarts once more when you turn on HexOS Compute. The dialog says so before you start. When HexOS Compute is on, play a film the same way once more, to check that Jellyfin still converts it.

<details>
<summary> Turn on HexOS Compute dialog, with Jellyfin restarting </summary>

![compute-turn-on-dialog-jellyfin.png](/features/apps/hexos-compute/compute-turn-on-dialog-jellyfin.png){.medium .framed}
</details>

Built-in graphics convert fewer films at the same time than a graphics card. In our test, the graphics in an AMD Ryzen 9 9950X converted three 4K HDR films at once without a pause, and three was the limit. Other processors can do more or less.

> **Info:** After you give the card back, Jellyfin stays on the graphics you chose. To move it back, choose the card again under **Graphics card**.
{.is-info}

If Jellyfin uses Intel or AMD graphics and your server restarts while the internet is down, films that Jellyfin has to convert may not play until the internet is back. HexOS checks which graphics Jellyfin uses after each restart, and it needs the internet for that. Films that play without being converted aren't affected.

### If your other graphics don't work for Jellyfin

If the **Customize** tab says that hardware transcoding couldn't be set up, click **Try again**.

If a film stutters, that alone doesn't mean your other graphics can't convert films. Check these first:

- Stop any other films that are playing, and play one film on its own. Several films at once can be more than built-in graphics can convert.
- If your server restarted while the internet was down, wait until the internet is back. Give HexOS a few minutes, then play the film again.

If **Try again** keeps failing, or one film on its own still doesn't play well, you have two choices:

- Set **Graphics card** back to the card Jellyfin had, and click **Restart**. Jellyfin works as before, and you can't turn on HexOS Compute with that card. If HexOS Compute is already on, it has the card, so [give the card back](#give-the-card-back) first.
- Set **Graphics card** to **None**, and click **Restart**. You can then turn on HexOS Compute, but Jellyfin converts films on the processor, which can be very slow. On an RTX 3080, you can then [convert Jellyfin films on the card](#convert-jellyfin-films-on-the-card).

### Plex and Emby

Plex and Emby also have a **Graphics card** setting. What you can choose depends on the card you want for HexOS Compute:

- With an NVIDIA GeForce RTX 3080 12 GB, choose your other graphics, as for Jellyfin.
- With an Intel Arc B580, choose an NVIDIA card if your server has one. Otherwise choose **None**, and films are converted on the processor. Other Intel or AMD graphics don't clear the check, because TrueNAS gives these apps every Intel and AMD card at once, the B580 included.

## Turn off graphics for the Immich app

HexOS installs Immich with graphics turned on when a graphics card is free. If Immich was on your server before you turn on HexOS Compute, the **No other app uses the card** check names Immich.

HexOS has no button for this yet. You turn it off in the TrueNAS web interface, which is the control screen of the system HexOS runs on. This change doesn't touch your photos. Immich restarts once, and it is back in about a minute.

> **Requirement:** You need the TrueNAS password you saved when you installed HexOS. The username is `truenas_admin`, unless you added HexOS to a TrueNAS server you already had.
{.is-success}

1. Open the TrueNAS web interface. In HexOS, click **Settings** in the sidebar, click **TrueNAS**, then click the **TrueNAS** button. Sign in.
2. Click **Apps** in the TrueNAS sidebar.
3. Click the **immich** row in the list of apps. The **Application Info** card appears on the right.
4. Click **Edit** on the **Application Info** card.

<details>
<summary> Edit button on the Application Info card </summary>

![truenas-immich-edit.png](/features/apps/hexos-compute/truenas-immich-edit.png){.small .framed}
</details>

5. Scroll down to **Resources Configuration**, at the bottom of the screen. Under **GPU Configuration**, find the checkbox for your card. It has a check mark.
   - **Intel Arc B580:** the **Passthrough available (non-NVIDIA) GPUs** checkbox.
   - **NVIDIA GeForce RTX 3080:** the **Use this GPU** checkbox for **NVIDIA GeForce RTX 3080**, under **Select NVIDIA GPU(s)**. Leave the **Passthrough available (non-NVIDIA) GPUs** checkbox as it is.

<details>
<summary> With a B580: Passthrough available (non-NVIDIA) GPUs with a check mark </summary>

![truenas-immich-graphics-on.png](/features/apps/hexos-compute/truenas-immich-graphics-on.png){.medium .framed}
</details>

6. Click the checkbox for your card so the check mark goes away.

<details>
<summary> With a B580: Passthrough available (non-NVIDIA) GPUs without a check mark </summary>

![truenas-immich-graphics-off.png](/features/apps/hexos-compute/truenas-immich-graphics-off.png){.medium .framed}
</details>

7. Click **Update**. TrueNAS saves the change and takes you back to the list of apps.
8. Go back to HexOS and open **Settings** > **Graphics cards**. The **No other app uses the card** check no longer names Immich.

> **Info:** Don't change anything else on the **Edit** screen. The other settings there belong to Immich's storage and database.
{.is-info}

## Turn on HexOS Compute

1. In **Settings** > **Graphics cards**, find the **HexOS Compute** row on your graphics card. Click **Turn on**.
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

When setup is done, the **HexOS Compute** row says **Running Local AI**, and **In use now** says **HexOS Compute**. Your Local AI apps now use the card.

<details>
<summary> HexOS Compute running Local AI </summary>

![compute-running.png](/features/apps/hexos-compute/compute-running.png){.medium .framed}
</details>

### Check that it works

Open Hexi and ask it a short question. If Hexi answers, Local AI is working through HexOS Compute.

### If setup doesn't finish

HexOS only calls setup done after it checks, inside the virtual machine, that the model runs on the card and gives a correct answer. If any step fails, HexOS tries to undo everything it did. Look at the **HexOS Compute** row to see how that ended.

**If the undo worked,** the card is back with your apps, and the Ollama app starts again if it was running before. The row usually says which step stopped the setup, for example **The last setup stopped while checking that Local AI answers on the card (model-not-on-card). HexOS undid it, and the card is back with your apps.** If the server restarted during setup, the row may show only **Turn on**, without a reason. You can click **Turn on** to try again. If it stops at the same step again, contact HexOS support and tell them what the row says.

<details>
<summary> A setup that stopped and was undone </summary>

![compute-setup-stopped.png](/features/apps/hexos-compute/compute-setup-stopped.png){.medium .framed}
</details>

**If the undo stopped too,** the row shows a warning that starts with **Giving the card back stopped while** and says **The card may not be back with your apps yet.** The Ollama app may still be stopped. Follow [If giving the card back stops short](#if-giving-the-card-back-stops-short), and check the row again afterwards. If the card stays unavailable, contact HexOS support and tell them what the warning says.

**If the row shows neither of these** and still says that HexOS is setting up or giving the card back after an hour, reload the page. If nothing changed, contact HexOS support. In rare cases HexOS can't save its progress, and then the card can stay unavailable without a warning.

## Let Immich use the card

> **Info:** This part works on the Intel Arc B580 only. NVIDIA's driver can't limit how much of the card's memory Immich uses, so Immich could take memory Local AI needs. On an RTX 3080, Immich keeps using its own machine learning on your processor, and you can skip this part.
{.is-info}

Immich is a photo app. One part of Immich, called machine learning, finds photos from the words you search for and recognizes faces. When HexOS Compute is running and the Immich app is installed on the same server, HexOS runs that part on the B580 too. It runs in the same virtual machine as Local AI.

You don't have to use this. If you do nothing, Immich keeps working as it does today.

### Wait for the Immich line

After the **HexOS Compute** row says **Running Local AI**, HexOS starts Immich's part and tests it. This can take a few minutes. When it works, the row shows a line that starts with **Immich can use this card for photo search and face detection.** The line gives the short version of the steps below. Under it, **How to let Immich use the card** opens this page.

<details>
<summary> HexOS Compute row with the Immich line </summary>

![compute-immich-ready.png](/features/apps/hexos-compute/compute-immich-ready.png){.medium .framed}
</details>

If you don't see the line, check these:

- The Immich app must be installed on this server.
- The line doesn't show for the first few minutes after HexOS Compute starts, or after your server restarts. Wait a few minutes, then reload the page.

### Point Immich at the card

HexOS doesn't change Immich's settings. You make two changes yourself: one in TrueNAS and one in Immich.

The Immich app has its own machine learning, which runs on your processor. While it is on, the app always uses it first, and the **URL** field in Immich is gray with a lock under it. You can't type in it.

<details>
<summary> The URL field in Immich, locked </summary>

![immich-url-locked.png](/features/apps/hexos-compute/immich-url-locked.png){.medium .framed}
</details>

> **Warning:** With these steps, Immich uses the card only. It has no machine learning of its own to fall back on. Before you give the card back, turn Immich's own machine learning on again. If you don't, photo search and face detection stop. [Give the card back](#give-the-card-back) shows how.
{.is-warning}

#### Turn off Immich's own machine learning in TrueNAS

1. Open the TrueNAS web interface. In HexOS, click **Settings** in the sidebar, click **TrueNAS**, then click the **TrueNAS** button. Sign in.
2. Click **Apps** in the TrueNAS sidebar, then click the **immich** row.
3. Click **Edit** on the **Application Info** card.
4. Under **Immich Configuration**, find the **Enable Machine Learning** checkbox. It has a check mark.

<details>
<summary> Enable Machine Learning with a check mark </summary>

![truenas-immich-machine-learning-on.png](/features/apps/hexos-compute/truenas-immich-machine-learning-on.png){.medium .framed}
</details>

5. Click the checkbox so the check mark goes away.

<details>
<summary> Enable Machine Learning without a check mark </summary>

![truenas-immich-machine-learning-off.png](/features/apps/hexos-compute/truenas-immich-machine-learning-off.png){.medium .framed}
</details>

6. Scroll to the bottom of the screen and click **Update**. Immich restarts, and it is back in about a minute.

#### Set the address in Immich

1. Find your server's address on your home network. It is the group of four numbers you use to reach your server, for example `192.168.1.50`. Yours is different.
2. Put `http://` in front of it and `:3003` after it. With the example above, the address is `http://192.168.1.50:3003`.
3. Open Immich and sign in with an Immich administrator account.
4. Click your account button in the top right corner, then click **Administration**.

<details>
<summary> Administration in the Immich account menu </summary>

![immich-account-menu.png](/features/apps/hexos-compute/immich-account-menu.png){.medium .framed}
</details>

5. Click **Settings** in the sidebar, then click **Machine Learning Settings**.

<details>
<summary> Settings in Immich's administration screens </summary>

![immich-settings.png](/features/apps/hexos-compute/immich-settings.png){.medium .framed}
</details>

6. Click in the **URL** field. Delete the address in it and type yours.

<details>
<summary> The URL field with the server's address and port 3003 </summary>

![immich-machine-learning-url.png](/features/apps/hexos-compute/immich-machine-learning-url.png){.medium .framed}
</details>

7. Scroll to the bottom of **Machine Learning Settings** and click **Save**. Immich shows **Settings saved**.

<details>
<summary> Settings saved in Immich </summary>

![immich-settings-saved.png](/features/apps/hexos-compute/immich-settings-saved.png){.medium .framed}
</details>

To check that it works, click **Search your photos** in Immich. Type a word that describes one of your photos, such as `beach`, and press Enter. Pick a word you haven't searched for since Immich last restarted, because Immich remembers the answers to words you searched before. If photos come back, Immich is using the card. The photos that match the word best come first. If Immich shows **No results** for every word, check the address you typed.

<details>
<summary> A search for the word red, with sample pictures </summary>

![immich-search-results.png](/features/apps/hexos-compute/immich-search-results.png){.medium .framed}
</details>

### Good to know

- Immich's part can use up to 1.5 GB of the card's memory. This limit keeps room on the card for Local AI.
- While Hexi is answering, Immich's work on the card runs slower. Large photo jobs, such as a first import, are best left for a time when nobody is using Hexi.
- Any device on your home network can reach the address on port 3003. It has no sign-in. This is the same as the Ollama app's address.
- When you give the card back, the address stops answering. Turn Immich's own machine learning on again before you give the card back. [Give the card back](#give-the-card-back) shows how.

### If Immich's part doesn't start

The row shows a warning that starts with **Immich's photo search and face detection couldn't start on this card**, with a short code in parentheses.

<details>
<summary> Immich's part couldn't start on the card </summary>

![compute-immich-not-started.png](/features/apps/hexos-compute/compute-immich-not-started.png){.medium .framed}
</details>

Local AI keeps running on the card. HexOS tries again in 30 minutes. If you haven't pointed Immich at the card yet, wait until the warning is gone before you do. If you already have, searching your photos by words and face detection stop until Immich's part starts again. If the warning is still there the next day, contact HexOS support and tell them the code.

## Convert Jellyfin films on the card

> **Info:** This part works on the NVIDIA GeForce RTX 3080 12 GB only, and with Jellyfin 12.4.
{.is-info}

When a TV, phone or tablet can't play a film as it is, Jellyfin converts it while you watch. Without a graphics card, your server's processor does this work, and many processors are too slow for a 4K film. When HexOS Compute is running, Jellyfin can convert films on the same card Local AI uses. Hexi keeps answering while a film converts, a little slower than usual.

You don't need this if Jellyfin already converts films on other graphics in your server, such as the graphics built into your processor.

### Turn on films

1. In **Settings** > **Graphics cards**, find **Convert Jellyfin films on this card** on your graphics card. Click the switch next to it.
2. A dialog opens. Click **Turn on**.

> **Warning:** Jellyfin restarts, so anyone watching needs to press **Play** again. The same happens when you turn it off.
{.is-warning}

HexOS downloads the converter, which can take several minutes. The text under the switch tells you when it is ready. You don't need to change anything in Jellyfin.

To check that it works, play a film in Jellyfin, open the player's settings and choose a lower quality, so Jellyfin has to convert it.

### Good to know

- One film at a time converts on the card. If a second film needs converting at the same time, your processor converts that one.
- Some films always convert on the processor. Examples are films with subtitles burned into the picture and phone videos recorded sideways.
- If the card stops working in the middle of a film, Jellyfin goes on with the processor. The film may pause.
- When you give the card back, Jellyfin uses the processor again. The switch stays on, so films use the card the next time you turn on HexOS Compute.

### If films don't convert on the card

The text under the switch gives the reason:

| The text says | What to do |
|---|---|
| **HexOS can't use this card with Jellyfin** and a version number | Wait for a HexOS update. Jellyfin converts films on the processor until then. |
| **Jellyfin already converts films on other graphics** | Nothing. To use this card instead, open **Apps** > **Jellyfin**, click **Customize**, and set **Graphics card** to **None**. |
| **Jellyfin has its own JELLYFIN_FFMPEG setting** | Someone added that setting to the Jellyfin app in TrueNAS. Remove it there if you want to use this card. |
| **The converter on this card couldn't start** | Wait. HexOS tries again in 30 minutes. If the text is still there the next day, contact HexOS support and tell them the code in parentheses. |
| **This card's virtual machine was made before HexOS could convert films on it** | Contact HexOS support. |

## Give the card back

You can give the card back to your apps at any time.

> **Requirement:** If you followed [Point Immich at the card](#point-immich-at-the-card), turn Immich's own machine learning on again first. The next section shows how. If you never changed Immich, skip it.
{.is-success}

### Turn Immich's own machine learning on again

Do this before you give the card back. Without it, Immich can't search your photos by words or detect faces after the card is back.

1. Open the TrueNAS web interface. In HexOS, click **Settings** in the sidebar, click **TrueNAS**, then click the **TrueNAS** button. Sign in.
2. Click **Apps** in the TrueNAS sidebar, then click the **immich** row.
3. Click **Edit** on the **Application Info** card.
4. Under **Immich Configuration**, click the **Enable Machine Learning** checkbox so it has a check mark.
5. Scroll to the bottom of the screen and click **Update**.

Immich restarts and uses its own machine learning again. You don't need to change anything in Immich.

If you already gave the card back, Immich shows **No results** when you search by words. Follow the same steps now. Photo search and face detection work again after Immich restarts. The first search can take about half a minute.

### Give the card back in HexOS

1. In **Settings** > **Graphics cards**, find the **HexOS Compute** row on your graphics card. Click **Give the card back**.
2. A dialog opens. Click **Give it back**.

<details>
<summary> Give the card back dialog </summary>

![compute-give-back-dialog.png](/features/apps/hexos-compute/compute-give-back-dialog.png){.medium .framed}
</details>

On a B580, if the Immich app is installed, the dialog also reminds you to turn **Enable Machine Learning** on again first.

<details>
<summary> Give the card back dialog with the Immich reminder </summary>

![compute-give-back-dialog-immich.png](/features/apps/hexos-compute/compute-give-back-dialog-immich.png){.medium .framed}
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

### Do I need HexOS Compute to use my graphics card?

No. While HexOS Compute is off, the card stays with TrueNAS, and your apps can use it as they do today. The Ollama app can run models on it by itself. HexOS Compute is for when you want Hexi to use a Local AI engine that HexOS sets up, checks and looks after.

### Can I use HexOS Compute on TrueNAS 25.10?

Yes, with an NVIDIA GeForce RTX 3080 12 GB. An Intel Arc B580 needs TrueNAS 27. If your card isn't tested on your TrueNAS version, **Turn on** stays grayed out, and the reason names the version it needs.

### What happens if I change to a different graphics card?

Give the card back before you turn the server off to change it. HexOS makes the virtual machine for one kind of card. When you turn on HexOS Compute with a different supported card, HexOS makes a new virtual machine and doesn't use the old one again. The new one needs 90 GB free.

The old virtual machine stays on your server, turned off. The **Activity** card names it. To free its space:

1. On the **Activity** card, find the name of the old virtual machine. Write down the 12 letters and numbers after the last underscore (`_`). Each virtual machine HexOS Compute made has a different ending.
2. Open **VMs** > **Installed VMs**. The names look a little different there, because HexOS shows a space or a period in place of each underscore. For example, `hexoscompute_rtx3080_3f9a1c7e52bd` shows as `hexoscompute rtx3080.3f9a1c7e52bd`.
3. Click the virtual machine whose name starts with **hexoscompute** and has the same ending you wrote down. Check that it is turned off.
4. Uninstall it. [Uninstall](/features/vms#uninstall) explains the steps. Its disk only frees space if it is checked in the dialog.

> **Danger:** If you aren't sure which virtual machine is the old one, don't remove any virtual machine or disk. Contact HexOS support instead. Removing the wrong one deletes the disks you check.
{.is-danger}

### Do I need to set up Hexi or Open WebUI again?

If your app already uses the Ollama address on your server, keep that address. HexOS Compute uses it too.

### Do I lose my models?

No. HexOS Compute uses the Ollama app's models folder. When you give the card back, the Ollama app uses the same folder again.

### Does HexOS Compute change my photos or my Immich settings?

No. HexOS doesn't touch the Immich app, its settings, your photos or its database. The only changes are the ones you make yourself in [Point Immich at the card](#point-immich-at-the-card).

### Does Immich still work after I give the card back?

Your photos, albums and uploads keep working. If you pointed Immich at the card, searching by words and face detection only keep working when you turn Immich's own machine learning on again. Do that before you give the card back. If you forgot, you can still do it afterward. Follow [Turn Immich's own machine learning on again](#turn-immichs-own-machine-learning-on-again).

### Why can't I type in the URL field in Immich?

The Immich app locks the field while its own machine learning is on. Follow [Point Immich at the card](#point-immich-at-the-card) to turn it off first.

### Can I download a new model or change Local AI settings while HexOS Compute runs?

Not yet. While HexOS Compute runs, the Ollama app is stopped, and HexOS refuses changes that need it. Give the card back first, make the change, then turn HexOS Compute on again.

Other apps can't change your models either. For example, if you try to download a model from Open WebUI, it shows **HexOS Compute only answers questions. Give the card back in HexOS to add or remove a model.** This also protects you: no app on your network can delete your models or fill your pool with downloads.

### What happens when Hexi and another app ask at the same time?

HexOS Compute answers one question at a time. Hexi goes ahead of the other apps that are waiting. If an app's answer is already on its way, Hexi waits for that one to finish.

### How much text can an app send at once?

HexOS Compute limits the context, which is the amount of text a model works with at one time, to 32K tokens. A token is a word or part of a word. An app that asks for more gets 32K. More than that can stop Local AI on the card.

### An app says HexOS Compute can't use this model here. What does that mean?

The model was saved with a setting that HexOS Compute doesn't allow. For example, someone saved it in Open WebUI with a larger context. The message names the setting. In some apps the model still works, because HexOS uses the allowed value instead. In apps where HexOS can't change the value, you see this message. Use a model without that setting, or give the card back, save the model again without the setting, and turn HexOS Compute on again.

### Can I change how the card is shared while HexOS Compute runs?

No. **How it's shared** is hidden for the card while HexOS Compute has it. Give the card back first, then change it.

### What happens if my server restarts?

When HexOS starts again, it starts HexOS Compute again and checks that it works. You see this on the **Activity** card. On a B580, Immich's part starts again by itself a few minutes after the check passes.

If the check fails, HexOS gives the card back to your apps. If you pointed Immich at the card, photo search and face detection stop then. Follow [Turn Immich's own machine learning on again](#turn-immichs-own-machine-learning-on-again).

### What happens during a restore?

If you restore the HexOS Compute virtual machine in place, Local AI pauses while HexOS restores the disk. If the virtual machine was running before the restore, HexOS starts it again and checks the model on your graphics card.

In **Settings** > **Graphics cards**, wait for **Starting again** to change to **Running Local AI** before you use Hexi. You don't need to start the virtual machine yourself.

### What happens if HexOS Compute stops answering?

HexOS checks every 5 minutes that HexOS Compute answers. If it doesn't answer on two checks in a row, for example because its virtual machine stopped, HexOS starts it again and checks that it works. If that check fails, HexOS gives the card back to your apps. If you have a B580 and pointed Immich at the card, photo search and face detection stop then. Follow [Turn Immich's own machine learning on again](#turn-immichs-own-machine-learning-on-again).

While the row says **Starting again**, wait for HexOS to finish. It can take about 10 minutes from the time Local AI stops responding.

<details>
<summary> HexOS Compute restarting automatically </summary>

![compute-restarting.png](/features/apps/hexos-compute/compute-restarting.png){.medium .framed}
</details>

If you have a B580, HexOS checks Immich's part the same way. If it doesn't answer on two checks in a row, HexOS starts it again. Local AI keeps running, and the card stays with HexOS Compute.

### What happens if HexOS itself stops?

Before HexOS moves the card, it installs a recovery program on the server. The program works even when HexOS isn't running. After a server restart, it can undo an interrupted setup or return as soon as it confirms HexOS is stopped. During normal operation, it waits for two checks in a row to confirm HexOS is stopped.

- If HexOS stopped while turning on HexOS Compute or giving the card back, the program gives the card back to your apps. The Ollama app starts again if it was running before.
- If HexOS Compute is set up but its virtual machine is off, the program gives the card back too.
- If the Local AI virtual machine is running, the program leaves it running.

The program never deletes your models or other data. If the program returned the card, HexOS restores its previous sharing setting when it starts again.

If you pointed Immich at the card and the program returned it, photo search and face detection stop. Follow [Turn Immich's own machine learning on again](#turn-immichs-own-machine-learning-on-again).

### Does the virtual machine update itself?

No. Automatic updates are turned off inside the virtual machine. It keeps the versions HexOS tested on your card, because a newer version could stop Local AI from working on the card.

### Why do I see a virtual machine whose name starts with hexoscompute?

That is the virtual machine HexOS Compute runs in. HexOS manages it. It has no password or other way to sign in.

> **Warning:** Don't change, stop or delete this virtual machine yourself, unless HexOS told you it was made for your previous graphics card. If it stops, HexOS starts it again. To stop HexOS Compute, use **Give the card back** in **Settings** > **Graphics cards**.
{.is-warning}

### Can other devices on my network reach the virtual machine?

No. The virtual machine's firewall only lets your server reach it. Your apps reach Local AI through the server, at the Ollama app's address. On a B580, Immich reaches its part through the server too, on port 3003.

> **Help:** If something on this page doesn't match what you see, ask in the [HexOS Discord Community](https://discord.gg/fCW2htvYdz) or contact HexOS support.
{.is-troubleshooting}
