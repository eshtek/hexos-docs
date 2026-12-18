---
title: Set up HexOS Anywhere on Unraid
description: Install HexOS Anywhere from Community Applications on Unraid, and give your Docker apps their own web addresses
published: false
date: 2026-12-18T00:00:00.000Z
tags: hexos anywhere, remote access, unraid, community applications, docker
editor: markdown
dateCreated: 2026-12-18T00:00:00.000Z
---

# Set up HexOS Anywhere on Unraid

<!--
Before publishing:
- Nothing on this page has been run. It is written from the template in stores/repo/templates/hexos-anywhere.xml. Install it on an Unraid server and correct every step.
- The template has to be accepted into Community Applications before step 2 finds it. That needs the public store repo, the public image and a license file in the repo.
- Add screenshots of the template and the container's menu.
-->

HexOS Anywhere installs on Unraid from Community Applications. This guide installs it and opens its page.

## Before you start

> **Requirement:** You need a HexOS account and an Anywhere license. You can buy a license at [hexos.com/anywhere](https://hexos.com/anywhere).
{.is-success}

- The Community Applications plugin is installed. It adds the **Apps** tab.
- Docker is turned on under **Settings** > **Docker**.

## Install Anywhere

1. Open the **Apps** tab.
2. Search for `HexOS Anywhere` and click **Install** on its card. The template opens.
3. Leave the settings as they are and click **Apply**. Unraid downloads the image and starts the container.
4. Open the **Docker** tab, click the **HexOS-Anywhere** icon and click **WebUI**. The Anywhere page opens at `http://<your server's address>:43710` and shows **Welcome**.
5. Follow [Set up your server](/features/remote-access/standalone#set-up-your-server) to sign in and choose your license.

## The template's settings

| Setting | Default | What it is for |
| --- | --- | --- |
| **Network Type** | `host` | The container shares the server's network. An app on the same server is then at `127.0.0.1` and its port. |
| **App data** | `/mnt/user/appdata/hexos-anywhere` | Where Anywhere keeps its settings. |
| **Docker socket** | `/var/run/docker.sock` | Lets **Add an app** list the containers on this server. It is read-only, and it is under the template's advanced settings. |

Anywhere opens no ports to the internet, and you don't forward anything on your router.

## Add your apps

Open **Apps** on the Anywhere page and click **Add an app**. The list shows your Docker containers that have a web page.

How Anywhere reaches a container depends on the container's **Network Type** in Unraid.

| The app's network type | Local address to use | Example |
| --- | --- | --- |
| `bridge` or `host` | `127.0.0.1` and the port Unraid shows for the app | `127.0.0.1:8096` |
| A custom network with its own IP address, such as `br0` | The app's own IP address and its port | `192.168.1.50:8096` |

An app on a custom network can only be reached when **Host access to custom networks** is turned on under **Settings** > **Docker**.

[Local address](/features/remote-access/standalone#local-address) explains these addresses, and [Add an app](/features/remote-access/standalone#add-an-app) covers the rest of the steps.

## Update Anywhere

Open the **Docker** tab. When an update is ready, Unraid shows **apply update** next to the container. Your sign-in and your apps are kept.

## Remove Anywhere

1. On the Anywhere page, open **Settings** > **Server** and click **Unclaim**. Your license becomes available for another server.
2. On the **Docker** tab, click the **HexOS-Anywhere** icon and click **Remove**.
