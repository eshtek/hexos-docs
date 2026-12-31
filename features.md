---
title: Features
description: 
published: true
date: 2026-10-07T00:00:00.000Z
tags: 
editor: markdown
dateCreated: 2026-06-08T15:40:38.908Z
---

# Features

Once your server is up and running, you'll have access to everything you need to manage your data, run applications, share files across your network, and keep your system running smoothly.

This document will briefly introduce each screen within HexOS.

## Dashboard

The Dashboard is the first screen you see after logging into the [web interface](https://deck.hexos.com/) after installing HexOS.

From the dashboard you can 
- Review system activities
- Apply OS updates
- Monitor resource usage
- Control your installed applications & virtual machines
- Review alerts and errors

By default you will see system information, storage, and apps on your dashboard. However this display is configurable in [preferences](/features/settings/#preferences) which can be found in the [settings](/features/settings/) tab.

## Storage

The Storage screen allows users to configure and manage storage resources such as pools and disks.

From the Storage screen you can
- Create new pools
- Delete pools
- Expand existing pools
- View the status of pools
- View the health of pools & drives

[Read more about the Storage screen here.](/features/storage)


## Folders

The Folders screen allows us to configure and manage folders and user accounts.

From the Folders screen you can
- Create folders
- Manage folders
- Share folders over the network
- Set up backup with Apple Time Machine or Windows Backup
- Create user accounts
- Manage user accounts

[Learn more about the Folders screen here.](/features/folders/)

## File browser

The file browser lets us work with the contents of our folders from the Command Deck.

From the file browser you can
- Browse, sort, and search the files in a folder
- Upload files and whole folders
- Download files to your computer
- Create, rename, move, copy, and delete files and folders
- Download a file from the internet straight to the server
- Burn an ISO to a USB stick plugged into the server

[Learn more about the file browser here.](/features/file-browser)

## Apps

The Apps screen allows us to install and manage apps.

From the Apps screen you can
- Install apps
- Modify apps
- Open the WebUI for apps
- View status of apps
- Update individual apps or use **Update all** on the **Installed apps** screen
- View apps catalog

[Read more about the Apps screen here.](/features/apps/)

## Backups

The Backups screen keeps a copy of your folders on a buddy's server or on another server you own. Buddy Backups is in beta. Each server in a backup needs a license that covers Buddy Backup. It works on the hosted Command Deck at [deck.hexos.com](https://deck.hexos.com).

From the Backups screen you can
- Set up a new backup
- Answer backup requests from a buddy
- See the backups this server sends and the backups it stores for others
- Restore a folder from a backup
- Move a backup to a new server after losing one
- View a map of all your backups

[Read more about Buddy Backups here.](/features/backups)

## Virtual Machines

The VMs screen runs other computers inside your server: Windows, a Linux desktop, or a small appliance system such as Home Assistant OS or Plex Media Server. Virtual Machines is in beta. Creating and running a VM needs a license that covers VM controls. Your server needs at least 4 processor cores, 8 GB of memory, and 32 GB of free space on a pool.

From the VMs screen you can
- Set up a VM from the catalog, with the operating system and apps installed for you
- Build a custom VM from your own installer ISO
- Open a VM's screen in your browser, or with Remote Desktop
- Change a VM's processor cores, memory, and disks
- Hand a graphics card or USB devices to a VM
- Start, stop, rename, and uninstall VMs

[Read more about Virtual Machines here.](/features/vms)

## Moving a server to a fresh TrueNAS install

When you move your drives or virtual disks to a fresh TrueNAS install, HexOS finds the settings from your earlier install and asks what to do with them.

[Read more about keeping your HexOS settings after a reinstall here.](/features/servers/keep-your-apps-after-reinstall)

## Settings

The Settings screen allows us to modify our server preferences.

From the Settings screen you can
- Manage network preferences
- Change server name
- Unclaim the server, or erase it with System wipe. See [Reset](/features/settings/reset).
- View notification logs
- Modify the Dashboard
- Manage location preferences
- Open the TrueNAS UI

[Read more about the Settings screen here.](/features/settings/)

## Notifications

The Notifications screen shows alerts and updates on our servers.

From the Notifications screen you can view
- Server updates
- Application updates
- Server warnings
- Disk failure warnings

[Read more about notifications here.](/features/notifications/)

## Profile

Your profile menu lives in the top-right corner of the HexOS deck. 

From the profile menu you can
- Switch to dark mode
- Change languages
- Jump to our Community Hub
- Send feedback
- Sign out
