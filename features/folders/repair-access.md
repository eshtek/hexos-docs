---
title: Repair access to a folder
description: What to do when other computers can't open a folder, or some of the files in it, and how Repair access fixes it
published: true
date: 2026-12-18T08:00:00.000Z
tags: folders, permissions, smb, network
editor: markdown
dateCreated: 2026-10-03T00:00:00.000Z
---

# Repair access to a folder

Sometimes your computers can't open a folder on your server, or some of the files in it, even though HexOS shows the files are there. This page explains why that happens and how **Repair access** fixes it.

<details>
<summary> A share can connect while its files stay out of reach </summary>

![An illustration of a server with a full folder, and a laptop that shows the same folder empty.](/repair-access/why-files-cant-be-opened.png){.medium}
</details>

## Fix an app that cannot read a folder

If Jellyfin can see a folder but can't play older files, check whether it can read them. **Repair app access** lets apps read existing files without giving them new permission to change or delete files. The separate **Repair access** steps below are for computers that can't open a shared folder.

1. Pause downloads, imports and other changes to the folder. In **Folders**, click the folder your app uses, such as **Movies**.
2. Click **Check app access** if it appears. If the button is missing or HexOS says the apps can already read the files, check that the app uses the right folder before changing any permissions.

<details>
<summary> Check whether apps can open existing files </summary>

![Check app access on the folder screen](/repair-access/app-read-check.png){.medium}
</details>

A large library can take a while. The dialog shows how many items HexOS has checked. Keep downloads, imports and other changes paused during both the check and the repair, until HexOS confirms that your apps can read the files. HexOS can miss a file that is added while it works.

<details>
<summary> Follow the check on a large folder </summary>

![The Repair access for Movies dialog while it checks app access, with 114688 items checked so far and the Repair app access button turned off](/repair-access/app-read-progress.png){.medium}
</details>

3. Review the apps in the list. The change applies to every app using the same account, including stopped apps. If the list looks wrong, close the dialog without making changes.
4. Check **Let these apps read this folder and its contents**, then click **Repair app access**.

<details>
<summary> Review the apps before you allow access </summary>

![Jellyfin listed in the confirmation for the Movies folder](/repair-access/app-read-confirm.png){.medium}
</details>

After you click **Repair app access**, the count starts over for each of three steps: checking the folder again, granting access and verifying that the apps can read the files.

When HexOS confirms that your apps can read every item it checked, try opening an older file. If it's missing from Jellyfin, rescan the library and try again.

If a message says that HexOS can't tell how this ended, the check or repair may still be running. Look in Activity first. Keep downloads, imports and other changes to the folder paused, and don't check again while Activity still shows it running.

If Activity or a message confirms that the repair stopped, some files may already have changed. Run **Check app access** again and repair what is left. Keep all changes paused until HexOS finishes.

If the folder contains another dataset, HexOS can't offer this repair. A server on an older HexOS version can also refuse a folder with too many items to check. Contact support before resetting permissions.

## When this happens

Every file and folder on your server carries a set of permissions. The permissions say who can open it. HexOS sets these permissions for you when you create a folder.

The permissions can change when files arrive from somewhere else. For example:

- You rebuilt your storage and copied your files back from a backup.
- You moved a folder from another server.
- You or someone else changed the permissions in TrueNAS.

When that happens, your computers can still connect to the folder, but they can't open what is inside:

- On a Mac, the folder opens but looks empty.
- On Windows or Linux, you see a message that you don't have permission.

Making the folder **Public** doesn't help, because **Public** only decides who can connect. It doesn't change the permissions on the files.

## How HexOS tells you

When you open a folder on the **Folders** screen, HexOS checks the folder and some of the files and folders inside it. If your computers can't open them, the folder's info panel shows a yellow message:

- **This folder can't be opened from other computers** when the folder itself is affected.
- **Some files in this folder can't be opened from other computers** when only the things inside it are affected.

<details>
<summary> This folder can't be opened from other computers </summary>

![folder-access-warning.png](/repair-access/folder-access-warning.png){.medium .framed}
</details>

The message has a **Check access** button and a **How Repair access works** link to this page.

> **Info:** The yellow message comes from a sample of the files. If your computers still can't open some files and you see no message, ask in the [HexOS Discord Community](https://discord.gg/fCW2htvYdz).
{.is-info}

HexOS doesn't show the message for a locked folder. Unlock the folder first. It also doesn't show it for **Virtualization Install Media**, because HexOS manages that folder itself.

## HexOS checks every file first

When you click **Check access**, a dialog opens and HexOS reads the permissions of every file and folder inside. The dialog says **This check doesn't change anything.** HexOS changes permissions only after you click **Repair access** in that dialog. For each account on your server, and for your apps, it compares the permissions on each item with the permissions the repair would give it.

<details>
<summary> HexOS checks permissions on each item </summary>

![An illustration of a magnifying glass that checks a row of files and folders one by one.](/repair-access/hexos-checks-every-file.png){.medium}
</details>

This takes a few seconds. HexOS never takes away access that a person already has. It asks before it changes what your apps can open.

## Your folder stays in use

HexOS doesn't turn sharing off or stop your apps during the repair. Your computers and apps can keep using the folder.

HexOS checks every file right before it changes anything. If an app changes the permissions on a file while the repair is running, that change can be replaced. Your files themselves are safe: only permissions change.

If an app uses the folder, the dialog says **Stop the app that uses this folder first, if you can.** The line under it names the apps that use the folder. To stop an app, click it on the **Apps** screen, then click **Stop**. Start it again when the repair is done.

## Repair access

1. On the **Folders** screen, click the folder.
2. In the yellow message, click **Check access**. If you hold the pointer over the button, a short tip says what it does.

<details>
<summary> Check access button and its tip </summary>

![repair-access-hover-tip.png](/repair-access/repair-access-hover-tip.png){.medium .framed}
</details>

3. Wait while the dialog shows **Checking the files in this folder…**.
4. Read the dialog. Each line has a short note under it that says more.
   - **HexOS saves a snapshot first.** The note says that permissions set outside HexOS are replaced, and the snapshot keeps the old ones.
   - **Stop the app that uses this folder first, if you can.** This line shows only when an app uses the folder. The note names the apps. The section above, "Your folder stays in use", explains why.
   - **Removes 1 old account.** Some files still name an account that isn't on this server, usually one from an old server. Repair access removes it.
5. If the dialog shows a box that starts with **Let my apps**, read the next section, then check the box.
6. Click **Repair access**.

<details>
<summary> Repair access dialog </summary>

![repair-access-confirm.png](/repair-access/repair-access-confirm.png){.medium .framed}
</details>

7. HexOS starts the repair. The info panel shows **Repairing access. A large folder can take a while.** The Activity Center shows each step.

<details>
<summary> Repairing access </summary>

![repair-access-in-progress.png](/repair-access/repair-access-in-progress.png){.medium .framed}
</details>

8. When the repair is done, HexOS checks every file again, and the message goes away. Accounts that can connect to the folder and have the standard permissions can open what the repair changed. See [What the repair changes](#what-the-repair-changes).

<details>
<summary> The folder after the repair </summary>

![folder-access-repaired.png](/repair-access/folder-access-repaired.png){.medium .framed}
</details>

While HexOS repairs a folder, you can't edit, delete or lock that folder. HexOS repairs one folder at a time.

## Your apps keep working

When you install an app, HexOS gives the app access to the place you choose for it. That place is often a folder inside a shared folder, for example **Movies** inside **Media**.

Repair access gives every file in the folder the same permissions. That would replace the app's own access, and the app could stop opening files that you added yourself. So HexOS asks first:

- **Let my apps read everything in this folder**, when your apps only read the files.
- **Let my apps read and change everything in this folder**, when your apps also change them.
- **Let my apps fully manage everything in this folder**, when your apps could also change who can open the files. HexOS gives apps this on their own folders when you install them, so you see this one most often.

<details>
<summary> Permissions for apps </summary>

![An illustration of three app icons connected to one large folder, and a hand that checks a box.](/repair-access/apps-keep-working.png){.medium}
</details>

The **Repair access** button stays off until you check the box. HexOS gives your apps only what they had before, now for the whole folder. Each app still sees only the folders you set up for it.

If you don't want to give your apps the whole folder, close the dialog. Nothing changes.

## When someone would lose access

Sometimes a person's account has its own access to some files in the folder, for example a folder that only one family member can change. Repair access would take that away, so HexOS doesn't run it.

The dialog lists each account and the number of items where the repair would remove permissions. An account might have permission to read a subfolder even though it can't open the folder above it. If the folder above it becomes accessible later, the account can use that permission. Repair would remove it, so HexOS keeps it. The **Repair access** button stays off. You can close the dialog without changing anything.

<details>
<summary> Repair would remove an account’s permissions </summary>

![repair-access-blocked.png](/repair-access/repair-access-blocked.png){.medium .framed}
</details>

HexOS also doesn't run the repair when it can't read some of the files, or when files keep changing while it checks (for example, an app that is busy with the folder). Stop the apps that use the folder, then try again.

<details>
<summary> A grant on a subfolder is protected </summary>

![An illustration of a person who holds the key to one folder, and a hand that signals stop.](/repair-access/no-one-loses-access.png){.medium}
</details>

> **Help:** If an account would lose access and you still need your computers to open the folder, ask in the [HexOS Discord Community](https://discord.gg/fCW2htvYdz).
{.is-troubleshooting}

## What the repair changes

Repair access sets the permissions on the folder and on everything in it back to the way HexOS sets them. For example, the standard permissions give members of `builtin_users` access to the repaired contents. An account outside that group still needs permission from another entry. Repair access keeps each account's group memberships.

> **Warning:** Repair access replaces restrictions that were set on files outside HexOS, for example in TrueNAS. It also removes accounts that aren't on this server.
{.is-warning}

Repair access doesn't change:

- **Your files.** Nothing is deleted, moved or changed. Only the permissions change.
- **Access that people have.** If a person would lose access, the repair doesn't run.
- **Who can connect to the folder.** A **Public** folder stays public. A **Private** folder still lets in only the users you chose in HexOS.
- **Separate storage areas inside the folder.** Some apps keep their data in a storage area of its own (a dataset) inside a folder. Repair access leaves those alone.

## HexOS saves a snapshot first

Before it changes anything, HexOS saves a snapshot of the folder. A snapshot records the folder as it is at that moment, including the old permissions. It uses almost no space at first. HexOS keeps it, so the folder can be put back if something goes wrong.

<details>
<summary> The snapshot preserves the old permissions </summary>

![An illustration of a server with a saved copy of its folder on a shelf beside it.](/repair-access/snapshot-first.png){.medium}
</details>

## If something goes wrong

- If the repair can't finish, the Activity Center shows **Failed to repair access to folder** and says why. Click **Check access** and try again.
- If some files still can't be opened after the repair, the Activity Center says so. Ask in the HexOS Discord Community.
- If your server or HexOS restarts during the repair, HexOS carries on by itself when it starts again.

> **Help:** If a folder still can't be opened after the repair, ask in the [HexOS Discord Community](https://discord.gg/fCW2htvYdz).
{.is-troubleshooting}
