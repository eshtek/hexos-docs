---
title: Use two backup pools
description: Back up one server to two different pools on another server you own.
published: true
date: 2026-11-30T00:00:00.000Z
tags: backups, pools, setup
editor: markdown
dateCreated: 2026-11-30T00:00:00.000Z
---

# Use two backup pools

You can back up one server to more than one pool on another server you own. For example, back up your small pool to the small pool on your offsite server, and your large pool to its large pool.

Each pool on a server can hold one backup from each of your servers. Each backup has its own folders, schedule, storage, speed limit, and restore points.

## Before you start

> **Requirement:** Both servers belong to your HexOS account and run the latest HexOS. If one does not, the pool shows "Update HexOS on" followed by the server's name.
{.is-success}

- This works between your own servers. A buddy's server can still hold one backup from each of your servers.
- Plan which folders go to which pool. A folder can be in both backups, but it then uses space on both pools.

## Set up the first backup

Follow [Set up a backup](/features/backups/set-up-a-backup) and click **On another server I own**. On the **Server** step, choose the server and the first pool. Choose the folders for that pool on the **Folders** step.

## Set up the second backup

1. In the sidebar, click **Backups**.
2. Click **New backup**.
3. Click **On another server I own**, then click **Continue**.
4. Under **Server**, choose the same server again.
5. Under **Pool**, choose a different pool.

The pool that already holds a backup from this server is grayed out. It says "Already used by this server". HexOS picks the first free pool for you. A line under the pool says which pool your other backup uses.

<details>
<summary> Choosing the second pool </summary>

![second-pool-picker.png](/features/backups/images/second-pool-picker.png){.medium .framed}
</details>

6. Click **Continue** and choose the folders for this backup.
7. Finish the **Options** and **Review** steps as usual, then click **Create connection**.

> **Tip:** If a pool says "Not enough space", lower the storage amount on the **Folders** step or choose another pool.
{.is-tip}

## How the two backups look

When two backups go to the same server, HexOS adds the pool name to the server's name. For example, "Offsite · Small" and "Offsite · Large". You see this name on the **Backups** page, in each folder's backups, and when you restore.

<details>
<summary> Two backups to the same server </summary>

![two-pool-backups-list.png](/features/backups/images/two-pool-backups-list.png){.medium .framed}
</details>

## Restore from the right backup

When you [restore a folder](/features/backups/restore-a-folder), check the pool name in the backup you choose. Each backup has its own restore points.

## Remove one of the backups

Removing one backup leaves the other one running. The confirmation names the pool, for example "Remove the backup on Offsite · Large? Your other backups are unaffected."

> **Warning:** Read the pool name before you confirm. Removing a backup can delete the copy stored on that pool. See [Removing backups](/features/backups/removing-backups).
{.is-warning}

## Speed limits

Each backup keeps its own speed limit, even though both use the same link between your servers. The link speed shown for each backup includes the other backup's traffic.

## Pausing one of the backups

When you pause a backup, its card shows **Pausing…** until the server you back up from confirms it has stopped. If that server is offline, the pause finishes when it comes back online.
