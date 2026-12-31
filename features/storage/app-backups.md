---
title: App backups
description: Check when your server last copied app data and which folders that copy covers.
published: true
date: 2026-12-17T00:00:00.000Z
tags: storage, apps, backups, virtual machines
editor: markdown
dateCreated: 2026-10-02T00:00:00.000Z
---

# App backups

Automatic app backup setup is on hold. Finishing server setup does not start nightly copies of your apps. If your server already has a backup schedule, it can still run. Check the last successful copy before you rely on it.

## What the setup plan means

When a single drive will hold your apps, the storage plan may name a proposed destination on another pool. The message **Automatic Apps Pool Backup is on hold** means HexOS has not started a backup from that plan. Adding a single drive after setup does not start one either. Switching the container pool changes where apps run. It does not create a backup or move an existing backup schedule to the new pool.

<details>
<summary> Proposed destination during setup </summary>

![The single-drive pool names a possible destination and says automatic backup is on hold.](/app-backups/setup-backup-on-hold.png){.medium .framed}
</details>

## Check the last successful copy

On the server you want to check, open **Settings** > **Notifications** and click **All**. Look for **Apps backed up from** followed by the pool holding the app data you want to protect. Check when it finished. If you moved your apps, look for a success from the new pool after the move.

<details>
<summary> A finished copy in notification history </summary>

![Example of Apps backed up from SSDs with the time of the successful run.](/app-backups/copy-finished.png){.medium .framed}
</details>

An old success confirms that earlier run. A newer failure means that later changes may be missing. If there is no recent success for the right pool, treat current coverage as unverified. Keep a separate backup of the files you need. A restore offer can refer to an older copy even if there is no active schedule.

## What gets copied

An existing schedule normally runs at 2:30 AM, server time. It copies the configured **Applications** locations on its source pool to another pool on the same server. It normally keeps a week of snapshots. Previously selected virtual machine disks can also be included. See [Virtual machines](#virtual-machines).

Open **Settings** > **Locations**. Under **Applications**, read the pool and folder beside **Performance** and **Capacity**. Only the locations on the pool named in the successful run count. For example, a copy from `SSDs` can cover `SSDs/Applications` while `Data/Applications` and `Data/Photos` need their own backup.

<details>
<summary> Application and media locations </summary>

![The Performance and Capacity rows show the pool and folder assigned to each application location.](/app-backups/application-locations.png){.medium .framed}
</details>

Compare each folder the app uses with those locations. A host path is the folder on the server that the app reads or writes. On supported apps, open **Apps**, choose the installed app and open **Customize** > **View folders**. Expand **Folder details**. Compare the path on the server, such as `/mnt/SSDs/Applications/example/config`, with the location in Settings. The shorter path the app sees, such as `/config`, cannot tell you which pool holds the files. After changing a folder, check for a success after the change, even if the pool stayed the same. See [Choose where an app saves files](/features/apps/app-folders#change-where-an-installed-app-saves-files). If a path is unknown, leave its coverage unverified.

<details>
<summary> Where to find an app’s folder mappings </summary>

![The Folders row on an installed app offers View folders.](/app-folders/view-folders.png){.medium .framed}
</details>

<details>
<summary> Compare the app path and the server path </summary>

![Folder details show settings on the SSDs pool and media in a separate folder on Data.](/app-backups/folder-details.png){.medium .framed}
</details>

- A custom host path inside a copied Applications location is included. A custom path outside those locations needs a separate backup, even on the same drive.
- Separately stored photos, media libraries, downloads and shared folders need their own backups. An app can recover its settings while its media folder comes back empty. A folder on another pool stays where it is.
- TrueNAS-managed app storage in `ix-apps`, including internal app volumes, falls outside the Applications locations. Downloaded app images are also excluded.

> **Warning:** A protected pool can keep working after a drive fails. A copy on the same server can be lost with the server. For folders you cannot replace, keep a separate copy on another server with [Buddy Backups](/features/backups). See [Set up a backup](/features/backups/set-up-a-backup).
{.is-warning}

## Follow the nightly copy

While an existing schedule is copying, the bell's **Jobs** tab can show **Backing up apps on** followed by the source pool. This row shows progress. Look for the successful result in **Notifications** after the run finishes.

<details>
<summary> A copy in progress </summary>

![The job shows the snapshot, copy, contents list and verification steps.](/app-backups/nightly-copy-activity-row.png){.medium .framed}
</details>

If HexOS detects a problem with an existing schedule, a notice explains what happened. After a successful retry you may see **App backup is working again**. A server without a schedule can have no failure notices.

| Notice | What to do |
|---|---|
| **App backup didn't finish** | Check the failure notice. Look for a later successful copy before relying on recent changes. |
| **App backup needs a new starting point** | [Check the failed copy and choose whether to pause it](#when-a-nightly-copy-cannot-continue). |
| **App backup is overdue** | No copy has finished in more than two days. Check the activity center for the reason. |
| **App backup is running out of room** | The pool that holds the copy is almost full. Free some room on it. |
| **App backup is stuck** | The copy keeps failing and is filling your apps drive. Free room on the pool that holds the copy. |
| **App backup has nowhere to go** | The pool that holds the copy is no longer on the server. |
| **App backup: apps pool is missing** | Your apps drive is gone. See [When the apps drive fails](/features/storage/apps-drive-failed). |
| **App backup stopped** | The copy was removed in TrueNAS. Check your separate backup before relying on this pool. |

Click a notice in the activity center to read it in full.

<details>
<summary> An app backup notice </summary>

![app-backup-overdue-notice.png](/app-backups/app-backup-overdue-notice.png){.medium .framed}
</details>

> **Warning:** HexOS never deletes anything to make room. When space runs short, you get a notice instead. Free room on the protected pool so the copy can finish.
{.is-warning}

## When a nightly copy cannot continue

If **Settings** > **Notifications** shows **App backup needs a new starting point**, open the notice. Part of the backup no longer has a snapshot that both pools recognize. New copies are failing. The schedule can still retry and remove older restore points from the backup pool.

<details>
<summary> Failed app backup in Notifications </summary>

![The notice identifies the two pools and offers Pause this backup and Contact support.](/app-backups/app-backup-missing-snapshot.png){.medium .framed}
</details>

To leave the backup settings as they are, click **Contact support**. If you keep seeing **App backup didn't finish** and there is no support button, you can ask for help in the [HexOS Hub](https://hub.hexos.com/). Give Support the names of the two pools, the time of the failure and the message you saw. Mention any low-space warning.

<details>
<summary> Support options in the Command Deck </summary>

![The Get support dialog lists the available support channels.](/app-backups/get-support.png){.medium .framed}
</details>

To stop retries, sign in to the Command Deck with the HexOS account that owns the server. A local sign-in cannot pause this backup. Click **Pause this backup**. Check that the confirmation names the correct pools. Select the checkbox and click **Pause this backup** to confirm. Closing the dialog before you confirm leaves the settings as they are. If HexOS cannot confirm the pause, retries may still be active. Check the latest notice and contact Support.

<details>
<summary> Confirm the pause for this backup </summary>

![The pause confirmation names the source and backup pools and requires a checkbox.](/app-backups/pause-failed-backup.png){.medium .framed}
</details>

After the pause, Notifications shows **App backup paused for** followed by the source pool name. HexOS protects the remaining backup snapshots from cleanup before it turns off this backup’s schedules. Those snapshots still use space on the backup pool. Other backups keep their own schedules. This backup stays paused, even if you restore an app from a usable copy. Choose **Contact support** for help getting new backups running again.

<details>
<summary> Paused app backup in Notifications </summary>

![The paused backup notice offers Contact support.](/app-backups/app-backup-paused.png){.medium .framed}
</details>

> **Warning:** Leave this backup’s replication and snapshot tasks as they are in TrueNAS. Contact Support before you change them or try a full copy. Keep the remaining snapshots and any holds on them. Pausing cannot bring back a restore point that TrueNAS already removed.
{.is-warning}

## Virtual machines

A saved nightly copy can include disks chosen earlier for a virtual machine. Where it appears, **Nightly copy** on the virtual machine’s **Options** tab shows the saved choice and whether the copy is running. You can turn a copy off there. You cannot turn a copy on at this time. Disks shared by two virtual machines and disks spread across multiple folders or pools are ineligible. A saved choice alone does not confirm a finished copy. A successful app backup alone does not tell you which VM disks it contains.

<details>
<summary> The saved nightly copy choice </summary>

![The Options tab shows the saved Nightly copy choice for a virtual machine.](/app-backups/vm-saved-choice.png){.medium .framed}
</details>

### Turn off a virtual machine’s nightly copy

1. Open the virtual machine and click the **Options** tab.
2. Click the **Nightly copy** switch.
3. Read the question, then click **Turn off**.

<details>
<summary> The question before the copy is turned off </summary>

![turn-off-nightly-copy.png](/app-backups/turn-off-nightly-copy.png){.medium .framed}
</details>

HexOS leaves the virtual machine’s disks out of the next copies. Your apps and other virtual machines are still copied.

> **Warning:** After the next nightly copy, HexOS cannot restore this virtual machine. The copy you already have stays, but you can only get it back in TrueNAS. You cannot turn the nightly copy back on at this time.
{.is-warning}

You cannot turn off the copy while a nightly copy is running. Wait until it finishes, then try again.

HexOS also keeps the snapshots of the virtual machine’s disks. If those snapshots use space, the **Options** tab can show how much. You can delete the older snapshots in TrueNAS. TrueNAS does not let you delete the newest snapshot that both pools have.

## Restore your apps

If your apps drive fails, HexOS can offer to restore the apps and virtual machines in a usable copy. See [When the apps drive fails](/features/storage/apps-drive-failed).

> **Info:** When you replace a failed apps drive and restore your apps, HexOS keeps the older restore points that are still in the backup. Versions before [December 30, 2026](/release-notes/command-deck/2026-12-30) could remove them. Nightly copies can stay off after the restore, so [check for a new successful copy](#check-the-last-successful-copy). If you need files from an older restore point, contact Support.
{.is-info}

> **Help:** Questions about app backups? Ask in the [HexOS Discord Community](https://discord.gg/fCW2htvYdz).
{.is-troubleshooting}
