---
title: Set up HexOS Anywhere on ZimaOS
description: Add the HexOS app store to ZimaOS or CasaOS, install HexOS Anywhere, and give your apps their own web addresses
published: false
date: 2026-12-18T00:00:00.000Z
tags: hexos anywhere, remote access, zimaos, casaos, zima, app store
editor: markdown
dateCreated: 2026-12-18T00:00:00.000Z
---

# Set up HexOS Anywhere on ZimaOS

<!--
Before publishing:
- The store at github.com/eshtek/hexos-apps is public and holds the listing for version 0.5.2. The image is eshtek/anywhere on Docker Hub, which is public.
- On ZimaOS 1.8.1 the store was added and the app installed through the API, from a LAN-only store. The app reached its setup page on port 43710. Nobody has used the App Store's own dialog, so walk the steps on a box and correct the names of the controls.
- The source address for ZimaOS before 1.8 and for CasaOS has never been tried.
- Add screenshots of the add-source dialog and the installed app.
-->

HexOS Anywhere installs on ZimaOS from the HexOS app store. This guide adds the store, installs Anywhere, and opens its page.

## Before you start

> **Requirement:** You need a HexOS account and an Anywhere license. You can buy a license at [hexos.com/anywhere](https://hexos.com/anywhere).
{.is-success}

Anywhere has been installed on ZimaOS 1.8.1.

## Add the HexOS app store

1. Open your ZimaOS dashboard and open the **App Store**.
2. Open the list of app sources and choose to add a source.
3. Paste the address for your version and confirm.

For ZimaOS 1.8 and later:

```
https://raw.githubusercontent.com/eshtek/hexos-apps/main/zimaos/store.json
```

For ZimaOS before 1.8, and for CasaOS:

```
https://github.com/eshtek/hexos-apps/archive/refs/heads/main.zip
```

**HexOS Apps** appears among your app sources.

## Install Anywhere

1. Find **HexOS Anywhere** in the App Store and click **Install**.
2. When the install finishes, click **HexOS Anywhere** on your dashboard. The Anywhere page opens at `http://<your server's address>:43710` and shows **Welcome**.
3. Follow [Set up your server](/features/remote-access/standalone#set-up-your-server) to sign in and choose your license.

## Add your apps

Open **Apps** on the Anywhere page and click **Add an app**. The list shows the apps installed on your server. An app on the same server has a local address that starts with `127.0.0.1`.

[Add an app](/features/remote-access/standalone#add-an-app) covers the rest of the steps.

## Where settings are kept

Anywhere keeps its settings in `/DATA/AppData/hexos-anywhere/data`. They are kept when the app is updated.

## Remove Anywhere

1. On the Anywhere page, open **Settings** > **Server** and click **Unclaim**. Your license becomes available for another server.
2. Uninstall **HexOS Anywhere** from your dashboard as you would any other app.
