---
title: Storage
description: Review pools and drives, replace a drive, delete an extra pool and understand storage growth.
published: true
date: 2026-11-25T18:25:00.000Z
tags: 
editor: markdown
dateCreated: 2026-06-08T15:40:57.001Z
---

# Storage
This is where you'll find your pools, drives and handle storage related tasks.

This screen allows you to
- Create new pools.
- Swap drives.
- Fix problems related to storage.

## Creating storage pools

A pool combines drives into storage. Its layout determines how much space is available and how many drive failures it can tolerate. A single drive has no redundancy; a mirror adds protection, while supported RAIDZ layouts also allow later capacity growth.

**New pool** does not ask you to choose an encryption key. To encrypt a folder, create the pool first, then open **Folders**. The **Encryption** step in the new-folder wizard applies to that folder. See [Encrypted folders](/features/folders/encryption) for the available choices.

> **Danger:** Creating a pool erases the selected drives. Check their identities and keep a separate backup of anything you need before continuing.
{.is-danger}

1. Open **Storage** and click **New pool**. Choose a configuration offered for the unused drives, then click **Continue**.

<details>
<summary> Choose a pool configuration </summary>

![Choose a pool configuration](/storage/pool-create-configuration.png){.medium .framed}
</details>

2. In **Drives**, check the drives you want to use. Read the usable-capacity and protection summary. Review the drive-test warning; an offered drive is not necessarily tested or healthy. Click **Continue**.

<details>
<summary> Select drives and review protection </summary>

![Select drives and review protection](/storage/pool-create-drives.png){.medium .framed}
</details>

3. Enter a display name in **Pool name (optional)**, then click **Continue**.

<details>
<summary> Name the pool </summary>

![Name the pool](/storage/pool-create-name.png){.medium .framed}
</details>

4. Review every listed drive. Check **I understand that any existing data on the selected drives will be permanently deleted.** only after confirming the selection, then click **Create pool**.

<details>
<summary> Confirm the drives that will be erased </summary>

![Confirm the drives that will be erased](/storage/pool-create-review.png){.medium .framed}
</details>

5. Wait for creation to finish. Open the resulting pool and check the drive count, layout, capacity and protection. A submitted request alone is not a completed pool.

<details>
<summary> The completed three-drive RAIDZ1 sample pool </summary>

![The completed three-drive RAIDZ1 sample pool](/storage/pool-created-details.png){.medium .framed}
</details>

## Replacing drives

Drives can fail. A redundant pool can rebuild a replacement drive when enough working copies or parity remain. Check the actual pool health and keep a backup before starting a replacement.

The storage interface will show an alert when there are problems relating to your pools and drives. When drives start showing errors on [SMART](https://www.truenas.com/docs/scale/25.10/scaletutorials/storage/disks/drivehealthmanagement/index.html#smart-tests-options-for-community-edition) tests, having I/O problems, or go missing entirely, you'll see visual indicators right in the interface. 

When a drive needs replacement, HexOS will look at your available unused drives and suggest suitable replacements.  

If you don't yet have a replacement drive, check out our guide before buying [selecting drives](/articles/selectingDrives).

### How to replace a drive

1. Connect a suitable replacement drive. Open **Storage**, click the affected pool, then click **View drives**.

<details>
<summary> Open the pool and its drives </summary>

![Open the pool and its drives](/storage/pool-expanded.png){.medium .framed}
</details>

2. Click the drive being replaced. Check its device and serial number, then click **Replace**. Do not identify a physical drive by its position in the list alone.

<details>
<summary> Identify the drive before replacing it </summary>

![Identify the drive before replacing it](/storage/pool-replace-source.png){.medium .framed}
</details>

3. Choose the unused target under **Select Replacement Drive**. Read every warning. If the pool has no protection during rebuilding, you must acknowledge that warning before continuing.

> **Danger:** The replacement drive's existing contents will be erased. Keep the old connected drive in place until rebuilding finishes. A degraded pool may not survive another drive failure.
{.is-danger}

4. Check the target again, then click **Replace Drive**.

<details>
<summary> Confirm the unused replacement drive </summary>

![Confirm the unused replacement drive](/storage/pool-replace-confirm.png){.medium .framed}
</details>

5. Open the bell, then **Jobs**, to monitor replacement activity. Wait for the activity and rebuilding to finish. Reopen the pool and check that the replacement is present and the pool has no unresolved errors. Check that sample files still open before removing the old drive.

<details>
<summary> The sample pool after a completed replacement </summary>

![The sample pool after a completed replacement](/storage/pool-replaced.png){.medium .framed}
</details>

## Growing your storage

As your server usage grows, you might need more storage capacity. HexOS gives you options to expand your storage.

### Add a drive to a RAIDZ pool

This procedure applies to a supported RAIDZ pool with **Add drive** available. Adding a mirror to a single-drive pool is a different action, described below. If an action is unavailable, read its reason before continuing.

1. Connect a suitable unused drive. Open the pool from **Storage**, then click **Add drive**.

<details>
<summary> Add drive on the sample RAIDZ1 pool </summary>

![Add drive on the sample RAIDZ1 pool](/storage/pool-created-details.png){.medium .framed}
</details>

2. Select one candidate. Check its serial number and capacity, then click **Continue**.

<details>
<summary> Choose one drive to add </summary>

![Choose one drive to add](/storage/pool-expand-drive.png){.medium .framed}
</details>

3. Review the pool and selected drive. Check **I understand that this will permanently modify my pool and cannot be undone.** only after reviewing the change, then click **Add Drive**. Any existing data on the added drive will be erased.

<details>
<summary> Review the permanent pool change </summary>

![Review the permanent pool change](/storage/pool-expand-review.png){.medium .framed}
</details>

4. Open the bell, then **Jobs**, to monitor expansion activity. Wait for it to finish. Check the resulting drive count, protection and capacity. Open sample files to confirm they are still accessible. The example below has expanded from three drives to four; the capacity figures can differ from TrueNAS because HexOS explains usable capacity separately.

<details>
<summary> The expanded four-drive sample pool </summary>

![The expanded four-drive sample pool](/storage/pool-expanded.png){.medium .framed}
</details>

### Add protection to a single-drive pool

A single-drive pool has no redundancy. Where offered, **Add redundancy** opens **Mirror this drive**. This adds another copy of the data rather than increasing usable capacity. You do not need to recreate the pool, and your apps and data stay intact. The pool gains that protection only after rebuilding completes.

> **Requirement:** The drive you add must be the same size as the existing drive or larger.
{.is-success}

> **Danger:** The added drive will be erased. Confirm its serial number and keep a separate backup before continuing.
{.is-danger}

1. Open the single-drive pool from **Storage**. Click **Add redundancy**.

<details>
<summary> Add redundancy on a single-drive pool </summary>

![Add redundancy on a single-drive pool](/storage/single-pool-details.png){.medium .framed}
</details>

2. In **Mirror this drive**, check the unused drive you want to add. Confirm its serial number and capacity, then click **Continue**.

<details>
<summary> Choose the drive for the mirror </summary>

![Choose the drive for the mirror](/storage/pool-mirror-drive.png){.medium .framed}
</details>

3. Review the pool and added drive. Check **I understand that this will permanently modify my pool and cannot be undone.** after reviewing the change. Click **Add redundancy**.

<details>
<summary> Review the mirror change </summary>

![Review the mirror change](/storage/pool-mirror-review.png){.medium .framed}
</details>

4. Open the bell, then **Jobs**, to monitor the activity. Wait for the activity and rebuild to finish. Open the pool again. Confirm that it reports two drives in a mirror and one-drive protection. Check that your files are accessible. The usable capacity should remain about the same.

<details>
<summary> The completed two-drive mirror </summary>

![The completed two-drive mirror](/storage/pool-mirrored.png){.medium .framed}
</details>

### Add a mirror to the boot drive

The boot drive holds TrueNAS, the system HexOS runs on. It is separate from your storage pools, and your apps and files are on a storage pool, not on the boot drive. You can add a second drive to the boot drive so it becomes a mirror. HexOS cannot do this yet, so you do it in TrueNAS.

> **Requirement:** The new drive must be the same size as the boot drive or larger. Use a drive that is not in a pool.
{.is-success}

> **Danger:** TrueNAS erases the drive you attach.
{.is-danger}

1. Turn off the server, install the new drive, and turn the server on again.
2. Open TrueNAS in your browser and sign in.
3. Click **System** > **Boot**, then click **Boot Pool Status**.
4. On the row of the current boot drive, click the three dots, then click **Attach**.
5. In **Member Disk**, choose the new drive, then click **Save**.

### Cache drives

HexOS does not support adding a cache drive to a pool. TrueNAS does. To use one, create the pool directly in TrueNAS and choose the NVMe drive as the cache while you create the pool.

### Check the boot drive for checksum errors

If the drive has failed and your server no longer starts, see [Recover HexOS after a boot drive fails](/troubleshooting/failed-boot-drive).

TrueNAS may show checksum errors (**CKSUM**) on the boot pool. You can check whether the boot drive's data is still readable from the TrueNAS shell.

1. Run `sudo zpool scrub boot-pool` to read all the data on the boot pool.
2. When the scrub is done, run `sudo zpool status -v boot-pool` to see the result.

A scrub that finishes with 0 errors means the data is readable. The **CKSUM** counts are a history of past errors. They stay until you clear them with `sudo zpool clear boot-pool`.

After you clear the counts, check again later:

- If the counts climb again, the boot drive is wearing out. Replace it.
- If they stay at zero, it was most likely a one-time event.

### Expanding drives 

This is how you can upgrade individual drives one at a time. The process for this is the same as replacing individual drives that have failed.

### Using drives of different sizes

You can add or swap in a drive that is larger than the other drives in the pool. Choose a suitable replacement offered by HexOS. Check its identity and warnings; an offered drive is not necessarily tested or healthy.

Within a mirror or RAIDZ drive group, the smallest member limits how much space each member contributes. A pool can contain more than one group. When you pick a larger drive, HexOS shows this message:

**You can use this disk, but some capacity won’t be available until all disks are replaced with larger ones.**

What this means for each option:

| Option | What happens | What you get |
|---|---|---|
| **Add drive** | The larger drive joins the pool. | The larger drive is used as if it were the size of the smallest drive in that drive group. The remaining space on it is not used. |
| **Replace** | HexOS copies the data from one drive to the larger drive. The old drive becomes an unused drive. | The smallest member limits the extra capacity. Upgrade the limiting members, then check the growth result. |

To use the full capacity of larger drives:

- Replace one drive in the pool with a larger drive. Follow the steps in [How to replace a drive](#how-to-replace-a-drive).
- Wait for the replacement to finish.
- Repeat for the remaining smaller members that limit the affected drive group.

After replacement finishes, HexOS checks for unused capacity when the pool is healthy and no other pool operation is active. It can then grow the pool automatically. Check the activity result rather than assuming growth has finished. The Activity Center shows **Growing pool into its bigger drives** and then **Pool grown to use its bigger drives**.

> **Info:** Capacity growth is designed to preserve your files. Keep a separate backup before changing the pool.
{.is-info}

> **Warning:** When replacing a connected drive, leave the old drive connected until the replacement finishes. Check the pool's actual remaining protection; do not assume a degraded pool can tolerate another failed drive.
{.is-warning}


## Delete an extra pool

Delete a pool when you want to erase its storage and make its drives available for another use. Deleting a pool also deletes its folders and files.

> **Danger:** Pool deletion permanently erases the selected pool. Copy anything you need to separate storage and check that the copy opens before continuing. Deletion cannot be undone.
{.is-danger}

1. Open **Storage**, then open the pool you want to delete. Check its name and drives. Click **Delete**.

<details>
<summary> Delete button in the pool info panel </summary>

![Delete button and the selected pool's drives](/storage/delete-pool-details.png){.medium .framed}
</details>

2. Read the warning. Type the pool name shown above the confirmation field, then click **Delete pool**.

<details>
<summary> Confirm the pool name before deletion </summary>

![Pool deletion warning and name confirmation](/storage/delete-pool-confirm.png){.medium .framed}
</details>

3. Wait for deletion to finish. HexOS may reconnect while removing its access to that pool. Check **Storage**: the deleted pool should be gone, and the other pools should still be present. A submitted request alone does not mean deletion has finished.

<details>
<summary> Storage after the extra pool is deleted </summary>

![Remaining pools after deletion](/storage/delete-pool-finished.png){.medium .framed}
</details>

### Before you delete a temporary backup pool

A finished migration does not mean the temporary copy can go. Before you delete the pool, check these:

- Where each app saves its files. See [Choose where an app saves files](/features/apps/app-folders#change-where-an-installed-app-saves-files).
- Which folders and shares are on the temporary pool.
- Which pool your default locations use, under **Settings** > **Locations**.
- That you have another current backup of everything you need, on a different device or a healthy pool.

Do not keep your only copy on a pool that reports drive errors. An app that opens does not show that all its files are somewhere else.

### Why is an empty pool still in use?

An app can be configured to access a pool even when that pool has no files. Empty storage does not mean that nothing uses it.

HexOS removes its own managed access as part of deletion. Other app dependencies still block deletion, including apps that are stopped. Move the app's storage or remove the app's use of the pool before trying again. Do not remove an app's storage if you need to keep its data.

If HexOS can't read the settings of every installed app, it won't delete the pool, because it can't confirm that no app uses it. Try again. If the message keeps coming back, contact support.

You cannot delete your only pool or the pool currently used for Apps. These also block deletion, even when they are stopped or turned off:

- A virtual machine with disks or shared folders on the pool
- A TrueNAS container on the pool
- An iSCSI share on the pool
- A replication task, or HexOS App Backup, that copies to or from the pool
- Buddy Backups from the pool
- An active storage operation on the pool

Each message names what is using the pool. Remove it or move it to another pool, then try again. If HexOS can't check one of these, it won't delete the pool. Try again later.

### If HexOS can't confirm the deletion

While the deletion is running, you can follow it in the bell under **Jobs**. If HexOS can't confirm the result, the bell shows a notice for the pool under **Needs attention**. Keep the drives connected, then follow what the notice says:

- If it asks you to restart your server, restart it and open the bell again. HexOS checks the pool after the restart and updates the notice.
- If it says TrueNAS still lists the pool as offline, follow the steps in the notice. If you might still need the data on that pool, contact support first.
- If it says storage settings stay locked until you confirm the deletion, or until you open the notice and unlock them, see [Unlock storage settings after a deletion](#unlock-storage-settings-after-a-deletion).
- If it tells you to contact support, send the pool name and a screenshot of the notice. Do not try to delete the pool again.

Once HexOS sees that the original pool is gone from **Storage** and no deletion or recovery step is waiting, it moves the notice to **Settings** > **Notifications**. The history entry records your request. If it says HexOS couldn't confirm the deletion, the drives may still contain data. If HexOS blocks another deletion, contact support about the earlier request.

### Unlock storage settings after a deletion

If the old pool is gone but **New pool** or the Apps pool picker is still unavailable, unlock your storage settings:

1. Open the bell and find the notice named **Deletion requested for** and your pool's name. The same notice is in **Settings** > **Notifications**.
2. Click the notice.
3. Read the dialog that opens:
   - **Manual pool delete confirmation** means HexOS couldn't confirm the deletion. A pool that is missing from **Storage** may still have its data on the drives. Click **Confirm** only after you have confirmed that the pool really was deleted.
   - **Unlock storage settings** means the deletion failed and TrueNAS no longer lists the pool. Its drives may still hold data. Click **Confirm** only if you know why the pool is gone and you don't need its data.

If you aren't sure, or you might still need the data, close the dialog and contact support before you click **Confirm**.

HexOS shows **Storage settings unlocked**. Return to **Storage** to continue. Unlocking does not change your drives.

If the notice isn't in the bell, look in **Settings** > **Notifications**. A notice there that you can't click means HexOS can't offer the unlock right now. Follow what it says, and contact support if it stays that way.

If HexOS says storage is still locked, contact support with the pool name and the message you see.

## Critical errors

Read the pool's status and error before changing drives or restarting the server.

- **Degraded:** Protection is reduced. Check the affected drives and preserve accessible important files. The status alone does not prove that all files are intact.
- **Offline:** The pool is unavailable. Check the reported drive and connection state. Do not format or initialize drives to try to bring an existing pool back.
- **Multiple drive problems:** Stop unnecessary writes and seek help if failures exceed the layout's protection. For irreplaceable data, consider professional recovery before attempting further changes.

See [drive failure troubleshooting](/troubleshooting/drive-failure) and [storage and drive issues](/troubleshooting/storage-and-drives).

## When a pool is nearly full

HexOS warns you when a pool is more than 80% full. A full pool can cause problems: apps can stop working, and backups and file copies can fail. The warning shows in **Activity** on the **Dash** screen and in the pool's info panel.

To make room, delete files you do not need or add drives. See [Growing your storage](#growing-your-storage).

### Hide the warning

If you know about the warning and plan to keep the pool this full, you can hide it.

1. Open **Dash** and click **Activity**. Find the name of the pool.
2. Click **I understand, hide until 90%**.

<details>
<summary> A capacity warning for each pool in Activity </summary>

![pool-nearly-full-activity.png](/storage/pool-nearly-full-activity.png){.medium .framed}
</details>

The warning comes back when the pool gets fuller:

| How full the pool is | What you see |
|---|---|
| More than 80% | A warning. You can hide it until the pool is 90% full. |
| 90% or more | The warning again. You can hide it until the pool is 95% full. |
| 95% or more | A warning that you cannot hide. Make room soon. |

If the pool goes down to 75% full or less, HexOS forgets that you hid the warning. You get a new warning the next time the pool is more than 80% full.

> **Info:** Some reserved space can be left out of the warning, such as space a virtual disk has reserved but not used. The warning can then come later than the percentage in the pool's info panel suggests.
{.is-info}

TrueNAS has its own storage alerts. Hiding the HexOS warning does not change them.

### Show the warning again

1. Open **Storage** and click the pool.
2. Click **Show again**.

<details>
<summary> A hidden warning in the pool's info panel </summary>

![pool-nearly-full-hidden.png](/storage/pool-nearly-full-hidden.png){.medium .framed}
</details>

## Understanding capacity usage

File sizes and pool usage can differ because of compression, redundancy, metadata, restore points and shared blocks. A single number does not identify the cause. See [Why your pool size changes](/troubleshooting/pool-size) for the measurements HexOS shows.

## Where to go next

| I want to… | Guide |
|---|---|
| Test one drive and understand its report | [Drive Certification](/features/storage/drive-certification) |
| Know what the deep check does to my drives | [Deep check](/features/storage/deep-check) |
| Understand a notice about drive errors | [Drive errors](/features/storage/drive-errors) |
| Check when app data was last backed up | [App backups](/features/storage/app-backups) |
| Get my apps back after the apps drive fails | [When the apps drive fails](/features/storage/apps-drive-failed) |
| Grow a two-drive mirror into a three-drive pool or reclaim space after expanding | [Grow a mirror and reclaim space](/features/storage/growing-a-mirror) |

## Checking a pool

- [**Pool check progress**](/features/storage/pool-check-progress) - Find the estimated time remaining and understand paused or unavailable estimates.
