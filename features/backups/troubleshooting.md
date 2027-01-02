---
title: Backup troubleshooting
description: What every backup status and notice means, and what to do about the common stuck states
published: true
date: 2026-11-03T00:00:00.000Z
tags: backups, buddy, troubleshoot, status
editor: markdown
dateCreated: 2026-08-21T12:00:00.000Z
---

# Backup troubleshooting

> **Info:** Buddy Backups is in beta and requires access to the Buddy Backups feature. Only a finished backup can be restored. Beta means we are still finishing it, so screens may change and you may find a rough edge. Keep any backup you already rely on running alongside it. [What beta means](/features/backups#what-beta-means)
{.is-info}

When something goes wrong, HexOS tells you in three places:

- **The folder's row** on the backup's page says what went wrong, with **Show details**.
- **Notes on the backup's page** explain problems with the other server.
- **Notices** in the Command Deck tell you about things that happen while you are away.

Find what you see below.

## A folder's backup failed

A folder whose last backup failed shows the reason in its row. Click **Show details** to open the **Backup failed** dialog. It says what happened, what to do, and offers the right button.

<details>
<summary> The Backup failed dialog </summary>

![backup-failed-dialog.png](/features/backups/images/backup-failed-dialog.png){.medium .framed}
</details>

| The row says | What happened | What to do |
|---|---|---|
| "Not enough space at" the other server | The space set aside is full. | Get more space. See [Out of space](#out-of-space). |
| "Needs a fresh full copy" | The backup history on the other server no longer lines up with this folder. | Click **Repair backup**. See [Repair a backup](#repair-a-backup). |
| "Copy on" the other server "was changed" | Something outside HexOS changed the copy on the other server. | The next backup sends what changed. If it keeps failing, repair the backup. |
| "Transfer to" the other server "was cut off" | The transfer stopped before it finished. What arrived was kept. | Nothing. The next backup continues from there. If it keeps happening, check that both servers stay online during the backup. |
| "Couldn't reach" the other server | The other server could not be reached. | Check that it is online and connected. Backups continue on their own once it is. |
| The other server "refused the connection" | The other server turned the connection away. | Click **Back up now** to try again. If it keeps happening, remove the connection and set it up again. |
| "Previous backup still running" | A backup started while the last one was still going. | Wait for it to finish, or stop it in the activity center, then try again. |
| "A drive couldn't read part of this folder" | A drive on **your** server could not read part of the folder. | Check **Storage** for drive errors. Backups of this folder keep failing until the drive is replaced and the damaged files are restored or removed. |
| "Last backup failed" | HexOS does not recognize the reason yet. | Click **Back up now**. If it keeps failing, check that both servers are online and that there is space left. |

## Repair a backup

**Repair backup** starts a folder's copy over. Use it when a folder shows "Needs a fresh full copy", when the copy keeps failing after it was changed, or when part of the copy is damaged.

1. Open the folder's menu and click **Repair backup**. You can also click it in the **Backup failed** dialog.
2. Read the dialog "Repair the backup of" the folder. It explains that the copy on the other server is deleted and the whole folder is sent again.
3. Check "I understand that repairing deletes this folder's copy on" the other server "and sends the folder again from scratch."
4. Click **Repair backup**.

<details>
<summary> The Repair backup dialog </summary>

![repair-backup-dialog.png](/features/backups/images/repair-backup-dialog.png){.medium .framed}
</details>

> **Warning:** Until the new copy finishes, the other server holds no backup of this folder. The repair sends the restore points your server still has, so it takes longer than a normal backup.
{.is-warning}

The progress shows in the activity center. HexOS checks first and will not start a repair it can tell would fail. For example, if a fresh copy would not fit in the space set aside, it says so and deletes nothing.

## A damaged copy

If the other server had a drive problem, part of your copy there may not be readable. The folder's row says "Part of the copy on" the other server "can't be read". Click **Show details** to open **Backup copy damaged**. It says which restore points are affected, and which files when the other server can tell.

- Your original folder on your server is not affected.
- Until the backup is repaired, restoring this folder can fail. In the restore dialog, the affected restore points are marked **Damaged**.
- Click **Repair backup** to send the folder again. Wait until the other server's storage is healthy first, or the new copy can land on the same failing drive.

While a repair runs, the row says "Repairing: copying again to" the other server.

## Problems with the other server

The backup's page shows a note when the other server has a problem:

| The note says | What it means |
|---|---|
| The other server "is offline. Backups continue once it's back online." | The other server is switched off or disconnected. Nothing is paused. Backups start again when it returns. You cannot click **Back up now** until then. |
| "HexOS isn't running on" the other server | The other server is on, but HexOS is not running there. Scheduled backups still run, but nothing can be started, stopped, or checked until HexOS is back. |
| The other server's "storage is degraded" | A drive in its pool has failed. Your copy has no spare protection until the drive is replaced. |
| The other server's "storage is rebuilding" | Its pool is rebuilding onto a new drive. Your copy has no spare protection until that finishes. |
| The other server's "storage has stopped working" | Backups to it cannot run, and restoring from it may not work until it is fixed. |

If you store a backup for a buddy and your own drives damage part of it, your backup's page says so. Your buddy is told, and can repair it once your storage is healthy.

## Out of space

Every few hours, while the sending server is online, HexOS checks whether the next backup will fit in the space set aside. A backup can still stop if the space fills before the check runs.

**"Backup to" your buddy's name "needs more space"**: the next backup will not fit, or the last one stopped because the space ran out. The notice says how much is needed, and either "No space is left for future backups." or how much is still free. You and your buddy both get a notice.

Do one of these:

- **Get more space.** If you own the other server, click the **Quota** tile and raise it. If a buddy stores it, ask for more: see [Space for your backup](/features/backups/manage-your-backups#space-for-your-backup).
- **Back up less.** Remove folders in the **Folders** dialog.
- **Keep restore points for less time** in **Schedule & Retention**.

If the other server's pool is full, the notice says so, because more space set aside would not help. The owner of that server needs to free space, or move the backup with **Change pool**.

**Paused for space:** when HexOS is sure the next backup cannot fit, it pauses the backup instead of letting it fail. The page says "Paused because the next backup would not fit in the reserved space." Either side can resume it, and it resumes on its own once there is room.

**Nearly full:** when 90% of the space is used, you get "Backup space at" the other server "is" a percentage "full", and the server storing it gets "Space you share with" your name "is nearly full". When the space is full or almost full, both of you also get one email.

### A first backup keeps pausing

During the first backup, the receiving server may already hold part of the copy. A whole-folder estimate does not say how much is still left to send.

When HexOS can confirm a partial receive, it treats that estimate as an upper limit instead of counting the entire folder as new data still needed. The reserved-space limit still applies. The backup can stop if the remaining data does not fit.

An existing space pause may still need a manual resume. Follow [Pause and resume](/features/backups/manage-your-backups#pause-and-resume). The folder menu may stay unavailable until its status refreshes. Once the menu returns, you can use [Back up now](/features/backups/manage-your-backups#back-up-now).

Keep the received data and the backup connection in place. Received bytes alone do not confirm that a restore point is ready. If the backup continues to pause, contact [HexOS support](https://discord.gg/fCW2htvYdz) before deleting it or starting over.

## Notices you may receive

| Notice | What it means |
|---|---|
| "[name] accepted your backup request" | Your buddy accepted. The connection is being set up. |
| "Backups paused for [name]" | The other side paused, or HexOS paused it (for space, or because access changed). Everything already stored stays. |
| "Backups to [name] may have stopped" | No backup has finished for longer than expected (at least 7 days). You also get an email. Check that both servers are online, then click **Back up now** on a folder. |
| "A backup you host for [name] has stopped arriving" | You store a backup that has not received anything in a while. Nothing you store for them was lost. Their server may be off. |
| "Backup buddy [name] unreachable" | The other server has been offline for over 10 days, and your backups there are not updating. Check with your buddy, or set up another destination. A reset of their server deletes the backups it stores. |
| "Backup to [name] is failing" | Recent backups have not completed. Open the backup and check its folders. |
| "Backups to [name] are working again" | A backup finished after problems. You are protected again. |
| "Part of your backup on [name] can't be read" | The other server had a drive problem. See [A damaged copy](#a-damaged-copy). You also get an email. |
| "[name] is repairing your backup" | The server storing your backup lost part of it, so your server is sending it again. Your backups keep running. |
| "Backup cleanup is waiting" | Your server stored a backup that was removed, and HexOS could not finish the cleanup. See [Backup cleanup is waiting](#backup-cleanup-is-waiting). |
| "[name] removed your backup connection" | The other side removed the connection, and its copies are deleted. Set up a new backup if you need one. |
| "Your connection to [name]'s server was moved to [server]" | The backup was recovered onto another of your servers. None of this server's folders or restore points were deleted. |
| "[folder]" is waiting for its passphrase | A restore finished copying and needs the folder's passphrase. See [A restore is waiting for a passphrase](#a-restore-is-waiting-for-a-passphrase). |
| "[folder]" restored from backup | A restore finished. |

## Setup will not finish

HexOS tries failed setup steps again on its own, first within about 10 minutes and then less often after each failure. After about a day of failures it stops, and the activity item says "Stopped trying automatically after several failed attempts." To try again sooner, or after it stops, use **Retry now** in the activity item, **Retry** on the backup's page, or **Retry setup** in the row's menu. Each one starts the automatic tries over. **Cancel setup**, then **Cancel setup** again in "Cancel this backup setup?", stops it. On a new backup, cancelling loses nothing, because nothing was backed up yet.

> **Danger:** On a backup you recovered onto a new server, **Cancel setup** deletes every copy the backup holds. Use **Retry now** instead. See [Known issues](/features/backups#known-issues).
{.is-danger}

Common causes:

- **The other server is offline.** Both servers must be online at the same time. Setup waits while one is offline and continues on its own once it is back, so you do not need to retry.
- **One server lost its connection to HexOS.** Check it on the dashboard.
- **You are hosting.** Use **Retry** on the backup's page. The row menu's **Retry setup** is only on the sending side.

## Setup fails when Tailscale is installed

HexOS handles a Tailscale firewall rule that can block backup traffic. Check that HexOS is up to date on both servers, then try again. If setup still fails, contact [HexOS support](https://discord.gg/fCW2htvYdz).

## Another network uses the same addresses

A VPN or local network can direct traffic meant for a backup server to the wrong place. On both servers, check for a VPN or local network route that takes priority over all or part of the backup network.

The private network for backups takes its addresses from `100.64.0.0/10` (`100.64.0.0` to `100.127.255.255`) or `198.18.0.0/15` (`198.18.0.0` to `198.19.255.255`). Seeing an address in one of these ranges doesn’t tell you which network is causing the problem. For example, HexOS can work alongside Tailscale, but a Tailscale route for a specific subnet can still divert backup traffic.

If you’re unsure which route is responsible or how to change it, contact [HexOS support](https://discord.gg/fCW2htvYdz) before changing any network settings. Once you’ve identified and corrected the conflicting route, try the backup again.

## A folder cannot be added to a buddy's backup

A folder must be encrypted before it can go to a buddy. In the backup's **Folders** dialog, folders that are not encrypted are listed with an **Encrypt…** button. On a folder's own page, the **Backup** dialog offers **Encrypt folder…**. When encryption finishes, HexOS adds the folder to the backup for you. See [Turning on encryption](/features/folders#turning-on-encryption).

If the folder is already backed up to one of your own servers, it cannot be encrypted yet. Remove it from that backup first, then encrypt it.

If encryption finished but the folder was not added, HexOS says so. Add it again from the backup's **Folders** dialog.

## A removed folder's copy is still on the other server

If you removed a folder, or deleted a backed-up folder, while the other server was offline, its copy is deleted when that server is back online. A copy left by a removal made before this fix stays: add the folder back to that backup and remove it again while both servers are online, or remove the whole connection.

While that copy is still owed, moving the backup to another pool or server says "A removed folder's copy is still being deleted. Try the move again in a few minutes." Wait until the other server is online, then try the move again.

## Backup cleanup is waiting

You see this notice on a server that stored a backup which has since been removed. HexOS could not finish removing that backup and will try again. The usual reason is that the pool that stored the copy is disconnected or gone.

If the pool that stored the copy is only disconnected, connect it again. HexOS will finish the cleanup without your help.

If that pool is gone for good, for example because its drives failed, tell HexOS:

1. Open the TrueNAS web interface and look at **Storage**. If the lost pool is not listed there, go to step 2. If it is still listed, remove it from the list without deleting its data:
   - On TrueNAS 25.10, click **Export/Disconnect** and leave **Destroy data on this pool?** unchecked.
   - On TrueNAS 27.0, click **Disconnect** and choose **Export Pool**. Do not choose **Delete Pool**.
2. In HexOS, open the **Backup cleanup is waiting** notice and click **The pool is gone for good**.
3. Read the message, check the box, then click **Finish cleanup**.

HexOS removes the account that the backup used on your server and closes the notice. If HexOS finds the pool, or cannot check every pool on your server, it says so and removes nothing.

> **Warning:** Do not do this when the drives are only unplugged. HexOS will stop looking for the stored copy. If the drives come back later, the copy is still on them and you have to delete it yourself.
{.is-warning}

## SSH is still on after your server stopped storing backups

HexOS turns SSH off only if HexOS turned it on and nothing else on your server can log in with SSH. SSH stays on if:

- SSH was already running, or set to start automatically, before your server stored a backup.
- Something else can log in with SSH: an SSH key or SSH password on any account, a directory service such as Active Directory, or custom SSH settings.
- Your server started storing backups before HexOS could turn SSH off again.

If someone was still connected over SSH when the last backup was removed, HexOS tries again every hour.

If your server stores no backups and you do not use SSH, turn SSH off in TrueNAS:

1. Click **System** > **Services**.
2. On the **SSH** row, click the stop button so **Status** shows **Stopped**.
3. Click the **Start Automatically** switch to turn it off, so SSH does not start again when the server restarts.

<details>
<summary> TrueNAS services </summary>

![truenas-services-ssh.png](/features/backups/images/truenas-services-ssh.png){.medium .framed}
</details>

> **Warning:** Do not turn SSH off while your server still stores a backup. Your buddy's backups stop until it is back on.
{.is-warning}

## Recovering a paused backup

A paused backup can be recovered onto a new server. It stays paused there until it is resumed. If your buddy paused it, ask them to resume it.

## You cannot delete a folder

A folder that is backed up can only be deleted together with its backup copies. The delete dialog says so and asks you to confirm. See [Removing backups](/features/backups/removing-backups#deleting-a-folder-that-is-backed-up).

## Backups are on the hosted deck

Your server is running an older version of HexOS. Its local deck shows "Backups are on the hosted deck" on the **Backups** page. Click **Continue on Hosted Deck** to manage backups there. Once your server updates HexOS, the **Backups** page works on its local deck too.

<details>
<summary> Backups on an older server's local deck </summary>

![hosted-only-gate.png](/features/backups/images/hosted-only-gate.png){.medium .framed}
</details>

## The destination list is empty

Only online servers can be chosen as a destination. Turn on the other server, wait until it shows as online, and try again. A server that already stores a backup from the same source cannot be chosen either, because a server can hold only one backup from a given source.

**Change server** shows the reason next to each server you cannot choose, for example "offline" or "it's the server being backed up". If none of your other servers can be chosen, it says "None of your other servers can take this backup right now:" and lists them with the reasons. "You don't have another server to move this backup to." means that your account has no other server.

If **Change server** is greyed out, the backup is paused. Resume it first.

## Resume is refused

- If your buddy paused the backup, only they can resume it. The page says "Backups were paused from the other side of this connection, and only they can resume them." Ask them.
- For a partially received first backup, see [A first backup keeps pausing](#a-first-backup-keeps-pausing). Other space pauses may need more reserved space before the next backup can run.
- If resuming fails, HexOS says "Backups couldn't be resumed. Try again in a moment". Wait a minute and try again.

## A restore is waiting for a passphrase

A restore started without a passphrase copies the data, then waits for the passphrase. Open it in the activity center and click **Enter passphrase**. A wrong passphrase can be tried again. If you cannot find it, click **Discard restore** to remove the locked copy. An encrypted folder cannot be opened without its passphrase.

## A restore did not finish

A restore that failed or was stopped can leave a copy behind. The backup's page lists it under **Restores needing attention**. Click **Remove copy** to free the space. See [Restore a folder](/features/backups/restore-a-folder#a-restore-that-did-not-finish).

## A request was never accepted

HexOS does not email your buddy. Ask them to click **Backups** in the sidebar, then **Requests**. If the email address has no HexOS account, the request waits until someone signs in with it. To fix a wrong address, withdraw the request and send a new one.

## Common questions

### Why do two places show different backup percentages?

HexOS now shows the same percentage for a folder on the backup's page and in the Activity Center. Older versions could show two different numbers. If yours differ, check that HexOS is up to date on the server that sends the backup.

At the start of a backup, the percentage can jump. Until HexOS has measured the folder, it shows the progress that TrueNAS reports. After that, it shows how much of the folder's size is on the other server. A percentage does not mean the backup finished. Wait until the backup completes.

### Does a backup of the Applications folder include my app data?

Only the app data that is stored inside that folder. Buddy Backups copies the folders you choose. It does not copy TrueNAS's own app storage, called **ix-apps**, which holds some app settings and internal app storage. Folders your apps use outside **Applications**, such as **Photos**, need to be added too.

Restoring the folder brings back its files. It does not install your apps again. To see where an app saves its files, see [Choose where an app saves files](/features/apps/app-folders#change-where-an-installed-app-saves-files).

A folder sent to a buddy must be encrypted. To encrypt the **Applications** folder, you must stop the apps that use it. See [Turn on encryption for a folder](/features/folders/turn-on-encryption).

> **Help:** Still stuck? Ask in the [HexOS Discord Community](https://discord.gg/fCW2htvYdz). Say what the folder's row or the notice says, and whether you send the backup or store it.
{.is-troubleshooting}
