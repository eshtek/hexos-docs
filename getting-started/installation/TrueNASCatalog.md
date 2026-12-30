---
title: Install HexOS from the TrueNAS app catalog
description: Already running TrueNAS? Add HexOS to the server you have, without reinstalling or rebuilding your pools.
published: true
date: 2026-12-07T12:00:00.000Z
tags: install, installation, truenas, app catalog, migrating
editor: markdown
dateCreated: 2026-12-07T12:00:00.000Z
---

# Install HexOS from the TrueNAS app catalog

If your server already runs TrueNAS, you don't need our installer or a USB drive. HexOS is an app in the TrueNAS app catalog. You install it like any other app, then claim your server in the Command Deck. It takes a few minutes.

Nothing on your server is wiped. Your pools, datasets, shares, users and apps stay as they are.

## Should I use the app or a fresh install?

If you already run TrueNAS, keep it and install the app. It's the easier way. You get the same HexOS either way, and you skip reinstalling, importing your pools and setting everything up again.

Use the [installation guide](/getting-started/installation/InstallGuide) instead when the server doesn't run TrueNAS yet, or when you want to start over on an empty boot drive.

## Which TrueNAS versions work

HexOS works on **TrueNAS 25.04.2.6 or newer**, up to the latest 25.10 release. We recommend **TrueNAS 25.10.8**.

> **Warning:** Don't update TrueNAS past the 25.10 releases yet. HexOS doesn't support the next major TrueNAS release until we've tested it. Once your server is in HexOS, the Command Deck offers the TrueNAS updates we have approved, so you can let HexOS tell you when to update.
{.is-warning}

To check your version, look at the **System Information** card on the TrueNAS dashboard.

## What you need

- A server running a supported TrueNAS version, as described above.
- At least one storage pool. TrueNAS needs a pool before it can install any app, and HexOS is no different.
- The password for an administrator account on your TrueNAS system, such as `truenas_admin` or `root`.
- A [HexOS account](https://deck.hexos.com/). You can create one while you claim the server.

## Install the app

1. In TrueNAS, open **Apps**, click **Discover Apps** and search for "hexos".
2. Click the **HexOS** app, then click **Install**. There are no settings to change, so click **Install** again at the bottom of the form.
3. Wait until the app shows **Running** on the Apps screen. Click its **Web UI** button, then click **Claim this server**.

<details>
<summary> The HexOS page on your server </summary>

![The HexOS page on the server, with the Claim this server button](/blog/truenas-catalog-1-claim-this-server.png){.medium .framed}
</details>

4. Sign in to your HexOS account, or create one. Your server is already found and waiting. Click **Claim**.

<details>
<summary> Your server, found in the Command Deck </summary>

![A new server is detected, running HexOS from the TrueNAS app catalog](/blog/truenas-catalog-2-server-detected.png){.medium .framed}
</details>

5. Under **TrueNAS admin account**, pick an administrator account on your TrueNAS system and enter its password. Click **Continue**.

<details>
<summary> Choosing the TrueNAS admin account </summary>

![The Server basics step, asking which TrueNAS admin account to use](/blog/truenas-catalog-3-admin-account.png){.medium .framed}
</details>

HexOS finishes installing and opens the Command Deck for your server. Your server keeps the name you gave it in TrueNAS.

> **Tip:** If the installation stops partway, select the server in the Command Deck and click **Finish installing HexOS**. HexOS also tries again by itself within about 15 minutes.
{.is-tip}

## Do I need a license?

Yes, to use HexOS on the server. Before you have one, the Command Deck shows your server, folders, drives and apps, but it won't change anything. That gives you a free look around before you buy.

Two tools work without a license: [Drive Certification](/features/storage/drive-certification) and the memory test. You can test your hardware for free.

To make changes, your server needs a HexOS license. See [plans and pricing](https://hexos.com/pricing).

> **Info:** Buddy Backup needs an active HexOS license on both servers: the one sending the backup, and the one storing it. The app doesn't change that. A server that only stores a buddy's backup still needs its own license. If either license ends, the backup pauses until it's back. The copy already stored is never deleted.
{.is-info}

## What stays the same

- Your shares show up in HexOS as folders.
- Your TrueNAS apps show up in HexOS alongside the apps you install from the HexOS catalog.
- A dataset without an SMB share won't show up as a folder. It stays on your server, and you can still manage it in TrueNAS.
- NFS, iSCSI, S3 and directory services keep running as they do today. HexOS leaves their settings alone.
- The full TrueNAS interface stays available whenever you want it.

## If you change your mind

You can remove HexOS at any time. Your pools, shares and apps stay on your TrueNAS system. Features that only HexOS provides, such as Buddy Backup and HexOS Anywhere, stop working once it's removed.

> **Help:** Stuck while installing or claiming? Ask in the [HexOS Discord Community](https://discord.gg/fCW2htvYdz).
{.is-troubleshooting}
