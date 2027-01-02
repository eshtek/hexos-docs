---
title: Complete server setup
description: Log in, find your server, check its hardware, choose how to use your drives and finish setup
published: true
date: 2026-12-23T21:10:00.000Z
tags: setup, storage, pools, getting started
editor: markdown
dateCreated: 2026-06-08T15:41:10.493Z
---


# Complete server setup

After installation, find your server, give it a name, assign a license, review its hardware and choose how to use its drives. New pool creation waits for **Finish setup**. Drive formatting is different: clicking **Format all drives** immediately starts erasing the eligible drives shown, without another confirmation dialog.

## Before you start

You need:

- Your **HexOS account email and password** to sign in to the Command Deck.
- The **TrueNAS administrator password** you chose during installation. The setup wizard asks for it after you find your server.
- Your **server connected to your router** with a network cable.
- A **computer on the same network** as your server.

## Log in to HexOS

**First-time setup requires your HexOS account.** Open [deck.hexos.com](https://deck.hexos.com) and sign in with the email and password you used to buy HexOS. If you see two buttons, click **Sign in with HexOS**. Do not choose **Sign in with TrueNAS** for setup. A TrueNAS sign-in cannot claim the server or assign its license.

If you already signed in with TrueNAS, open [deck.hexos.com](https://deck.hexos.com) in a new tab and sign in with your HexOS account to continue. If you do not have an account yet, [sign up on the HexOS hub](https://hub.hexos.com/).

<details>
<summary> The sign in page </summary>

![log-in.png](/complete-setup/log-in.png){.medium .framed}
</details>

After setup, you can also use a TrueNAS administrator account for local server tasks. See [what each sign-in lets you do](/troubleshooting/local-access#which-sign-in-should-i-use).

## What every screen looks like

- Setup shows progress after the initial discovery screens. **Exit** is offered when your account already has a configured server; a first-time owner does not see it.
- On a wide screen, the title, explanation and **Continue** button are on the left, with cards on the right. On a narrower screen, they stack in one column.
- A card with an arrow opens an info panel with more details.

## Find your server

On the first screen, click **Find my server**. HexOS looks for servers on your network. If you still need to install HexOS, click **Create a USB installer** instead.

<details>
<summary> The first setup screen </summary>

![setup-welcome-screen.png](/complete-setup/setup-welcome-screen.png){.medium .framed}
</details>

Each server that HexOS finds is one row:

- A new server has a **Claim** button. Click it to add the server to your account.
- A server you started to set up before shows **Continue setup**.

<details>
<summary> A server found on the network </summary>

![server-found-claim-button.png](/complete-setup/server-found-claim-button.png){.medium .framed}
</details>

### If your server does not show up

Click **Having problems?**. It lists the things to check first.

If your computer is on a different network from your server, you can enter the public IP address of the server's network:

1. In **Having problems?**, click **entering the server IP manually**.
2. Type the public (WAN) IP address of the network your server is on, then click **Continue**. A private address, such as 192.168.1.10, is not accepted.
3. Sign in with the server's TrueNAS administrator account. For a regular HexOS install, that's the `truenas_admin` password. If you installed HexOS from the TrueNAS app catalog, check **I installed HexOS from the TrueNAS app catalog** and type the account name too.
4. Click **Find my server**. After a few seconds, HexOS opens the next step for the server that accepted your sign-in, with the password already filled in.

If no server matches, HexOS shows one message for every case: a wrong password, a wrong address and no server at that address all look the same. HexOS also shows that message when more than one unclaimed HexOS server shares the address. In that case, or if your network is set up in a custom way, use the server's ID instead:

1. In the same window, click **Use server ID instead**.
2. Open TrueNAS in your browser and sign in. Click **System** > **Shell** and run `sha256sum /etc/hostid`.
3. Copy only the first 64 characters of the output, the letters and numbers before the space.
4. Paste them into **Server ID**. If you installed HexOS from the TrueNAS app catalog, check **I installed HexOS from the TrueNAS app catalog**.
5. Click **Continue to sign in**.

If HexOS cannot look for servers at all, the card says **We could not look for servers. Check this device's internet connection.** Check the internet connection of the computer you are using, then click **Try again**. While this message shows, the buttons on the server rows, such as **Claim**, cannot be clicked.

<details>
<summary> The search failed </summary>

![find-server-error.png](/complete-setup/find-server-error.png){.medium .framed}
</details>

If nothing is found for about 15 seconds, the card says **No server found yet. We will keep looking.** HexOS keeps looking. If it knows something about a server you removed from your account, a line tells you what to do, for example **A server you removed was last seen on another network. Join that network and turn off any VPN.** Click **Try again** to look again right away.

<details>
<summary> No server found yet </summary>

![find-server-empty.png](/complete-setup/find-server-empty.png){.medium .framed}
</details>

If you can open TrueNAS but your new server still does not appear, see [First setup still cannot find your server](/troubleshooting/connection#first-setup-still-cannot-find-your-server). It explains when to contact support and how to reuse your installation USB if support recommends a fresh install.

### Already set up

If a server finishes its setup somewhere else while you are on this screen, for example in another browser tab, it is listed as **Already set up**. Click **Open dashboard** to go to it.

<details>
<summary> Already set up </summary>

![find-server-already-set-up.png](/complete-setup/find-server-already-set-up.png){.medium .framed}
</details>

## Server basics

Enter a name for your server, pick your time zone, and type the admin password you chose when you installed HexOS. Use 2 to 15 characters for the name: letters, numbers or hyphens, without spaces. Start with a letter and end with a letter or number, for example **HexOS-Server**.

<details>
<summary> Server basics </summary>

![server-basics.png](/complete-setup/server-basics.png){.medium .framed}
</details>

> **Info:** Claiming needs the default `truenas_admin` user and its password. If your server only has the `root` user, for example after upgrading from an older TrueNAS version, open TrueNAS and add a new user named `truenas_admin`. Give it the **Full Admin** role and a password, then use that password here.
{.is-info}

If the password is refused, click **Change keyboard layout**, choose the keyboard you typed the password on when you installed HexOS, and click **Confirm**.

<details>
<summary> Change keyboard layout </summary>

![change-keyboard-layout.png](/complete-setup/change-keyboard-layout.png){.medium .framed}
</details>

## License

After claiming the server, review the license shown for it. If a suitable license is available in your account, choose it and click **Continue**. Setup checks the server's coverage before moving on. A Buddy Backup-only license does not provide the server controls needed for storage setup. If the license information cannot be read, use the retry control and wait for a confirmed result.

<details>
<summary> A license assigned to this server </summary>

![license.png](/complete-setup/license.png){.medium .framed}
</details>

> **Info:** The Personal plan covers up to four drives in storage pools. Only drives in a pool count. The boot drive and unused drives do not, and a spare drive counts only once it takes the place of a failed drive.
{.is-info}

## Health and capabilities

HexOS checks your hardware and shows four cards: **System**, **Storage**, **Applications** and **Virtualization**. Each card has one status line. Click a card to see the details.

<details>
<summary> Health and capabilities </summary>

![health-and-capabilities.png](/complete-setup/health-and-capabilities.png){.medium .framed}
</details>

- The **Storage** panel lists every drive. A drive that already holds data says so. Reading this changes nothing.
- The **Virtualization** info panel shows what your server needs to run virtual machines: 4 processor cores, 8 GB of memory, and **Virtualization features enabled in BIOS**.

<details>
<summary> The storage panel </summary>

![storage-panel.png](/complete-setup/storage-panel.png){.medium .framed}
</details>

<details>
<summary> The virtualization panel </summary>

![virtualization-panel.png](/complete-setup/virtualization-panel.png){.medium .framed}
</details>

### When a card needs a look

The **System** and **Storage** cards say **No issues detected** when nothing is wrong. Otherwise they say **Attention required** or **Issues detected**, and the card's panel always says why. Click the card to read the reason.

Problems with your pools and drives are listed first in the **Storage** panel, for example **A pool has no scheduled health check.** or **One or more of your storage pools is being reported as unhealthy.** They are never listed on **System**.

<details>
<summary> A pool problem in the storage panel </summary>

![health-storage-reason.png](/complete-setup/health-storage-reason.png){.medium .framed}
</details>

Problems with the whole server are listed first in the **System** panel, for example a TrueNAS version that is too old, temperatures out of range, or **Your server's memory changed. We recommend running a memory test to verify it before storing important data.**

<details>
<summary> A server problem in the system panel </summary>

![health-system-reason.png](/complete-setup/health-system-reason.png){.medium .framed}
</details>

When Hardware Advisor is available for your server and the server shares hardware data with HexOS, the panels also show Hardware Advisor warnings about parts with known problems. When a part is marked but its details did not arrive, the part says **Hardware Advisor details are unavailable.** and its card says **Details unavailable** instead of **No issues detected**. Missing details do not establish that the part has no known issue. See [Health & Capabilities](/features/health-and-capabilities) for hardware data sharing.

<details>
<summary> Details unavailable </summary>

![health-details-unavailable.png](/complete-setup/health-details-unavailable.png){.medium .framed}
</details>

If a drive or part is missing from the list, click **Something missing?**. It lists what to check.

<details>
<summary> Something missing </summary>

![something-missing.png](/complete-setup/something-missing.png){.medium .framed}
</details>

## Import existing pools

Replacing a failed boot drive? Start with [Recover HexOS after a boot drive fails](/troubleshooting/failed-boot-drive) before you continue setup.

You only see this screen when your drives already hold storage pools. It lists two kinds of pools:

- **Pools from another server**, for example drives you moved from an older server. Their cards say **Previously used on** and the other server's name.
- **Pools already on this server**, for example after you reset HexOS, or on a server that ran TrueNAS before. Their cards say **Already on this server**.

A pool that is not imported yet shows an estimate, such as **About 16.28 GB usable storage**. The final usable size is read after import, so it may differ from the estimate. If HexOS cannot estimate it, the card says **Size shown after import**.

<details>
<summary> A pool whose size will be shown after import </summary>

![import-size-unknown.png](/complete-setup/import-size-unknown.png?v=20261117){.medium .framed}
</details>

### Pools from another server

Every pool that can be imported starts switched on. Click a pool to see its drives, or to switch it off. Your files come with a pool you import. After setup, the **Folders** screen offers to restore the pool's folders. If the pool holds compatible Apps storage, its installed apps can return too. Check them after setup. Users and virtual machines were saved on the previous server's boot drive and stay behind, so you add your users again after setup.

<details>
<summary> Import existing pools </summary>

![import-existing-pools.png](/complete-setup/import-existing-pools.png){.medium .framed}
</details>

<details>
<summary> A pool and its import switch </summary>

![import-pool-panel.png](/complete-setup/import-pool-panel.png){.medium .framed}
</details>

### Pools already on this server

A pool already on this server starts as **Will be kept with its contents.** Click its card to see what is on it: its drives, its folders and Time Machine backups, and its apps when your apps run from it. Under **On this server, not in this pool**, the panel lists the server's users and virtual machines. To let the pool go, click the **Keep this pool** switch so it is off. Its drives are then offered for new pools.

<details>
<summary> Pools already on this server </summary>

![import-pools-on-this-server.png](/complete-setup/import-pools-on-this-server.png){.medium .framed}
</details>

A pool you let go is erased at **Finish setup** only if a new pool uses one of its drives. Then the whole pool is erased, even if the new pool uses only one of its drives. If no new pool uses its drives, it stays as it is. See [How starting fresh works](/getting-started/setup/start-fresh).

### Import or skip

Click **Import** to keep the pools that are switched on. Click **Skip** to keep none of them, including the pools already on this server. Skipping every pool is how you start fresh. Both buttons wait until the pools already on this server are listed.

> **Danger:** A pool you switch off or skip is not kept. Its drives are offered for new pools. If you put them in a new pool and finish setup, they are erased. For a pool already on this server, the whole pool is erased.
{.is-danger}

When a pool is left out, HexOS asks you to confirm in the **Skip import** dialog. Tick the box and click **Confirm**. Skipping an import does not itself erase the pool. Later formatting or confirming a new pool can erase selected drives; read each warning before continuing.

<details>
<summary> Skip import </summary>

![skip-import-dialog.png](/complete-setup/skip-import-dialog.png){.medium .framed}
</details>

### While pools are imported

When you open this screen, setup first asks your server whether an import is already running, for example one you started before you reloaded the page. **Import** and **Skip** wait for that answer.

After you click **Import**, **Import** and **Skip** cannot be clicked while the import is running. Each card stays visible and shows how far its import is. Setup waits for the server to say each import is over, however long that takes. When every pool you kept is in, setup moves to the next screen by itself.

<details>
<summary> A pool being imported </summary>

![import-in-progress.png](/complete-setup/import-in-progress.png){.medium .framed}
</details>

If an import does not work, the card says why:

- **This pool was not imported.** The import is over and the pool is not on the server. Click **Retry import** to try again, or **Skip** to leave the pool out.
- **The import failed.** The server reported that the import failed. Click **Retry import** or **Skip**.

<details>
<summary> This pool was not imported </summary>

![import-not-imported.png](/complete-setup/import-not-imported.png){.medium .framed}
</details>

<details>
<summary> The import failed </summary>

![import-failed.png](/complete-setup/import-failed.png){.medium .framed}
</details>

If setup cannot tell yet how an import went, for example because the connection dropped or the server restarted, the card says **We cannot confirm this import yet.** and the screen says **We cannot confirm the import yet. Check again before you retry or skip.** Click **Check again**. **Import** and **Skip** wait until setup can tell, so you never act on a guess.

<details>
<summary> We cannot confirm this import yet </summary>

![import-check-again.png](/complete-setup/import-check-again.png){.medium .framed}
</details>

### If an imported pool is locked

If you left setup after importing your pools, click **Continue** on the **Health and capabilities** step when you return. HexOS checks the pools you already imported. If you see **Check again**, click it to retry the check. You don't need to import the same pool twice.

An encrypted pool can come in locked, because the key that opened it stayed with your previous system. Its card says **Imported, but locked. Nothing on it can be read until it's unlocked.** Your files are still on the pool.

<details>
<summary> An imported pool that is locked </summary>

![import-locked.png](/complete-setup/import-locked.png){.medium .framed}
</details>

1. Click the pool.
2. Enter its **Passphrase**, or choose its **Key file**. The key file is the `.json` file TrueNAS asked you to save when the pool was made, or one from **Export Keys** on the previous system.

   <details>
   <summary> Unlock with a passphrase </summary>

   ![unlock-pool-passphrase.png](/complete-setup/unlock-pool-passphrase.png){.medium .framed}
   </details>

   <details>
   <summary> Unlock with a key file </summary>

   ![unlock-pool-key-file.png](/complete-setup/unlock-pool-key-file.png){.medium .framed}
   </details>

3. Click **Unlock**.

A folder can have its own key. If that key is in the file you chose, HexOS can unlock the folder along with the pool. If the key is missing, the folder stays locked. Keep a copy of any separate folder keys.

A pool that uses a key file opens by itself after that. A pool that uses a passphrase locks again each time the server restarts.

You can continue with a pool still locked, but setup can't finish while every pool is locked. If setup stops with **Every pool on this server is encrypted and locked**, unlock a pool in TrueNAS under **Datasets**, then try again.

## Drives that need formatting

Setup can show **Some drives need to be reformatted** before storage planning.

<details>
<summary> Drives that need formatting </summary>

![format-initial.png](/complete-setup/format-initial.png){.medium .framed}
</details>

> **Danger:** **Format all drives** immediately starts erasing every eligible drive shown. There is no separate drive selector or second confirmation. Read the full list first and stop if it includes data you need.
{.is-danger}

Before formatting starts, **Skip** leaves these drives out of the pool plan. Drives requiring this format cannot be used in pools until it finishes. While formatting is running, **Skip** is disabled. Formatting continues on the server even if you leave the page.

<details>
<summary> Formatting in progress </summary>

![format-running.png](/complete-setup/format-running.png){.medium .framed}
</details>

> **Tip:** To check whether a format is still running on a drive, open TrueNAS in your browser and click **System** > **Shell**. Run `sudo sg_requests --progress /dev/sdX`, replacing `sdX` with the drive's device name, for example `sda`. If nothing is output, no format is still in progress on that drive.
{.is-tip}

Watch each drive's status: **Formatting…**, **Done**, **Format failed** or **Status unavailable**. **Continue** becomes available when all drives are done and the page says **All drives have been reformatted.** Do not treat an unavailable status as completion.

<details>
<summary> Formatting failed </summary>

![format-failed.png](/complete-setup/format-failed.png){.medium .framed}
</details>

<details>
<summary> Formatting status unavailable </summary>

![format-unavailable.png](/complete-setup/format-unavailable.png){.medium .framed}
</details>

<details>
<summary> Formatting completed </summary>

![format-done.png](/complete-setup/format-done.png){.medium .framed}
</details>

## New storage pools

Choose how to use the drives that are free:

- **Let HexOS decide:** HexOS plans the pools for you, asking what matters most when more than one drive is free.
- **I'll configure myself:** choose the drives and the layout yourself.
- **Use imported pools only:** create nothing new. You only see this when you kept a pool.

<details>
<summary> New storage pools </summary>

![new-storage-pools.png](/complete-setup/new-storage-pools.png){.medium .framed}
</details>

### While HexOS checks the storage

HexOS reads the pools already on your server before you can go on. While it does, the screen says **We're still checking the storage already on this server.** and **Continue** is gray. This can take a couple of minutes on some servers. You can already choose an option. **Continue** becomes available by itself when the check is done. You do not need to refresh the page. If the check fails, follow the steps in the next section.

The same message can show on **Recommended layout**, **Build your storage** and **Almost done!**, where the button is **Finish setup**.

<details>
<summary> We're still checking the storage already on this server </summary>

![checking-storage.png](/complete-setup/checking-storage.png){.medium .framed}
</details>

### If the pools cannot be read

If HexOS cannot read the pools on your server, the screen says **We could not read the pools on this server.** Click **Try again**. **Continue** waits until the pools are read, because setup must know which pools you keep. The same message can show on **Import existing pools**, **Recommended layout**, **Build your storage** and **Almost done!**.

<details>
<summary> We could not read the pools on this server </summary>

![pools-read-failed.png](/complete-setup/pools-read-failed.png){.medium .framed}
</details>

## Recommended setup

### Choose what matters most

The **What matters most?** screen changes with the number of drives free for new pools.

With **one free drive**, HexOS skips this question and goes straight to **Recommended layout**. One drive cannot protect its data if it fails.

<details>
<summary> Recommended layout with one free drive </summary>

![recommended-one-drive.png](/complete-setup/recommended-one-drive.png){.medium .framed}
</details>

With **two free drives**, choose **Most space** or **Most protection**. **Most protection** is selected until you choose. For two drives of the same kind and similar size:

- **Most space** combines them in a stripe. If either drive fails, all data on the pool is lost.
- **Most protection** uses a mirror: each drive holds a full copy, so one can fail without losing the pool's data.

<details>
<summary> What matters most with two free drives </summary>

![what-matters-most-two-drives.png](/complete-setup/what-matters-most-two-drives.png){.medium .framed}
</details>

> **Info:** Hard drives and SSDs stay in separate pools, and HexOS groups drives of similar sizes. If your two drives cannot share a pool, either choice can leave you with separate, unprotected pools. Check the recommended layout before you finish.
{.is-info}

With **three or more free drives**, choose one:

- **Most space** prioritizes usable space.
- **Balanced** adds more protection to bigger groups of drives.
- **Most protection** prioritizes surviving more drive failures and uses more space for protection.

<details>
<summary> What matters most </summary>

![what-matter-most.png](/complete-setup/what-matter-most.png){.medium .framed}
</details>

### Check the recommended layout

Each card is one pool. It shows the pool's name, its number of drives, its usable space, and how many drives can fail without losing data. Below the pools, you see the pools you kept and any drives that were not used.

<details>
<summary> Recommended layout </summary>

![recommended-layout.png](/complete-setup/recommended-layout.png){.medium .framed}
</details>

Click a pool to see why HexOS chose this layout and which drives are in it. From there you can:

- Click **Edit** to change the pool's drives or layout.
- Click **Rename** to give the pool another name.
- Click **Remove** to take the pool out of the plan.

<details>
<summary> A pool in the recommended layout </summary>

![recommended-pool-panel.png](/complete-setup/recommended-pool-panel.png){.medium .framed}
</details>

If you kept pools, click the card below the new pools that counts them, for example **2 imported pools**. For each pool you kept, the panel shows how much space is used, how many drives can fail, and a line when the pool is not healthy. Under **Also on this server**, it lists what is already there and stays: the server's users, its apps when the pool they run from is kept, its virtual machines whose disks are on kept pools, and the folders (shared or not) and Time Machine backups on the pools you kept. Click a group to see what is in it. Anything HexOS could not read says so.

<details>
<summary> The pools you kept </summary>

![kept-pools-panel.png](/complete-setup/kept-pools-panel.png){.medium .framed}
</details>

> **Info:** A pool counts every drive as the size of its smallest drive, so HexOS only puts drives of similar sizes together. Hard drives and SSDs never share a pool. A drive that does not fit a pool is listed as not assigned, with the reason.
{.is-info}

## Custom setup

The **Build your storage** screen starts with **No storage pools**. Click **Add pool**.

<details>
<summary> Build your storage </summary>

![build-your-storage.png](/complete-setup/build-your-storage.png){.medium .framed}
</details>

In the **Add pool** dialog:

1. Tick the drives for the pool.
2. Choose a **Layout**. The list only shows what your number of drives allows.
3. Check the usable space and how many drives can fail.
4. Click **Continue**, review the pool, and click **Save**. There is no erase consent box in this dialog: the pool is added to your plan, and nothing is built yet. If you click **Continue** right after a change, it waits for the new figures, then moves on by itself.

Once every drive is in a pool, **Add pool** cannot be clicked.

<details>
<summary> Add pool </summary>

![add-pool-dialog.png](/complete-setup/add-pool-dialog.png){.medium .framed}
</details>

<details>
<summary> Confirm the pool </summary>

![create-pool-confirm.png](/complete-setup/create-pool-confirm.png){.medium .framed}
</details>

Hard drives and SSDs (including NVMe drives) are different kinds of drive. Once you tick drives of one kind, each drive of the other kind says **Different kind of drive. Mixing slows the whole pool.** You can still tick it.

<details>
<summary> A different kind of drive </summary>

![add-pool-different-kind.png](/complete-setup/add-pool-different-kind.png){.medium .framed}
</details>

> **Warning:** If you choose a layout that does not protect your data well, HexOS shows a warning that explains the risk. The choice is still yours.
{.is-warning}

<details>
<summary> A layout warning </summary>

![layout-warning.png](/complete-setup/layout-warning.png){.medium .framed}
</details>

## Finish setup

The **Almost done!** screen is your last look. It lists the server's name and time zone. Each pool has its own card with a drive icon, usable space, protection and a **New** or **Imported** badge. Pools you kept on the same server also use **Imported**.

<details>
<summary> Almost done </summary>

![almost-done.png](/complete-setup/almost-done.png){.medium .framed}
</details>

If a new pool uses drives from a pool already on this server, **Almost done!** marks that pool, for example **The Storage pool on this server now - everything on it will be erased**. The box to tick then says so too. **How starting fresh works** opens [How starting fresh works](/getting-started/setup/start-fresh).

<details>
<summary> Almost done with pools to be erased </summary>

![almost-done-erase.png](/complete-setup/almost-done-erase.png){.medium .framed}
</details>

Each pool you kept shows its used space, how many drives can fail, and its own folders, Time Machine backups and apps when that pool holds them. A pool that needs a look has another line, for example **This pool is not healthy (DEGRADED).** A separate **Already on this server** line counts users and virtual machines that stay. Contents on a pool that will be erased are not counted as kept.

When you keep anything, a pool or anything already on the server, a second box asks you to confirm it: **I understand what I'm keeping.** It is separate from the erase box, and you tick each box that applies. An imported-only plan does not need an erase consent. If what you keep changes before you finish, the box is cleared and asked again. It also shows when something on the server could not be read. When nothing is kept and everything was read, there is no second box.

<details>
<summary> Almost done with pools you keep </summary>

![almost-done-keep.png](/complete-setup/almost-done-keep.png){.medium .framed}
</details>

> **Danger:** When you click **Finish setup**, the drives in the new pools are erased, and so are the pools marked to be erased. Make sure nothing on them is still needed.
{.is-danger}

Tick any consent boxes shown, then click **Finish setup**. **Finish setup** waits until the pools on the server have been read. Each step gets a check mark as it finishes. Click **Go to the dashboard** when setup is done. Hardware tests are selected after setup from the checklist or the relevant settings, not from a test-selection step in this wizard.

<details>
<summary> Working on it </summary>

![working-on-it.png](/complete-setup/working-on-it.png){.medium .framed}
</details>

<details>
<summary> Your server is ready </summary>

![your-server-is-ready.png](/complete-setup/your-server-is-ready.png){.medium .framed}
</details>

> **Info:** If a drive for a new pool is unplugged or swapped after you saw the summary, setup stops before it changes anything and asks you to check the plan again.
{.is-info}

## Imported pool location

A pool you bring from another NAS can have a different folder location. For example, HexOS expects a pool named **Media** at `/mnt/Media`. An imported pool might be at `/mnt/mnt/Media`. Your files can still be on the disks even when HexOS cannot reach them.

If setup stops on the pool used for apps, leave the pool and its files in place. Send [HexOS support](mailto:support@hexos.com) the pool name and the message shown in setup. Support can help you check which shares and apps use that location before you change it. Once the pool is available at the expected location, click **Try again**.

<details>
<summary> Setup stopped on the Apps pool </summary>

![Setup shows where the Apps pool was found and where HexOS expects it](/complete-setup/imported-pool-location-required.png){.medium .framed}
</details>

If setup says it can continue, finish setup. HexOS can use the other pools. For help with the pool named in the message, send its name to [HexOS support](mailto:support@hexos.com).

<details>
<summary> Setup can continue with another pool unavailable </summary>

![Setup identifies the pool HexOS cannot access](/complete-setup/imported-pool-location-optional.png){.medium .framed}
</details>

## After setup

Hardware checks are recommended and do not lock storage. You can create folders, install apps and create virtual machine disks without passing or skipping them. The server is unavailable while it restarts and runs a memory test. See [New server checklist](/getting-started/setup/new-server-checklist).

Automatic app backup setup is on hold. A proposed destination in your storage plan does not start nightly copies. If you already have a schedule, check the last successful copy and which folders it covers. See [App backups](/features/storage/app-backups).

> **Help:** Something not working during setup? See [Troubleshooting](/troubleshooting) or ask in the [HexOS Discord Community](https://discord.gg/fCW2htvYdz).
{.is-troubleshooting}

## Check apps from an imported pool

Click **Apps** > **Installed apps**. Open each retained app and check its status. If it says **Stopped**, click **Start**. Wait for **Running**, then click **Launch**. Sign in and check the files and settings you expect before relying on the app.

<details>
<summary> Start an imported app if it is stopped </summary>

![imported-app-start.png](/complete-setup/imported-app-start.png){.medium .framed}
</details>

If an expected app is missing or cannot start, contact [HexOS support](mailto:support@hexos.com) before reinstalling it or changing its storage paths. Keep the original data and backups.

## Show the welcome banner again

After setup, the welcome offers shortcuts to storage, hardware checks, users, folders and apps. If you dismissed it, you can show it again for the server you have open.

Click **Settings**, then the **First-time setup** tile.

<details>
<summary> First-time setup in Settings </summary>

![first-time-setup-tile.png](/complete-setup/first-time-setup-tile.png){.medium .framed}
</details>

The dialog asks **Would you like to see the welcome again?** Click **Re-enable**.

<details>
<summary> Re-enable the welcome banner </summary>

![first-time-setup-confirm.png](/complete-setup/first-time-setup-confirm.png){.medium .framed}
</details>

The welcome opens again. This restores the welcome banner; it does not reset your server or restart server setup.

<details>
<summary> The welcome reopened </summary>

![welcome-reopened.png](/complete-setup/welcome-reopened.png){.medium .framed}
</details>
