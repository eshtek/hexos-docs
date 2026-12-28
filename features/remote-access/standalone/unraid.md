---
title: Set up HexOS Anywhere on Unraid
description: Install the HexOS Anywhere plugin on Unraid, and give your Docker apps their own web addresses
published: false
date: 2026-12-22T00:00:00.000Z
tags: hexos anywhere, remote access, unraid, plugin, docker
editor: markdown
dateCreated: 2026-12-18T00:00:00.000Z
---

# Set up HexOS Anywhere on Unraid

<!--
Before publishing:
- The plugin was installed, updated, removed and installed again on Unraid 7.4.1 with Unraid's `plugin` command, which is what the Install Plugin box runs. It also came up by itself after a reboot. A tester installed it on Unraid 7.4.1 from the Install Plugin box, and the screenshots of the install come from that run. That run installed release 0.5.3.
- The store repo is public since 2026-12-18, and the plugin file at the address below installs release 0.5.4. Its checksum was checked against the public download.
- A first sign-in on a fresh plugin install has not been run. The test install carried a sign-in over from the container.
- The custom network row under "Add your apps" has not been run.
- The Add an app screenshot shows sample values: a server named tower and the account alex@example.com. It was taken on Anywhere 0.4.4 from the container install. Retake it on the plugin.
-->

HexOS Anywhere installs on Unraid as a plugin. This guide installs it and opens its page.

## Before you start

> **Requirement:** You need a HexOS account and an Anywhere license. You can buy a license at [hexos.com/anywhere](https://hexos.com/anywhere).
{.is-success}

Anywhere is not listed in Community Applications, so you won't find it on the **Apps** tab.

## Install Anywhere

1. Open the **Plugins** tab and click **Install Plugin**.
2. Paste this address into the box and click **Install**.

    ```text
    https://raw.githubusercontent.com/eshtek/hexos-apps/main/unraid/hexos-anywhere.plg
    ```

3. Wait for "plugin: hexos-anywhere.plg installed" and click **Dismiss**.
4. Open **Settings** > **Network Services** > **HexOS Anywhere** and click **Open Anywhere**. The Anywhere page opens at `http://<your server's address>:43710` and shows **Welcome**.
5. Follow [Set up your server](/features/remote-access/standalone#set-up-your-server) to sign in and choose your license.

<details>
<summary> The Install Plugin box </summary>

![The Install Plugin tab with the HexOS Anywhere address pasted in and the Install button](/features/remote-access/standalone/unraid-install-plugin.png){.medium .framed}
</details>

<details>
<summary> A finished install </summary>

![The Install Plugin window showing that hexos-anywhere.plg is installed, with the Dismiss button](/features/remote-access/standalone/unraid-install-finished.png){.medium .framed}
</details>

<details>
<summary> HexOS Anywhere in Settings </summary>

![The HexOS Anywhere settings page showing Running, its address, Open Anywhere and Restart](/features/remote-access/standalone/unraid-settings.png){.medium .framed}
</details>

<details>
<summary> The Welcome page </summary>

![The Anywhere page showing Welcome and Get started](/features/remote-access/standalone/unraid-welcome.png){.medium .framed}
</details>

Anywhere opens no ports to the internet, and you don't forward anything on your router.

## What the plugin adds

| Where | What it is for |
| --- | --- |
| **Settings** > **Network Services** > **HexOS Anywhere** | Shows whether Anywhere is running, opens its page, and restarts it. |
| The `anywhere` command in the Unraid terminal | Manages Anywhere without the page. [Commands](/features/remote-access/standalone/terminal#commands) lists what it can do. |
| `/boot/config/plugins/hexos-anywhere` on the USB stick | Keeps your sign-in, your apps and their certificates. |

Anywhere runs on the server itself, not in a container. It starts when Unraid boots and keeps running while the array is stopped.

## Add your apps

Open **Apps** on the Anywhere page and click **Add an app**. The list shows your Docker containers that have a web page, each with the local address Anywhere will use.

<details>
<summary> Unraid containers in Add an app </summary>

![Add an app listing Actual Budget, Jellyfin and Uptime Kuma, each at 127.0.0.1 and its port](/features/remote-access/standalone/unraid-choose-an-app.jpg){.medium .framed}
</details>

How Anywhere reaches a container depends on the container's network on the **Docker** tab.

| The app's network | Local address to use | Example |
| --- | --- | --- |
| `bridge` | `127.0.0.1` and the port after the colon under **LAN IP:Port** | `127.0.0.1:8096` |
| `host` | `127.0.0.1` and the app's own port | `127.0.0.1:8096` |
| A custom network with its own IP address, such as `br0` | The app's own IP address and its port | `192.168.1.50:8096` |

An app on a custom network can only be reached when **Host access to custom networks** is turned on under **Settings** > **Docker**.

[Local address](/features/remote-access/standalone#local-address) explains these addresses, and [Add an app](/features/remote-access/standalone#add-an-app) covers the rest of the steps.

## Update Anywhere

Open the **Plugins** tab. When an update is ready, Unraid offers it next to **HexOS Anywhere**. Your sign-in and your apps are kept.

<details>
<summary> HexOS Anywhere in the Plugins list </summary>

![The HexOS Anywhere row in the Plugins list, marked up-to-date](/features/remote-access/standalone/unraid-plugins-list.png){.medium .framed}
</details>

## Remove Anywhere

1. On the Anywhere page, open **Settings** > **Server** and click **Unclaim**. Your license becomes available for another server.
2. On the **Plugins** tab, remove **HexOS Anywhere**.
