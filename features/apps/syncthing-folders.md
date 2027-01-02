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

A folder is saved on your server when its path is one of these, or a folder inside one of these:

- A HexOS folder that the app uses, such as `/sync/Documents`, `/sync/Downloads` or `/sync/Photos`. The app has only the folders that you gave it, so yours may not include Documents.
- `/var/syncthing`, where Syncthing keeps its own settings.

Any other path, such as `/Camera`, is saved only inside the app. A similar name is not enough: `/sync/Documents2` and `/sync` are also only inside the app. A link is safe only when the folder it leads to is on your server.

> **Danger:** Updating, changing, stopping, restarting or uninstalling Syncthing deletes files that are saved only inside the app. HexOS can't bring them back.
{.is-danger}

> **Warning:** When you uninstall Syncthing and check **Also delete this app's folders and stored data**, everything in `/var/syncthing` is deleted too. Use a HexOS folder for files you want to keep.
{.is-warning}

## What HexOS does

HexOS checks Syncthing's folders before it updates, changes, stops, restarts or uninstalls the app.

- When you update, stop or uninstall the app, HexOS shows the folders it found. Nothing happens until you confirm that their files will be deleted. HexOS asks again if it finds something else before it starts.
- When you restart the app or save its settings, HexOS doesn't continue until you move the folder.
- Automatic updates skip Syncthing until you move the folder. **Update all** updates your other apps.

HexOS never moves these files for you, and it never changes a folder's path in Syncthing.

> **Warning:** HexOS can't check when you stop or update Syncthing in TrueNAS, or when you convert the pool that holds your apps. Move the folder before you do that.
{.is-warning}

## Before you start

Keep Syncthing running until you finish this guide. A stop or restart deletes the files you want to move.

1. Open Syncthing and click the folder.
2. Wait until the folder shows **Up to Date**.
3. Click **Pause** on the folder, so nothing changes while you work. Don't add or change files in this folder on your other devices.

After you pause the folder, check whether Syncthing has a HexOS folder. If it has none, go to [When Syncthing has no HexOS folder](#when-syncthing-has-no-hexos-folder), even if another device has every file.

Find out whether another device has a full copy. Looking at the newest files is not enough.

1. On the other device, check that the folder has the same number of files and the same total size.
2. Open a few old and new files there.

Copy the files yourself with the next section when one of these is true:

- No other device has every file. This can happen when a phone deletes its photos after it sends them.
- The folder's type on this server is **Send Only**. Such a folder doesn't get files back from other devices.
- You need files that Syncthing ignores, or the older versions it keeps in `.stversions`. Other devices don't have them.
- You are not sure.

## Copy the files when this server has the only copy

If Syncthing has no HexOS folder, follow [When Syncthing has no HexOS folder](#when-syncthing-has-no-hexos-folder) instead, even if another device has every file.

Skip the copy steps here only if Syncthing already has a HexOS folder for the move and none of the reasons in the list above is true. For example, do the copy steps when the folder's type is **Send Only**, even when another device has every file.

These steps copy `/Camera` into the Documents folder. If Syncthing doesn't have Documents, use another HexOS folder that it has.

1. Open TrueNAS in your browser and sign in.
2. Click **Apps**, then click **syncthing**.
3. Under **Workloads** > **Containers**, click the **Shell** icon beside the running **syncthing** container.
4. Look for links in the folder:

   `find /Camera -type l`

   Continue only when it shows nothing. If it shows a path or an error, stop here and read [When the folder has links](#when-the-folder-has-links).

5. Make a new folder and copy the files into it:

   `mkdir /sync/Documents/Camera && cp -a /Camera/. /sync/Documents/Camera/`

   If the command says that the folder exists, nothing was copied. Use a name that isn't used yet, so that no file is overwritten.

6. Compare the two folders:

   `diff -r /Camera /sync/Documents/Camera && echo same`

   Continue only when it shows `same`. It lists the files that are different or missing when the copy is not complete.

7. Check that the copy is really on your server. In HexOS, click **Folders**, click **Documents**, then click **Browse**. Open the new **Camera** folder and open a few files.

The `diff` command only compares two paths inside the app. Don't remove the folder from Syncthing until you see the copy in HexOS.

### When the folder has links

A link is a small file that leads to another file or folder. A copied link can still lead to the old folder inside the app. `diff` then shows `same`, but the copy stops working when the app restarts, because the restart deletes the files that the link leads to.

Stop here and keep Syncthing running. Don't copy, move or remove the folder yet. Ask for help in the [HexOS Discord Community](https://discord.gg/fCW2htvYdz).

With their help, continue only after all of these are done:

- You have a backup of the whole original folder in a HexOS folder. It includes ordinary files, hidden files, files that Syncthing ignores and the older versions in `.stversions`.
- You have a backup of every file and folder that a link leads to. Copying only the links isn't enough.
- Both backups are outside every folder that Syncthing syncs and outside every app's data. Syncthing can change or delete files in a folder that it syncs.
- You made another copy of the whole folder to work with. Only this working copy moves into Syncthing. The backups stay where they are.
- You checked that no file is missing from the backups, and you opened them in HexOS. Don't open them in the app's shell, because the old files are still there.
- You compared the working copy with the original folder or with a checked backup. No file is missing, and the contents of every ordinary file are the same. The same number of files isn't proof, because a file can be cut short. Do this before you remove the folder from Syncthing or share the copy.
- You checked where every link in the working copy leads. It must not lead to the old folder, to anything else inside the app or to a backup. A link that opens isn't proof, because it can open only while the old folder is still there.

If you can't check all of this, don't move the folder. Stop here and ask for help.

## Move the folder

1. Open Syncthing, click the folder, then click **Edit**.
2. Write down the **Folder ID**, the devices on the **Sharing** tab, the settings on the **File Versioning** tab, the lines on the **Ignore Patterns** tab and the **Folder Type** on the **Advanced** tab.
3. Click **Remove**, then confirm. This removes the folder from Syncthing. It doesn't delete the files.
4. Click **Add Folder**.
5. Enter the same **Folder ID**.
6. In **Folder Path**, enter the new path inside a HexOS folder that Syncthing already uses. If you copied the files, use the exact path of that copy. For example, enter `/sync/Documents/Camera` only if Syncthing uses your Documents folder.
7. Set the same file versioning, ignore patterns and folder type as before. Don't select any devices yet. Click **Save**.
8. Wait until the folder shows **Up to Date**. If you copied the files, check that Syncthing shows the same number of files as before.
9. Click the folder, then click **Edit**. On the **Sharing** tab, select the same devices, then click **Save**.
10. Wait until the folder shows **Up to Date** again, then check in HexOS that every file is there.

You can now update the app. HexOS no longer shows the warning for that folder.

> **Info:** The old files stay inside the app until its next update, stop or restart. HexOS doesn't warn about them again, because Syncthing no longer uses that folder. Check your new folder before you update.
{.is-info}

## When Syncthing has no HexOS folder

The app's own settings storage, `/var/syncthing`, is on your server. Use it to hold the files until Syncthing has a HexOS folder. You make two copies.

1. Sign in to TrueNAS and click **Apps**, then **syncthing**. Under **Workloads** > **Containers**, click the **Shell** icon beside the running **syncthing** container. Look for links in the folder:

   `find /Camera -type l`

   Continue only when it shows nothing. If it shows a path or an error, stop here and read [When the folder has links](#when-the-folder-has-links). Step 5 restarts the app, and a link can stop working then.

2. Make the first copy:

   `mkdir /var/syncthing/Camera && cp -a /Camera/. /var/syncthing/Camera/`

3. Compare it, and continue only when it shows `same`:

   `diff -r /Camera /var/syncthing/Camera && echo same`

4. In Syncthing, write down the folder's settings and remove the folder, as in steps 1 to 3 of [Move the folder](#move-the-folder). HexOS can't change the app's settings before you do this.
5. Give Syncthing a HexOS folder in its settings. The app restarts, and the files in `/Camera` are deleted. Your copy in `/var/syncthing` stays.
6. Open the shell again and make the second copy, from the settings storage to the new HexOS folder. This example uses Documents:

   `mkdir /sync/Documents/Camera && cp -a /var/syncthing/Camera/. /sync/Documents/Camera/`

7. Compare it, and continue only when it shows `same`:

   `diff -r /var/syncthing/Camera /sync/Documents/Camera && echo same`

8. In HexOS, open the new folder with **Browse** and open a few files.
9. Add the folder to Syncthing again, as in steps 4 to 10 of [Move the folder](#move-the-folder). Share it only after you checked the second copy.

Keep the copy in `/var/syncthing` until the folder is **Up to Date** on every device.

> **Danger:** Don't uninstall Syncthing with **Also delete this app's folders and stored data** checked while your only copy is in `/var/syncthing`. That deletes the copy.
{.is-danger}

## When HexOS can't check the folders

HexOS shows a warning when it can't read Syncthing's folders. It doesn't mean that files are missing. When HexOS can't even list the folders, it doesn't continue, because it can't tell you which files would be deleted.

1. Check that Syncthing opens.
2. Wait a minute, then try again.
3. If the warning stays, keep the app running. First do the steps in [Before you start](#before-you-start): pause the folder, and stop changing its files on your other devices.
4. Then copy your files with [the copy steps](#copy-the-files-when-this-server-has-the-only-copy), or with [the steps for no HexOS folder](#when-syncthing-has-no-hexos-folder), and check the copy in HexOS.

> **Danger:** Don't stop, update or uninstall Syncthing in TrueNAS to get past the warning. The app can hold the only copy of your files, and each of those steps deletes it.
{.is-danger}

### When HexOS left the app stopped

Sometimes HexOS can't finish a stop or an uninstall, and the failed task says that it left the app stopped. Its files are still in it.

1. Don't update or uninstall the app, and don't start or stop it in TrueNAS. Each of those can delete the files.
2. If the app can hold the only copy of a file, keep it stopped. When Syncthing starts, it can first delete files that were deleted on another device. Ask in the [HexOS Discord Community](https://discord.gg/fCW2htvYdz) for help to make a backup while the app is stopped. Keep the backup outside every folder that Syncthing syncs and outside every app's data.
3. Check that the backup has every file in the whole folder, and everything that its links lead to.
4. Click **Start** on the app's page in HexOS only after you checked both, or when none of the reasons in the list under [Before you start](#before-you-start) is true. HexOS can refuse to start the app, for example when one of its folders was replaced. Then leave it stopped and ask for help.

> **Help:** When you have checked the backup, or when you can't make one, ask in the [HexOS Discord Community](https://discord.gg/fCW2htvYdz).
{.is-troubleshooting}
