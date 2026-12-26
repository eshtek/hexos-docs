---
title: Uninstall an app
description: Learn what uninstalling an app removes and what stays on your server.
published: true
date: 2026-12-19T00:00:00.000Z
tags: apps
editor: markdown
dateCreated: 2026-12-19T00:00:00.000Z
---

# Uninstall an app

This page explains what happens to an app's files when you uninstall it. You can choose to keep them for later or delete them for good.

## Words used on this page

- **App folders** are the folders HexOS made for the app in your **Applications** location. Most apps keep their settings and database there.
- **TrueNAS storage** is storage that TrueNAS made for one app. You can't see it in your folders. Some apps keep their data there instead of in app folders.
- **Docker-only files** are files an app kept inside its own program space. They are not in any folder you can see.

## Start the uninstall

1. Click **Apps** in the menu.
2. Click the app you want to remove.
3. Click **Uninstall**.

A dialog opens. It has one checkbox: **Also delete this app's folders and stored data**.

## Uninstall and keep the app's data

Leave the checkbox empty and click **Uninstall**.

<details>
<summary> Uninstall with the checkbox empty </summary>

![keep-data.png](/features/apps/uninstall-an-app/keep-data.png){.medium .framed}
</details>

What stays on your server:

- The app's folders stay.
- TrueNAS storage made for the app stays.
- Login details that HexOS made for the app are saved.

What is removed:

- The app itself.
- Docker-only files.

If you install the same app again later, it uses the folders and TrueNAS storage that stayed. You can sign in with the same login details.

> **Info:** Most apps keep nothing important in Docker-only files. An app that does would lose those files when you uninstall it, with or without the checkbox.
{.is-info}

## Uninstall and delete the app's data

Check **Also delete this app's folders and stored data**, then click **Uninstall**.

<details>
<summary> Uninstall with the checkbox checked </summary>

![delete-data.png](/features/apps/uninstall-an-app/delete-data.png){.medium .framed}
</details>

> **Danger:** This permanently deletes the app's folders and stored data. You can't undo it. Make a backup of anything you want to keep first.
{.is-danger}

HexOS deletes:

- The app's folders in **Applications**, with their snapshots.
- The TrueNAS storage made for this install of the app, with its snapshots.

HexOS keeps:

- A folder that another app or a share also uses. The dialog names that folder before you click **Uninstall**.
- TrueNAS storage left behind by an earlier install with the same name.

## Why HexOS sometimes keeps TrueNAS storage

TrueNAS stores an app's storage under the app's name. When you install an app, uninstall it, and later install it again with the same name, the old storage can still be there. TrueNAS can only delete all storage under that name at once.

Before it deletes anything, HexOS checks that every piece of storage under the app's name belongs to the app you are removing. If one piece does not, or if HexOS can't check, it keeps all of the app's TrueNAS storage. It also keeps the app's login details, so a later install can open that storage again.

The app itself and its folders in **Applications** are still deleted.

> **Tip:** Kept storage takes up space but does no harm. If you install the same app again with the same name, it uses that storage again.
{.is-tip}

## If you want the space back

Kept storage can only be removed inside TrueNAS, and removing the wrong storage deletes another app's data for good.

> **Help:** Ask in our [Discord](https://discord.gg/fCW2htvYdz) before you remove anything. We can help you check which storage is safe to delete.
{.is-troubleshooting}

## Check that it worked

Click **Apps** in the menu. The app no longer shows as installed. If you kept the data, install the app again and sign in: your settings and files are still there.
