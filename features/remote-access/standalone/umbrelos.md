---
title: Set up HexOS Anywhere on umbrelOS
description: Add the HexOS community app store to umbrelOS, install HexOS Anywhere, and give your Umbrel apps their own web addresses
published: false
date: 2026-12-18T00:00:00.000Z
tags: hexos anywhere, remote access, umbrel, umbrelos, community app store
editor: markdown
dateCreated: 2026-12-18T00:00:00.000Z
---

# Set up HexOS Anywhere on umbrelOS

<!--
Before publishing:
- The store at github.com/eshtek/hexos-apps is public and holds the listing for version 0.5.2. The image is still private, and the install needs it public.
- The install was run on umbrelOS 2.1.0 through umbreld's API, and once by hand from a LAN-only store. Nobody recorded the menu names. Walk steps 1 to 6 on a box and correct the names of the controls.
- Add screenshots of the store dialog and the installed app.
-->

HexOS Anywhere installs on umbrelOS from the HexOS community app store. This guide adds the store, installs Anywhere, and opens its page.

## Before you start

> **Requirement:** You need a HexOS account and an Anywhere license. You can buy a license at [hexos.com/anywhere](https://hexos.com/anywhere).
{.is-success}

Anywhere has been installed on umbrelOS 2.1.0.

## Add the HexOS app store

1. Open your Umbrel's home screen and open the **App Store**.
2. Open the menu at the top right of the App Store and click **Community App Stores**.
3. Paste this address and click **Add**:

```
https://github.com/eshtek/hexos-apps
```

The **HexOS** store appears in the list of community app stores.

## Install Anywhere

1. Open the **HexOS** store and click **HexOS Anywhere**.
2. Click **Install**. Umbrel downloads the app and adds it to your home screen.
3. Click **HexOS Anywhere** on your home screen. Umbrel asks for your Umbrel password first, then the Anywhere page shows **Welcome**.
4. Follow [Set up your server](/features/remote-access/standalone#set-up-your-server) to sign in and choose your license.

On umbrelOS the Anywhere page uses port 38710, not 43710. Umbrel opens it for you from the home screen.

## Add your Umbrel apps

Open **Apps** on the Anywhere page and click **Add an app**. The list shows the apps installed on your Umbrel.

Umbrel apps don't have a port on the server itself, so Anywhere lists each one at its container's own address, such as `172.18.0.4:8096`. You don't need to type or change that address. When Umbrel restarts an app and its address changes, Anywhere follows it within 30 seconds.

[Add an app](/features/remote-access/standalone#add-an-app) covers the rest of the steps.

## Update Anywhere

Updates arrive in the App Store like any other app's. Umbrel checks the HexOS store for a new version every 5 minutes. Your sign-in and your apps are kept across an update.

## Remove Anywhere

1. On the Anywhere page, open **Settings** > **Server** and click **Unclaim**. Your license becomes available for another server.
2. Uninstall **HexOS Anywhere** from your Umbrel as you would any other app.
