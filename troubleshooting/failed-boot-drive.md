---
title: Recover HexOS after a boot drive fails
description: Replace a failed boot drive and get back to your files, even if you never saved a copy of your server settings.
published: true
date: 2026-12-17T22:00:00.000Z
tags: recovery, boot drive, reinstall, storage, shares
editor: markdown
dateCreated: 2026-12-17T22:00:00.000Z
---

# Recover HexOS after a boot drive fails

If only the drive that starts your server failed, your files can still be on the other drives. Those drives form a **storage pool**. You can import that pool to use the files where they are.

> **Danger:** Stop if you cannot tell which drive failed, a storage drive is missing or setup wants to erase a drive with your files. Take a photo of the screen and [contact HexOS support](mailto:support@hexos.com). Leave the drives as they are.
{.is-danger}

This guide is for the same server with a replacement boot drive. If your server still starts from a second boot drive, leave it running and ask support about replacing the failed member of the mirror. If you lost the storage pool too, see [Recover a failed server with Buddy Backups](/features/backups/recover-a-failed-server).

## Install on the replacement drive

1. Turn off the server and unplug power. Photograph the connections and label the storage drives. Disconnect them before you replace the failed boot drive. Keep the old drive aside.

<details>
<summary> Storage drives disconnected for installation </summary>

![Disconnected storage drives](/unplug-drives.jpg){.medium .framed}
</details>

2. Follow [Install HexOS](/getting-started/installation/InstallGuide) through installation only. Check the model and capacity of the replacement drive before confirming erasure. Leave Command Deck setup for later.

<details>
<summary> Choose only the replacement boot drive </summary>

![Boot drive selection in the installer](/installation-guide/select-boot-drive.png){.medium .framed}
</details>

3. When installation finishes, shut down, remove the USB installer and disconnect power. Reconnect all storage drives to their original connections. Start the server and note the web address on its screen.

<details>
<summary> Server address after startup </summary>

![TrueNAS console showing the web address](/installation-guide/console-setup.png){.medium .framed}
</details>

## Did you save a TrueNAS configuration file?

This file holds server settings such as users and network shares. A copy of your photos or an encryption key is a different kind of backup.

### Yes, I have the file

Restore it **before claiming the new installation**. If you already claimed it, contact support before uploading the file. Restoring older settings can break the connection to HexOS.

1. Open the server address in a browser. Sign in with the TrueNAS administrator credentials from installation. Check the [TrueNAS version requirements](/troubleshooting/migrating/import-existing-pools#upgrade-truenas) before continuing. Use the same TrueNAS version that saved the file. If you cannot match it, ask support before importing anything.

<details>
<summary> The backup filename can help identify the original version </summary>

![Version in a TrueNAS configuration filename](/config-download-sucsessfull-truenas.png){.medium .framed}
</details>

2. In TrueNAS, check **Storage**. If your pool is missing, click **Import Pool**, choose the original pool by name and click **Import**. Repeat for each missing pool. If a pool is missing from the list or shows an error, stop and contact support.

<details>
<summary> Choose an existing pool in TrueNAS </summary>

![Existing pool in the import dialog](/import-pool-truenas-2.png){.medium .framed}
</details>

3. Follow [Upload your config](/troubleshooting/migrating/import-existing-pools#upload-your-config) with the file from this server. After the restart, check the address on the server again. Your previous network settings and administrator password may be back. Keep your original encryption keys and passphrases handy even after restoring the configuration.

<details>
<summary> Upload File under Manage Configuration </summary>

![TrueNAS configuration menu](/import-truenas-config-2.png){.medium .framed}
</details>

Continue with **Open Command Deck** below.

### No, I don't have the file

You can still import an intact pool. Go straight to **Open Command Deck**. You may need to add local users again and restore access to shared folders. A virtual machine's disk can survive even if the settings that start it are gone.

## Open Command Deck

Sign in to [Command Deck](https://deck.hexos.com) with the **same HexOS account** you used before. Keep the existing server on your account.

- **You see Reconnect server on your original server.** If you recognize the server and its pools, follow [Reconnect TrueNAS after a reinstall](/troubleshooting/reinstalled-truenas). Once the dashboard works, go to **Check your files and access** below.
- **Your original dashboard already works.** Go to **Check your files and access**.
- **HexOS offers setup for the replacement installation.** Follow [Complete server setup](/getting-started/setup/CompleteSetup). If your license is still assigned to the offline server or you cannot tell which server to choose, contact support before removing anything or buying another license.

<details>
<summary> Reconnect server on the existing dashboard </summary>

![Reconnect server notice](/troubleshooting/reinstalled-truenas/reconnect-server-notice.png){.medium .framed}
</details>

<details>
<summary> License shown during setup </summary>

![License assigned to the server](/complete-setup/license.png){.medium .framed}
</details>

If HexOS recognizes your previous settings, choose [**Keep these settings**](/features/servers/keep-your-apps-after-reinstall) to reuse them. These are HexOS preferences and saved app passwords. They do not replace a TrueNAS configuration backup. If asked to disconnect the earlier installation, confirm only if it was yours and you have retired that boot drive.

<details>
<summary> Choose whether to keep your earlier HexOS settings </summary>

![Keep these settings option](/keep-your-apps-after-reinstall/two-choices.png){.medium .framed}
</details>

<details>
<summary> Confirm the earlier installation belongs to you </summary>

![Confirm these settings dialog](/keep-your-apps-after-reinstall/keep-these-settings-dialog.png){.medium .framed}
</details>

### If setup asks about storage

On **Import existing pools**, check that every pool you expect is present and switched on. Keep pools already on the server switched on too. Click **Import**. Avoid **Skip** and do not create a new pool with these drives.

<details>
<summary> Existing pools selected for import </summary>

![Import existing pools screen](/complete-setup/import-existing-pools.png){.medium .framed}
</details>

Before clicking **Finish setup**, check that the summary keeps your pools. If it lists any of your storage drives for erasure, go back and check your selections.

<details>
<summary> Review the pools that will be kept </summary>

![Setup summary showing kept storage](/complete-setup/almost-done-keep.png){.medium .framed}
</details>

## Check your files and access

A network share is how your computer reaches a folder. Your files can still be there even if the share is missing.

> **Tip:** After a restart, the dashboard can open before file sharing is ready. If your usual sign-in fails right away, give the server a few minutes and try again before changing passwords or permissions.
{.is-tip}

1. Open **Folders**. If HexOS found folders on the pool, click **Restore folders**. Review each folder before clicking **Restore**. HexOS shares restored folders as private folders. Folders you switch off are skipped. Click **Offer again** at the bottom of the **Folders** screen to see them in the list again. Leave the original folders in place.

<details>
<summary> Restore folders found on your storage pool </summary>

![Restore folders notice](/features/folders/images/restore-folders-notice.png){.medium .framed}
</details>

2. For a locked folder, follow [Restore an encrypted folder](/features/folders/encryption#restore-an-encrypted-folder). HexOS can often unlock managed folders when you sign in. Other folders need the original recovery key, passphrase or exported TrueNAS key. If you lack a required key, leave that folder locked. A new key cannot unlock the old files. Never send keys or passwords to support.

<details>
<summary> What each locked folder needs </summary>

![Encrypted folders in the restore dialog](/features/folders/images/restore-folders-encrypted.png){.medium .framed}
</details>

3. Check [local users](/features/folders/create-a-new-user) and [who can access each folder](/features/folders/who-can-see-your-folders). Add missing users and give each person only the access they had before. From another computer, [connect to the share](/features/folders/how-to-access-folder-contents) as a local user and open a familiar file.

<details>
<summary> Find a shared folder in Command Deck </summary>

![Folders available on the server](/how-to-access-folder-contents/hexos-folders.png){.medium .framed}
</details>

4. Check [installed apps](/getting-started/setup/CompleteSetup#check-apps-from-an-imported-pool) and [Virtual Machines](/features/vms). Open each app and look for your existing data. If an app or virtual machine is missing, contact support before reinstalling it or creating a replacement disk.

<details>
<summary> An imported app that needs to be started </summary>

![Start button for an imported app](/complete-setup/imported-app-start.png){.medium .framed}
</details>

## Common questions

### Can I move to a smaller boot SSD?

Do not count on swapping in a smaller drive with the installation on it. ZFS refuses a replacement drive that is too small for the pool. Instead, install HexOS on the smaller drive and restore your settings with the steps on this page. The new drive must meet the [system requirements](/getting-started/overview#system-requirements).

Before you start, [save your TrueNAS configuration and encryption keys](/troubleshooting/migrating/import-existing-pools#exporting-truenas-configuration-and-keys). The configuration file does not contain your files.

> **Danger:** Keep a separate backup of your files. Do not erase or reuse the old boot drive until you have checked your files, apps and virtual machines on the new one. Using the old drive for storage erases it.
{.is-danger}

### Why does HexOS say the server is healthy when the boot pool is degraded?

Versions before [December 30, 2026](/release-notes/command-deck/2026-12-30) did not check the boot pool, which is the storage that your server starts from. They could show **Server is healthy** on the Activity card while the boot pool had a problem. Update HexOS if you see this.

HexOS now checks the boot pool. If it is degraded, the Activity card shows **Action required!** instead of **Server is healthy**. Click the card to read what is wrong and what to do. HexOS also tells you when the boot pool is getting full. A degraded pool can keep working, but it has a problem.

To check the boot drive yourself, open **Settings** > **Health & Capabilities**, click **Run diagnostics** and read the **Boot drive** result. To see whether ZFS knows of damaged files, see [Check the boot drive for checksum errors](/features/storage#check-the-boot-drive-for-checksum-errors). **No known data errors** does not prove that the drive is healthy.

### What if TrueNAS says there is no space left on the device?

This message means something could not be saved because the space it needed was full. The message alone does not tell you the cause. Do not reinstall, and do not delete files to make room until you know what is full. Take a photo of the message and contact [HexOS support](mailto:support@hexos.com). If TrueNAS still opens, check **System** > **Boot** to see how full the boot pool is.

## Prepare for next time

[Save your TrueNAS configuration and encryption keys](/troubleshooting/migrating/import-existing-pools#exporting-truenas-configuration-and-keys). Include the **Password Secret Seed** and store the backup securely away from the server. Keep a separate backup of your files too.

<details>
<summary> Include the Password Secret Seed when saving settings </summary>

![TrueNAS configuration download options](/download-config-truenas-2.png){.medium .framed}
</details>
