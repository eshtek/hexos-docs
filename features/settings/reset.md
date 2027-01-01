---
title: Reset
description: Unclaim a server and keep its data, or erase everything on it with System wipe
published: true
date: 2026-12-23T20:05:40.000Z
tags: settings, reset, unclaim, system wipe
editor: markdown
dateCreated: 2026-10-08T00:00:00.000Z
---

# Reset

**Reset** in **Settings** has two actions for the server you have open:

- **Unclaim system** removes this server from your HexOS account. Your pools and files stay on it. You can claim it again. Its license goes back to your account for another server.
- **System wipe** erases every pool on this server and removes HexOS, then the server waits to be claimed again.

These are the panel's own words.

**Restore previous** is shown too, but you cannot click it yet.

> **Danger:** **System wipe** erases the pools on the server, with everything on them: files, folders, apps and virtual machines. It cannot be undone. Make sure you have a copy of anything you still need.
{.is-danger}

## Where to find it

Click **Settings**. In the **System** group, click the **Reset** tile.

<details>
<summary> Reset tile in Settings </summary>

![settings-reset-tile.png](/reset/settings-reset-tile.png){.medium .framed}
</details>

The **Reset** panel explains each action and has a button for each.

<details>
<summary> The Reset panel </summary>

![reset-pane.png](/reset/reset-pane.png){.medium .framed}
</details>

> **Info:** Both actions only work on the hosted Command Deck at [deck.hexos.com](https://deck.hexos.com). If you use HexOS on your local network, HexOS shows **Hosted Command Deck Required**. Click **Continue on Hosted Deck** to go there.
{.is-info}

## Unclaim system

Unclaim takes the server off your account and leaves your pools, files and apps on the server. You can claim it again later.

What Unclaim also does:

- It removes the HexOS app and the HexOS access keys from TrueNAS. If the server is offline when you unclaim it, they stay on the server, and you can remove the app in TrueNAS yourself.
- It takes the server off the private network HexOS sets up between your servers.
- It clears this server's **Share hardware data** and **Share drive statistics** choices. Whoever claims the server next chooses again.
- It clears the server's activity history in HexOS.
- It pauses this server's own backups to other servers. The copies are kept.
- It deletes the buddy backups this server stores for other servers, but only after you confirm that in a separate dialog.

> **Warning:** If this server stores buddy backups for other servers, HexOS asks you to confirm that those backups will be deleted, and deletes them. Your own server's backups on other servers are kept.
{.is-warning}

1. Click **Unclaim system**.
2. Tick **I understand that my server will be removed from HexOS Command Deck and will not be accessible remotely.**
3. Click **Proceed with unclaim**.

The dialog says: **This removes the server from your HexOS account. Your pools, files and apps stay on the server. You can claim it again later. Its license goes back to your account for another server.**

<details>
<summary> Unclaim system </summary>

![unclaim-dialog.png](/reset/unclaim-dialog.png){.medium .framed}
</details>

HexOS goes to the dashboard and says **Your server has been disconnected from HexOS**.

To use the server with HexOS again, claim it from [Find your server](/getting-started/setup/CompleteSetup#find-your-server).

> **Info:** You cannot unclaim a server while it is being wiped. HexOS says **This server is being wiped. Wait for the wipe to finish.**
{.is-info}

### Claim the server again and keep your pool

To unclaim and reclaim a server without losing your pool, click **Settings** > **Reset** > **Unclaim system**. Then claim the server again from [Find your server](/getting-started/setup/CompleteSetup#find-your-server).

During the claim, skip pool creation. HexOS then restores your current array configuration instead of building a new one. See [Import existing pools](/getting-started/setup/CompleteSetup#import-existing-pools) for the screens.

## System wipe

### Start the wipe

1. Click **System wipe**.
2. Read what the wipe does. The dialog says: **This erases every pool on this server, with the files, apps and virtual machines on them, and deletes the share users. Then it removes HexOS and takes the server off your account.** and **Drives that are not in a pool are not touched. A pool that is offline or broken is not erased, and the wipe tells you which. Other TrueNAS settings stay as they are.**
3. Type the server's name and click **Proceed with wipe**.

<details>
<summary> System wipe </summary>

![system-wipe-dialog.png](/reset/system-wipe-dialog.png){.medium .framed}
</details>

4. HexOS asks again: **ARE YOU SURE?** It says **Last check. Every pool on this server will be erased. This cannot be undone.** Type the server's name once more and click **Yes, Delete everything**.

<details>
<summary> Are you sure? </summary>

![system-wipe-are-you-sure.png](/reset/system-wipe-are-you-sure.png){.medium .framed}
</details>

> **Info:** If this server stores buddy backups for other servers, HexOS then asks you to confirm that those backups will be deleted. If this server backs up its own folders to other servers, the Unclaim and System wipe dialogs add a line, for example: **This server backs up folders to 2 destination(s). Those copies are kept and can still be restored from the Backups panel. Delete them there if you want them gone.**
{.is-info}

### While the wipe runs

When the wipe starts, HexOS takes the server off the private network between your servers, pauses this server's own backups to other servers (the copies are kept), and deletes the backups it stores for other servers if you confirmed that.

HexOS covers the screen with **Wiping** and the server's name while the wipe runs. The dashboard and its controls are unavailable behind it.

<details>
<summary> The wipe has started </summary>

![system-wipe-started.png](/reset/system-wipe-started.png){.medium .framed}
</details>

The wipe screen shows these steps, each with a check mark when it is done:

1. **Check the connection to TrueNAS**
2. **Delete virtual machines**
3. **Delete network share users**
4. **Erase pools**: HexOS erases one pool at a time and waits until each erase has finished before it starts the next.
5. **Remove the HexOS app**
6. **Remove the server from your account**

<details>
<summary> The wipe's steps </summary>

![system-wipe-steps.png](/reset/system-wipe-steps.png){.medium .framed}
</details>

The wipe screen has no close button while the wipe runs. You can close the browser; the wipe keeps running. In the same browser, HexOS tells you how it ended when you come back. If it did not finish, HexOS tells you in any browser, as described below.

### When the wipe is done

When the wipe ends, the cover closes. HexOS says **Your server has been disconnected from HexOS** when it succeeds. If the wiped server is the one you have open, HexOS moves to your next server, or to setup if you have no other server.

<details>
<summary> The wipe is done </summary>

![system-wipe-done.png](/reset/system-wipe-done.png){.medium .framed}
</details>

The server is now off your account and waits to be set up again. It shows up in [Find your server](/getting-started/setup/CompleteSetup#find-your-server) with a **Claim** button.

## If the wipe did not finish

If a step did not work, HexOS tells you in two ways:

- **A notice** that says **The wipe of** and the server's name, **did not finish**. It lists each pool or step that did not finish, with the reason, for example a pool HexOS could not erase. The notice shows to the person who started the wipe, every time they sign in, in any browser, until they close it, or until a later wipe of the same server that they start finishes.
- **An email** to the person who started the wipe, with the same list.

<details>
<summary> The wipe did not finish </summary>

![system-wipe-not-finished.png](/reset/system-wipe-not-finished.png){.medium .framed}
</details>

What to know:

- If one pool cannot be erased, HexOS does not try the pools after it. Each one is listed as **Not attempted because an earlier erase failed. Its data is still on its drives.**
- A pool that TrueNAS lists but not as working is not erased. Its data is still on its drives, and the notice says so. A pool that sits on its drives but is not imported in TrueNAS is not erased either, and the notice does not name it. Drives that are in no pool are not erased.
- Anything listed may still be on the server. The email says how to finish. In most cases the server has left your account: set it up again from [Find your server](/getting-started/setup/CompleteSetup#find-your-server) and run **System wipe** once more. If the server is still on your account, run **System wipe** again.
- If HexOS cannot reach your server, it does not start the wipe and shows an error. If the connection is already gone when the wipe checks it, the wipe stops before it deletes virtual machines or erases pools, and the server stays on your account. If the connection drops while a pool is being erased or a virtual machine deleted, HexOS cannot tell how it ended and keeps the server on your account (see below). If it drops between steps and does not come back, the step that needed it is listed as not finished, and the server leaves your account.

### Restart the server, then run the wipe again

Sometimes HexOS cannot tell whether an erase is still running on the server, for example when the connection dropped while a pool was being erased or a virtual machine was being deleted. Then HexOS stops the wipe, and the server stays on your account. The notice says: **An erase may still be running, so the server stays on your account. Restart the server, then run the wipe again.**

<details>
<summary> Restart the server first </summary>

![system-wipe-restart-first.png](/reset/system-wipe-restart-first.png){.medium .framed}
</details>

Restart the server, then run **System wipe** again. HexOS checks the earlier erase before it starts.

Until the server restarts, HexOS refuses to unclaim it, to claim it, or to set it up again. There is one exception: you can unclaim a server that is offline and gone for good. See [If the server will never come back](#if-the-server-will-never-come-back). A new wipe is refused too, while HexOS cannot tell whether the earlier erase has ended. After the restart, with the server connected, HexOS checks again. If it still refuses, contact HexOS support. A refused wipe says why:

<details>
<summary> A wipe refused until the server restarts </summary>

![system-wipe-refused.png](/reset/system-wipe-refused.png){.medium .framed}
</details>

> **Warning:** The server stays on your account in this case on purpose. If it left your account while an erase was still running, it could be set up again, and the late erase could erase the new pools.
{.is-warning}

### If the server will never come back

You cannot restart a server that is broken, or a server where you installed TrueNAS again. You can still take the old server off your account while it is offline:

1. In HexOS, select the offline server.
2. Click **Unclaim Server**, then confirm that you want to unclaim it.
3. HexOS asks **Is this server gone for good?** Read the message and check **This server is gone for good, or TrueNAS was reinstalled on it.**
4. Click **Unclaim this server from HexOS**.

HexOS asks this only when it cannot tell whether an erase has ended and the server is offline. If the server is connected, restart it instead.

After a new TrueNAS installation, the computer appears in HexOS as a new server. Set it up from [Find your server](/getting-started/setup/CompleteSetup#find-your-server).

> **Warning:** Unclaim the server this way only if the old TrueNAS installation is gone. If the server still works, turn it on and restart it. If you unclaim it and it connects again later, you cannot claim it until it has restarted.
{.is-warning}

To see that a server restarted, HexOS compares its current start with the start it noted during the wipe. In rare cases HexOS could not note that start, for example because the connection was already failing. Then a restart does not help. If you unclaimed that server and it connects again, you cannot claim it, even after a restart. Contact HexOS support, or install TrueNAS again. After a new installation, it appears in HexOS as a new server.

## If HexOS refuses a wipe or an unclaim

When HexOS cannot start a wipe or an unclaim, it shows the reason and what to do. For example:

- **This server is being wiped. Wait for the wipe to finish.** (wipe and unclaim)
- A message that tells you to restart the server first, as described above (wipe and unclaim). If you cannot restart it, see [If the server will never come back](#if-the-server-will-never-come-back).
- **Something else is starting on this server right now. Try again in a moment.** (wipe) Another task, such as setup or an import, is starting on the server. Wait a moment and try again.
- A message that the server has no connection (wipe). Check that the server is on and connected, then try again.

> **Help:** Something not working? Ask in the [HexOS Discord Community](https://discord.gg/fCW2htvYdz), or email support@hexos.com with the notice text.
{.is-troubleshooting}

## Remove HexOS and go back to stock TrueNAS

You can turn the server back into a standard TrueNAS system without reinstalling it. Your pools, files and TrueNAS settings stay as they are.

1. In HexOS, [unclaim the server](#unclaim-system). This removes the HexOS app from TrueNAS while the server is online.
2. Open TrueNAS in your browser and sign in. Click **Apps**. If an app named **hexos** is still listed, delete it.
3. Click **System** > **Shell** and run this command:

   ```
   sudo rm /data/.vendor
   ```

4. Restart the server.

> **Info:** If you are already signed in as root, `sudo` does not ask for a password.
{.is-info}

The server is then a standard TrueNAS system. It no longer connects to HexOS and no longer shows up in **Find my server**.

To use HexOS on this server again, put the file back and start the service. Follow [Server unavailable or unreachable](/troubleshooting/connection#server-unavailable-or-unreachable), then claim the server.

> **Info:** Unclaim the server and remove the HexOS app before you run the command. While the HexOS app runs on a claimed server, HexOS puts the file back to keep the server connected.
{.is-info}

## Frequently asked questions

**Does Unclaim erase anything?**
Your pools, files and apps stay on the server. Unclaim removes the HexOS app from TrueNAS. Apart from that, the only thing deleted is buddy backups it stores for other servers, and HexOS asks you first. In HexOS, the server's activity history and data sharing choices are cleared.

**What is the difference between Unclaim and System wipe?**
Unclaim takes the server off your account and removes the HexOS app. System wipe also erases every pool on the server.

**Can I undo a System wipe?**
No. Once a pool is erased, HexOS cannot bring it back.

**Do I need to keep the page open during a System wipe?**
No. The wipe runs on HexOS's side, not in your browser.

**I closed the "did not finish" notice. Can I see it again?**
The notice does not come back. The email has the same list. If the server is still on your account, the wipe and its steps also stay in Activity.
