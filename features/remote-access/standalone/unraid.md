---
title: Set up HexOS Anywhere on Unraid
description: Add the HexOS Anywhere template to Unraid, install it from the Docker tab, and give your Docker apps their own web addresses
published: false
date: 2026-12-18T00:00:00.000Z
tags: hexos anywhere, remote access, unraid, docker template, docker
editor: markdown
dateCreated: 2026-12-18T00:00:00.000Z
---

# Set up HexOS Anywhere on Unraid

<!--
Before publishing:
- Anywhere is not listed in Community Applications, so this guide saves the template as a user template.
- The install was run on Unraid 7.4.1 from the Docker tab (Add Container > Template: HexOS-Anywhere). The command in step 2 has not been run against its public address, because the store repo is still private. For the test run the template was put in the same folder over SSH.
- "Update Anywhere", "Remove Anywhere" and the custom network row under "Add your apps" have not been run.
- The screenshots show sample values: a server named Tower at 192.168.1.10 and the address yourname.hexos.direct.
-->

HexOS Anywhere installs on Unraid from a Docker template. This guide saves the template on your server, installs Anywhere, and opens its page.

## Before you start

> **Requirement:** You need a HexOS account and an Anywhere license. You can buy a license at [hexos.com/anywhere](https://hexos.com/anywhere).
{.is-success}

- Docker is turned on under **Settings** > **Docker**.

Anywhere is not listed in Community Applications, so you won't find it on the **Apps** tab.

## Install Anywhere

1. Click the terminal icon (`>_`) at the top right of the Unraid web interface.
2. Paste this command and press Enter. It saves the **HexOS-Anywhere** template on your server.

    ```bash
    wget -O /boot/config/plugins/dockerMan/templates-user/my-HexOS-Anywhere.xml https://raw.githubusercontent.com/eshtek/hexos-apps/main/templates/hexos-anywhere.xml
    ```

3. Open the **Docker** tab and click **Add Container**.
4. Open the **Template** list and choose **HexOS-Anywhere** under **User templates**. The template's settings appear.
5. Leave the settings as they are and click **Apply**. Unraid downloads the image and starts the container.
6. Wait for "The command finished successfully!" and click **Done**. The **Docker** tab opens.
7. Click the **HexOS-Anywhere** icon and click **WebUI**. The Anywhere page opens at `http://<your server's address>:43710` and shows **Welcome**.
8. Follow [Set up your server](/features/remote-access/standalone#set-up-your-server) to sign in and choose your license.

<details>
<summary> HexOS-Anywhere template </summary>

![Unraid template for HexOS-Anywhere with Network Type set to Host, the App data path and the Apply button](/features/remote-access/standalone/unraid-template.jpg){.medium .framed}
</details>

<details>
<summary> Finished install </summary>

![Unraid showing The command finished successfully and the Done button](/features/remote-access/standalone/unraid-install-finished.jpg){.medium .framed}
</details>

<details>
<summary> WebUI in the container's menu </summary>

![Docker tab with the HexOS-Anywhere container's menu open and WebUI at the top](/features/remote-access/standalone/unraid-webui-menu.jpg){.medium .framed}
</details>

## The template's settings

| Setting | Default | What it is for |
| --- | --- | --- |
| **Network Type** | `Host` | The container shares the server's network. An app on the same server is then at `127.0.0.1` and its port. |
| **App data** | `/mnt/user/appdata/hexos-anywhere` | Where Anywhere keeps its settings. |
| **Docker socket** | `/var/run/docker.sock` | Lets **Add an app** list the containers on this server. It is read-only. Click **Show more settings** in the template to see it. |

Anywhere opens no ports to the internet, and you don't forward anything on your router.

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

Open the **Docker** tab. When an update is ready, Unraid shows **apply update** next to the container. Your sign-in and your apps are kept.

## Remove Anywhere

1. On the Anywhere page, open **Settings** > **Server** and click **Unclaim**. Your license becomes available for another server.
2. On the **Docker** tab, click the **HexOS-Anywhere** icon and click **Remove**.
