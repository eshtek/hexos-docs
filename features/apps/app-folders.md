---
title: Choose where an app saves files
description: See where an app saves your files and choose a different folder on your server.
published: true
date: 2026-12-07T16:00:00.000Z
tags: apps, folders
editor: markdown
dateCreated: 2026-12-07T16:00:00.000Z
---

# Choose where an app saves files

App Folders is available to selected testers. When it’s available on your server, you’ll see **View folders** on supported apps. Your apps keep using their saved folders if this option is hidden.

An app can call its folder “Music” while the same files appear in “Family music” on your server. Changing the destination lets you keep using Music inside the app and find its files in Family music from HexOS.

<details>
<summary>See how the two folders connect</summary>

![Music saved in the app appears in the selected folder on your server.](/app-folders/app-and-server.webp){.medium .framed}

</details>

## Choose a folder during installation

Apps with a prepared destination use it automatically. If the installer shows **Folders**, click **Choose folder** beside the output you want to connect.

<details>
<summary>See the folder choice during installation</summary>

![Studio Exporter shows the exports folder with Choose folder beside it.](/app-folders/install.png){.medium .framed}

</details>

Select a folder on your server and click **Use folder**. Check the destination in the installer, then click **Continue**.

<details>
<summary>See the folder picker</summary>

![Studio is selected. Use folder chooses it, and New folder creates a folder inside it.](/app-folders/picker.png){.medium .framed}

</details>

To create a destination, open its parent folder and click **New folder**. Enter a name. To let someone open it from another computer, turn on **Share on my network** and choose who gets access. Click **Create and use**. If the parent is already shared, the picker shows the existing share and its access.

Copied files keep their existing permissions. Someone with **Full Access** can create files in the share, but individual copied files may still be read-only for them.

<details>
<summary>See optional network access</summary>

![Studio Library has private network access with Full Access selected for the example user.](/app-folders/share.png){.medium .framed}

</details>

### Collections and experimental apps

Open **Apps**, then **Collections**. Choose your collection and start its setup. When **Folders** appears, click **Choose folder** beside each output that needs a destination. Click **Continue** and review the collection before installing.

<details>
<summary>See folder selection in a collection</summary>

![Studio Exporter asks for an exports folder during collection setup.](/app-folders/collection.png){.medium .framed}

</details>

For an experimental app, open its page and start installation. Read the warning and click **Install** to continue to folder selection.

<details>
<summary>See the experimental app warning</summary>

![Studio Lab shows its warning before installation continues.](/app-folders/experimental.png){.medium .framed}

</details>

## Change where an installed app saves files

1. Open **Apps**, click the app, then click **Customize**.
2. Under **Folders**, click **View folders**. Find the folder you want. Open **Folder details** to see the paths and whether the app can read or write files.
3. Click **Change**, choose an empty destination and click **Use folder**. Check the folder name and the amount to copy. Click **Copy files and switch** to confirm. If the source folder has no files to copy, click **Use this folder**.


<details>
<summary>See where to open the folder list</summary>

![The Folders row under Customize shows two folders and a View folders button.](/app-folders/view-folders.png){.medium .framed}

</details>

<details>
<summary>See the copy confirmation</summary>

![The app shows the selected destination and the number and size of files to copy.](/app-folders/review.png){.medium .framed}

</details>

Wait for the update in **Activity Center** to finish. Save a file in the app, then open the chosen folder to find it. Files already in an ordinary source folder stay there after the change. Reopen **View folders** to check the saved destination.

<details>
<summary>See the saved destination</summary>

![The output now points to Studio Library. The library still points to Reader.](/app-folders/result.png){.medium .framed}

</details>

If the folder you need is missing, save a file in the app. Click **Browse inside app**, or **Refresh folders** if you already opened it. Look for the folder that holds the file you saved.

<details>
<summary>See where to browse inside the app</summary>

![Browse inside app appears below the list of folders.](/app-folders/browse.png){.medium .framed}

</details>

A folder labeled **Inside the app** holds files in the container. For supported folders, HexOS copies and verifies those files before switching the app. It also saves a recovery snapshot on the destination dataset.

If HexOS finds private app files mixed with your output, choose a folder that holds only the files you want to move. If other parts of the app have files outside their mounted folders, the review lists the affected services. Expand a service to see examples. When you choose **Copy files and switch**, HexOS stops the original containers and verifies a separate private copy on your server. Only the selected output goes to your chosen folder. The replacement app starts with the versions of the other files supplied by its image.

<details>
<summary>See the private recovery copy in Review</summary>

![The ripper service lists private files before one music file moves to the chosen folder.](/app-folders/private-recovery.png){.medium .framed}

</details>

Keep the private copy until you have checked your files. If you need a file from that copy, ask your server administrator to recover it using the folder activity.

Choose **Back** if the app needs those private files in their original places. Use the app’s own export and import tools for settings or databases it needs when it starts. Keep the original installation until you have opened your files in the new one.

If you see a folder without a **Change** button, HexOS can show its location but cannot safely change it for this installation. Keep using the current location.

When you stop a mapped app, HexOS checks for private files after the app finishes shutting down. If it finds any, it saves a verified copy on your server before TrueNAS removes the containers. Ask your server administrator for help recovering a file from the activity.

To uninstall the app and keep its data, choose **Uninstall**. Leave **Also remove application settings and config files** unchecked, then choose **Uninstall** to confirm.

<details>
<summary>See how to keep your data during uninstall</summary>

![The Uninstall dialog with the option to remove settings and config files unchecked.](/app-folders/keep-settings.png){.medium .framed}

</details>

If HexOS asks you to stop the app before a restart or settings change, choose **Stop** and wait for Activity Center to finish. If the app reports an error as it closes, HexOS can still keep a verified recovery copy of the files the app wrote to disk. Check your recent work after you start the app again.

<details>
<summary>See Stop on a running app</summary>

![The running app shows Stop beside its other controls.](/app-folders/stop-app.png){.medium .framed}

</details>

Make the settings change while the app is stopped, then choose **Start**. Open an existing file in the app and save a new one in your chosen folder.

<details>
<summary>See Start on a stopped app</summary>

![The stopped app shows Start beside its other controls.](/app-folders/start-app.png){.medium .framed}

</details>

Open **Customize** on the installed app to check its automatic update status. You can also see the status in the automatic update settings for all installed apps.

<details>
<summary>See the update status for one app</summary>

![Automatic updates are on. The app shows that its last update was skipped to protect files.](/app-folders/skipped-update.png){.medium .framed}

</details>

<details>
<summary>See the app in automatic update settings</summary>

![The automatic update schedule shows the same status next to the app.](/app-folders/scheduled-update.png){.medium .framed}

</details>

If an automatic update was skipped to protect your files, open **Settings** > **Notifications** and click the failed update for your app. The message explains why HexOS stopped the update.

<details>
<summary>Find the failed app update in Notifications</summary>

![The failed app update appears in the Notifications list.](/app-folders/skipped-update-notification.png){.medium .framed}

</details>

<details>
<summary>Read why the update stopped</summary>

![The update notification explains why HexOS paused the update. Review replacement opens the check for this app.](/app-folders/update-guidance.png){.medium .framed}

</details>

HexOS can update some apps in place. If an update could lose private files when the app closes, HexOS pauses it. A replacement installs the offered version with your chosen folders and a verified copy of the app’s private files. The app will be unavailable between removal and installation.

1. In the failed update notification, choose **Review replacement**. You can also open the installed app and choose **Uninstall**. On that screen, leave **Also remove application settings and config files** unchecked. If there is no version to prepare, close the dialog and keep the current installation.
2. Check the offered version. For example, click **Prepare my files for version 1.6.28** if that is the version you want. Review the private folders HexOS will copy, the dataset under **Private working copies**, and the folders the new installation will keep using.
3. If the app’s own guide says Ctrl+C safely closes it, click **Use the app’s documented Ctrl+C shutdown**. If HexOS requires this choice and the app’s guide does not confirm it, close the review and keep the current installation. To continue, choose **Prepare files and remove this version**. If you opened **Uninstall**, confirm **Uninstall** there instead. Wait for Activity Center to finish. If it says the app is still closing, reopen the review after it closes and confirm the same choice.
4. Once the app is removed, open **Apps**. Under **Apps with files ready to restore**, choose **Reinstall** for your app. Check the folders and version again. For version 1.6.28, click **Install version 1.6.28 with the saved files**, then click **Install**.
5. When installation finishes, open the app and check an existing file, your settings and a recent change. Save a new file and check it in the chosen folder.

<details>
<summary>Check the version and private folders</summary>

![The replacement review shows the version and the folders HexOS checked. The owner still needs to confirm removal.](/app-folders/prepare-version.png){.medium .framed}

</details>

<details>
<summary>Review the documented shutdown choice</summary>

![The owner has selected the app’s documented shutdown before choosing Prepare files and remove this version.](/app-folders/prepare-shutdown.png){.medium .framed}

</details>

<details>
<summary>Find the app with saved files</summary>

![The Apps page lists the app with files ready to restore and its Reinstall button.](/app-folders/prepared-apps.png){.medium .framed}

</details>

<details>
<summary>Review the version and install it</summary>

![The owner has selected the offered version and saved files before confirming Install.](/app-folders/install-version.png){.medium .framed}

</details>

If the preparation option is unavailable, keep the current installation. Check the app’s guide for a supported way to export your settings and files. If the app supports importing them into a separate installation, open your files and check your settings there before removing the original.

## Let an app open another folder

An app can open a folder beside its own. For example, Immich can show the photos in someone's private folder without moving them. The app keeps saving its own files where it does now.

1. Open **Apps**, click the app, then click **Customize**.
2. Under **Folders**, click **View folders**, then **Add another folder**.
3. Choose a folder that already exists and click **Use folder**.
4. Write down the path that HexOS shows, such as `/extra/Anna`. The app sees the folder there.
5. Choose what the app can do before you connect the folder. It can only read the files unless you turn on **Let the app change files**, which also lets it add and delete files. Syncthing needs this turned on.
6. Click **Connect folder**. The app restarts, as it does after a settings change. Anything it saved outside its folders is cleared.

<details>
<summary>See where to add a folder</summary>

![Add another folder appears below the folders that the app already uses.](/app-folders/extra-add.png){.medium .framed}

</details>

<details>
<summary>See the folder before you connect it</summary>

![The app will see the Anna folder at /extra/Anna. Let the app change files is off.](/app-folders/extra-review.png){.medium .framed}

</details>

Then tell the app about the folder, using the path from step 4.

- **Immich:** Sign in as an administrator and open **Administration** > **External Libraries**. Create a library, choose its owner and add the path. Make one library for each person. Immich shows a library's photos only to its owner, unless they share them.
- **Syncthing:** Add a folder and enter the path as its folder path. Syncthing keeps a small marker in each folder it syncs, so **Let the app change files** must already be on when you click **Connect folder** in step 6.

Connecting a folder doesn't change its files, its network sharing or its permissions. A private folder stays private on your network.

> **Warning:** People who can sign in to the app may see these files inside the app. Check who has an account there before you connect a private folder.
{.is-warning}

To take the folder away, first remove it in the app's own settings, such as the library in Immich or the folder in Syncthing. Otherwise the app keeps looking for it. Then open **View folders** again and click **Disconnect** beside it. Check the folder, then click **Disconnect** to confirm. The app restarts without the folder, and every file stays on your server.

<details>
<summary>See a connected folder</summary>

![The Anna folder shows its path in the app and a Disconnect button.](/app-folders/extra-connected.png){.medium .framed}

</details>

Extra folders stay connected when the app updates or when you change its settings.

### If you can't add a folder

- **You don't see Add another folder.** The app has no setting for extra folders, so HexOS can't add one. Custom apps never show the button.
- **The app can't open the folder.** The folder's permissions don't let the app in. HexOS names the user that the app runs as and leaves the permissions alone. Give that user access, or choose another folder.
- **The app already uses the folder.** The app has that folder, one inside it or one above it. Choose a folder outside the ones it uses. Otherwise the app could add its own files a second time.
- **The app's stop signal could not be verified.** You chose or moved one of this app's folders with HexOS, and the app can't confirm a safe stop. Immich is one of those apps. Nothing was changed, and the app keeps running.

## Return to an earlier folder

Choose **Change** and select the earlier folder. HexOS checks the files that already exist there and copies any new ones. If HexOS cannot confirm this is the same folder after a restart, or if the files no longer match, choose a new, empty folder to keep both versions.


<details>
<summary>See the earlier folder before switching back</summary>

![The preview shows the current folder, the earlier destination and the files to copy.](/app-folders/return.png){.medium .framed}

</details>

## Recover after an interruption

Open the app, click **Customize**, then **View folders**. If **Recover folders** appears, click it. Open **Activity Center** to see the result. A failed installation can stay marked as failed after its folders have been recovered. Reopen **View folders** and check the saved location before writing another file.


<details>
<summary>See the recovery button</summary>

![Recover folders appears above the saved music folder.](/app-folders/recovery.png){.medium .framed}

</details>

If recovery asks you to check the app in TrueNAS, keep the app and both copies. A server restart or a missing installation record can prevent HexOS from confirming which app owns the files. Contact HexOS Support before reinstalling or deleting either copy.

### Review an interrupted installation

Open **Settings** and click **Notifications**.

<details>
<summary>Notifications in Settings</summary>

![The Notifications button opens the activity history.](/app-folders/settings-notifications.png){.medium .framed}

</details>

Click the failed installation for your app.

<details>
<summary>Failed installation in Notifications</summary>

![The row names the app whose installation failed.](/app-folders/notification-entry.png){.medium .framed}

</details>

Click **Review interrupted installation**.

<details>
<summary>Installation review button</summary>

![Review interrupted installation opens the folder choices for this attempt.](/app-folders/review-entry.png){.medium .framed}

</details>

If the app is installed, check the app folder, server folder and access shown. Click **Use these current folders** if all three are correct. Click **Cancel** to leave the review open.

<details>
<summary>Folders in use by the installed app</summary>

![The writer uses the selected server folder and can read and write there.](/app-folders/review-folders.png){.medium .framed}

</details>

If TrueNAS has lost the create job and the app is absent, HexOS keeps the folder request open. Arrange a server restart with the other people using the server. Once apps are available again, return to **Settings** > **Notifications** and review the installation.

If the app is absent, click **Keep files and close attempt**. Your files stay in place. The next installation asks you to choose folders again.

<details>
<summary>Folder choices for an absent app</summary>

![The review shows the requested folder and access for the failed installation.](/app-folders/absent-folders.png){.medium .framed}

</details>

After confirmation, the review closes. The installation stays marked **Failed** in its history.

<details>
<summary>Closed installation review</summary>

![The dialog confirms that the review is closed.](/app-folders/install-review-closed.png){.medium .framed}

</details>

If the notice has no saved folder choices, click **Close this notice**. You can check the installed app's current folders under **Customize**.

<details>
<summary>Failed installation with no saved folder choices</summary>

![Close this notice acknowledges the failed installation and keeps its files.](/app-folders/historical-review.png){.medium .framed}

</details>

### Review an interrupted folder change

If the app is installed, open the app and click **Recover folders**. If the app is missing, open **Settings** > **Notifications** and select its interrupted folder change. The activity can still show as in progress. Click **Review interrupted folder change**.

<details>
<summary>Folder change review button</summary>

![Review interrupted folder change opens the saved details for that activity.](/app-folders/change-review-entry.png){.medium .framed}

</details>

If the app is absent and HexOS confirms the change has stopped, check **Previous folder** and **Requested folder**. Click **Keep folders and close activity** to keep the saved locations and any recovery copies.

<details>
<summary>Saved folders for an absent app</summary>

![The review lists the previous folder, the requested folder and the recorded or requested access for each.](/app-folders/absent-change-review.png){.medium .framed}

</details>

The dialog confirms that the review is closed.

<details>
<summary>Closed folder change review</summary>

![The change review is closed.](/app-folders/absent-change-closed.png){.medium .framed}

</details>

When reinstalling an app, **Restore previous folders** lets you use a saved connection. Choose **Choose new folders** to set up a separate installation. A saved connection tells HexOS where to find your files. Keep a backup of the files themselves. See [App Backups](/features/storage/app-backups) for the data included in an app backup.

<details>
<summary>See the reinstall choice</summary>

![Restore previous folders is available while Choose new folders is clear.](/app-folders/reinstall.png){.medium .framed}

</details>

## Restore folders from an app backup

Open **Storage**. On the saved copy, click **Restore apps**.

<details>
<summary>Restore apps on the Storage screen</summary>

![A notice offers to restore the saved apps.](/app-folders/restore-entry.png){.medium .framed}

</details>

Under **Folders**, check the app, the old and new locations, and whether the app can write there.

Click **Connect these apps to the restored folders shown above** if the locations are correct. Check the date, confirm that the restore uses the files from that date, then click **Restore apps**. Open **Activity Center** to see which apps started. Open the restored app and check a file you recognize.

<details>
<summary>See the folders and confirmations for a restore</summary>

![The music folder moves to the restored pool. Both confirmations are clear.](/app-folders/restore-backup.png){.medium .framed}

</details>

If an app name was used more than once, the restore dialog shows the saved folder revision for that copy. Check the service, path and access before confirming. If the folder record has changed since the copy, HexOS keeps the newer settings and stops the restore for that app.

<details>
<summary>See the saved revision for a reused app name</summary>

![Restore apps shows the saved revision, both folder paths and the app’s access.](/app-folders/restore-reused-name.png){.medium .framed}

</details>

## Related

[Apps](/features/apps)
