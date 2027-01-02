---
title: Troubleshooting
description: Find help with installation, connections, apps and storage.
published: true
date: 2026-08-20T19:30:00.000Z
tags: 
editor: markdown
dateCreated: 2026-06-08T15:44:02.077Z
---

# Troubleshooting

Something not working? Find the area below that matches what you are seeing.

> **Help:** If your problem is not covered here, ask in the [HexOS Discord Community](https://discord.gg/fCW2htvYdz); other users and the team are there.
{.is-troubleshooting}

## Fix updates in Discord

If HexOS support links your report to a fix, you may receive an automatic update in your support conversation when the team prepares the fix. A later message may say the fix is in testing and give an estimated release window. You can keep using a workaround while testing finishes.

To stop these updates, send `stop fix updates` as a message on its own in that conversation. This stops automatic fix updates across all your Discord support conversations. You can still ask the team for help.

## Setting up

- [**Recover HexOS after a boot drive fails**](/troubleshooting/failed-boot-drive) - Get back to your files with or without saved server settings
- [**Installation issues**](/troubleshooting/installation) - USB imaging problems and installer failures
- [**UEFI boot mode**](/troubleshooting/uefi-boot-mode) - Why HexOS needs UEFI mode, and how to switch or reinstall
- [**Avoid USB drives**](/troubleshooting/usb-drives) - Why USB drives cause problems and what to use instead
- [**Test memory with a USB drive**](/troubleshooting/memory-test-usb) - Run a separate memory test when HexOS returns without a result
- [**UGREEN NAS keeps restarting**](/troubleshooting/ugreen-watchdog) - Turn off the BIOS watchdog that restarts a UGREEN NAS every few minutes
- [**Connection issues**](/troubleshooting/connection) - Server not getting an IP address, discovery problems
- [**Reconnect HexOS after replacing the app**](/troubleshooting/repair-hexos-catalog-replacement) - Restore access to a claimed server after installing the catalog app
- [**Reconnect after reinstalling TrueNAS**](/troubleshooting/reinstalled-truenas) - Reconnect your existing HexOS server after reinstalling TrueNAS and importing its apps pool
- [**TrueNAS access restrictions**](/troubleshooting/truenas-access-restrictions) - Check an existing allowed list that may block HexOS discovery
- [**Network ports**](/troubleshooting/network-ports) - What ports 43705 and 43706 are for, and whether it is safe to block them
- [**DNS rebind protection**](/troubleshooting/dns-rebind-protection) - Your router is blocking local access to your server
- [**Local access to your server**](/troubleshooting/local-access) - Find your server's own address on your home network, and let the Command Deck open it for you
- [**TrueNAS has network changes waiting**](/troubleshooting/truenas-network-changes-waiting) - Clear a waiting network change in TrueNAS so the Command Deck can change your network settings
- [**Your server's address changed**](/troubleshooting/server-address-changed) - Update phones, bookmarks and network drives after your server got a new address

## Signing in

- [**Sign-in and account issues**](/troubleshooting/sign-in) - Claiming your server, Command Deck login, local server authentication
- [**Clear browser cache**](/troubleshooting/browser-cache) - Fix login issues and UI problems caused by stale browser data

## Apps

- [**Application errors**](/troubleshooting/apps) - Installation, update, and startup failures, GPU pass-through, app curation resets
- [**App stuck starting**](/troubleshooting/app-stuck-starting) - Update an app that keeps showing Deploying or Crashed
- [**Apps still use your server's old address**](/troubleshooting/apps-old-server-address) - Update apps that can't be found after your server's address on your home network changed
- [**Connect ARM to Radarr or Sonarr**](/troubleshooting/arm-folder-access) - Restore access to completed rips after changing an app's download folders
- [**Common questions about apps**](/troubleshooting/apps-common-questions) - Short answers about Reset App Curation, Immich backups, failed updates, shared folders and what to send to support

## Storage and drives

- [**Storage and drive issues**](/troubleshooting/storage-and-drives) - Drives not recognized, pool creation problems
- [**Drive failure**](/troubleshooting/drive-failure) - Check a failed or failing drive and follow the replacement guidance
- [**Files that can't be read**](/troubleshooting/pool-data-errors) - Damaged files on a pool, Repair for a damaged TrueNAS file, Check pool and Reset error count
- [**Why your pool size changes**](/troubleshooting/pool-size) - How HexOS calculates a pool's size, and why it can grow past your drives or shrink when you delete files

## Hardware

- [**Ryzen idle freezes**](/troubleshooting/ryzen-idle-freeze) - Fix random idle freezes on Ryzen 1000–3000 systems with one BIOS setting
- [**Network cards with known issues**](/troubleshooting/network-cards) - What the network warning means and which cards work well with TrueNAS
- [**Intel I225 and I226 cards that drop off the network**](/troubleshooting/intel-i225-i226-link-loss) - Stop a 2.5 gigabit Intel card from disconnecting when idle
- [**Intel X520 cards and SFP+ modules**](/troubleshooting/intel-x520-sfp-modules) - Why an X520 port stays down with some SFP+ modules, and the setting that lets it use them
- [**USB network adapters**](/troubleshooting/usb-network-adapters) - Why a USB adapter is a poor fit for a server and what to use instead
- [**SSDs for pool data**](/troubleshooting/ssds-for-pool-data) - Why QLC and DRAM-less SSDs are flagged as pool data and which SSDs to choose
- [**Slow drive warning**](/troubleshooting/slow-drive) - Why HexOS warns that one drive writes much more slowly than the others in its pool, and what to do

## Accessing your files

- [**File sharing**](/troubleshooting/file-sharing) - Fix Windows 11 connections to your folders

## Migrating and upgrading

Planned changes to a working server; moving hardware, restructuring storage, or running a required upgrade. See [Migrating and upgrading](/troubleshooting/migrating) for all of these together.

- [**Import existing pools**](/troubleshooting/migrating/import-existing-pools) - Move drives from TrueNAS or a previous install without wiping them
- [**Move to new hardware**](/troubleshooting/migrating/new-hardware) - Move apps, VMs, and data to a different machine
- [**Immich storage migration**](/troubleshooting/migrating/immich-storage) - Move Immich photos to a new storage configuration
- [**Update HexOS 24.10 to 25.10**](/troubleshooting/migrating/truenas-24-to-25) - Bring an early-adopter server from the specified older TrueNAS train
- [**Update Immich to Postgres 18**](/troubleshooting/migrating/immich-postgres-18) - Required database upgrade for Immich

## Store purchases

- [**Set a password after guest checkout**](/troubleshooting/guest-password) - Get a fresh link if your welcome email opens an error page.
- [**Missing store receipt**](/troubleshooting/missing-store-receipt) - What to send customer service when a receipt never arrived or the checkout email was wrong

## Stuck tasks

Open the bell and check **Jobs** for the task's status and error. A slow task is not necessarily stuck. Dismissing a notification does not repair the underlying operation. Save the error and ask for help before interrupting storage work.

> **Warning:** Always back up important data before making system changes or troubleshooting storage issues.
{.is-warning}
