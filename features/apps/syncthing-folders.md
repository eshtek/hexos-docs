---
title: Keep Syncthing files on your server
description: Move a Syncthing folder that is saved only inside the app, so an update doesn't delete its files.
published: true
date: 2027-01-01T22:30:00.000Z
tags: apps, syncthing
editor: markdown
dateCreated: 2027-01-01T22:30:00.000Z
---

# Keep Syncthing files on your server

Syncthing lets you type any path for a folder. Some paths are on your server's drives. Other paths exist only inside the app, and the files there are deleted when the app is updated. This page shows how to find those folders and move them safely.

## Which paths are safe

A folder is saved on your server when its path starts with one of these:

- A HexOS folder that the app uses, such as `/sync/Documents`, `/sync/Downloads` or `/sync/Photos`.
- `/var/syncthing`, where Syncthing keeps its own settings.

Any other path, such as `/Camera`, is saved only inside the app.

> **Danger:** Updating, changing, stopping, restarting or uninstalling Syncthing deletes files that are saved only inside the app. HexOS can't bring them back.
{.is-danger}

## What HexOS does

HexOS checks Syncthing's folders before it updates, changes, stops, restarts or uninstalls the app.

- When you update, stop or uninstall the app, HexOS shows the folders it found. Nothing happens until you confirm that their files will be deleted.
- When you restart the app or save its settings, HexOS doesn't continue until you move the folder.
- Automatic updates skip Syncthing until you move the folder. **Update all** updates your other apps.

HexOS never moves these files for you, and it never changes a folder's path in Syncthing.

> **Warning:** HexOS can't check when you stop or update Syncthing in TrueNAS, or when you convert the pool that holds your apps. Move the folder before you do that.
{.is-warning}

## Before you start

Find out whether another device has every file in the folder.

1. Open Syncthing and click the folder.
2. Check that the folder shows **Up to Date**.
3. Check that the other device also shows **Up to Date**, then open the folder on that device and look for your newest files.

If no other device has every file, do the next section first. This can happen when a phone deletes its photos after it sends them.

## Copy the files when this server has the only copy

Skip this section when another device has every file.

1. Open TrueNAS in your browser and sign in.
2. Click **Apps**, then click **syncthing**.
3. Under **Workloads** > **Containers**, click the **Shell** icon beside the running **syncthing** container.
4. Copy the folder to a path on your server. This example copies `/Camera` into the Documents folder:

   `cp -a /Camera /sync/Documents/`

5. Check that both folders have the same files:

   `diff -r /Camera /sync/Documents/Camera && echo same`

Continue only when the last command shows `same`. It lists the files that are different or missing when the copy is not complete.

## Move the folder

1. Open Syncthing, click the folder, then click **Edit**.
2. Write down the **Folder ID** and the devices on the **Sharing** tab.
3. Click **Remove**, then confirm. This removes the folder from Syncthing. It doesn't delete the files.
4. Click **Add Folder**.
5. Enter the same **Folder ID**.
6. In **Folder Path**, enter a path on your server, such as `/sync/Documents/Camera`.
7. On the **Sharing** tab, select the same devices, then click **Save**.
8. Wait until the folder shows **Up to Date**, then check that your files are in the HexOS folder.

You can now update the app. HexOS no longer shows the warning for that folder.

> **Info:** The old files stay inside the app until its next update, stop or restart. HexOS doesn't warn about them again, because Syncthing no longer uses that folder. Check your new folder before you update.
{.is-info}

## When HexOS can't check the folders

HexOS shows the same warning when it can't read Syncthing's folders. It doesn't mean that files are missing.

1. Check that Syncthing opens.
2. Wait a minute, then try again.

> **Help:** If the warning stays, ask in the [HexOS Discord Community](https://discord.gg/fCW2htvYdz) before you stop or uninstall the app.
{.is-troubleshooting}
