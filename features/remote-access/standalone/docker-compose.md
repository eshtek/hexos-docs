---
title: Set up HexOS Anywhere with Docker Compose
description: Run HexOS Anywhere as a container on any system with Docker, and open its web page to give your apps their own web addresses
published: false
date: 2026-12-22T00:00:00.000Z
tags: hexos anywhere, remote access, docker, docker compose, container, host networking
editor: markdown
dateCreated: 2026-12-18T00:00:00.000Z
---

# Set up HexOS Anywhere with Docker Compose

<!--
Before publishing:
- The compose file was run as written against the public image, version 0.5.4, on Docker for Mac (ARM64) on 2026-12-22. The container started and reported that it was ready for setup.
- The lab container ran with host networking. The bridge networking section is written from the program's settings and has not been run.
-->

HexOS Anywhere runs as one container on any system with Docker. This guide starts it with Docker Compose and opens its web page.

If your system has its own guide, use that instead: [umbrelOS](/features/remote-access/standalone/umbrelos), [ZimaOS](/features/remote-access/standalone/zimaos) or [Unraid](/features/remote-access/standalone/unraid).

## Before you start

> **Requirement:** You need a HexOS account and an Anywhere license. You can buy a license at [hexos.com/anywhere](https://hexos.com/anywhere).
{.is-success}

- Docker and Docker Compose are installed on the server.
- The server stays on and can reach the internet. You don't open any ports on your router.

## Start the container

1. On your server, create a folder named `anywhere`.
2. In that folder, create a file named `compose.yaml` with this content. The example is complete.

```yaml
services:
  anywhere:
    image: eshtek/anywhere:latest
    container_name: anywhere
    restart: unless-stopped
    network_mode: host
    volumes:
      - anywhere:/data
      - /var/run/docker.sock:/var/run/docker.sock:ro
volumes:
  anywhere:
```

3. In the same folder, run:

```
docker compose up -d
```

4. Open `http://<your server's address>:43710` in a browser. The Anywhere page shows **Welcome**.
5. Follow [Set up your server](/features/remote-access/standalone#set-up-your-server) to sign in and choose your license.

## What each line is for

| Line | Why it is there |
| --- | --- |
| `network_mode: host` | The container shares the server's network. An app on the same server is then at `127.0.0.1` and its port, and **Scan your network** can see your network. |
| `anywhere:/data` | Keeps your sign-in and your apps when the container is replaced. |
| `/var/run/docker.sock` | Lets **Add an app** list the containers on this server. It is read-only. You can remove this line, and then you add each app by its address. |

Anywhere opens no ports to the internet. Port 43710 is the web page, on your own network.

## Settings

Add a setting under `environment:` in `compose.yaml`.

| Setting | What it does |
| --- | --- |
| `ANYWHERE_UI_ADDR` | The port the web page uses. The default is `:43710`. |
| `ANYWHERE_NAME` | The server name the page suggests during setup. The default is the server's host name. |
| `ANYWHERE_HOST_ADDR` | The server's address on your network. Set it only when the container doesn't use host networking. |
| `ANYWHERE_URL` | The web page's own address, when you open it through your reverse proxy or tunnel. |

This fragment moves the web page to port 8088. Add it to the `anywhere` service.

```yaml
    environment:
      ANYWHERE_UI_ADDR: ":8088"
```

## Open the page at your own address

If your reverse proxy or tunnel already leads an address to the Anywhere page, you can sign in there too.

1. Open the page at its local address, such as `http://192.168.1.10:43710`, and finish the setup.
2. Add your address to the `anywhere` service. It has to start with `https://`.

```yaml
    environment:
      ANYWHERE_URL: "https://anywhere.example.com"
```

3. Run `docker compose up -d` again.

This needs Anywhere 1.0.0 or later.

## Without host networking

Host networking is the setup we test. If your system can't use it, replace the `network_mode: host` line with a published port and tell the container the server's address. This fragment replaces that line in the `anywhere` service. Change `192.168.1.10` to your server's address on your network.

```yaml
    ports:
      - "43710:43710"
    environment:
      ANYWHERE_HOST_ADDR: "192.168.1.10"
```

Without host networking, `127.0.0.1` leads to the Anywhere container itself. Use the server's address on your network as each app's local address. See [Local address](/features/remote-access/standalone#local-address).

## If Docker can't pull the image

The image is `eshtek/anywhere` on Docker Hub, and you don't need an account to pull it. An earlier version of this guide used an address that starts with `ghcr.io`. If your `compose.yaml` still has it, change that line to `image: eshtek/anywhere:latest` and run `docker compose up -d` again.

## Update Anywhere

You can update from the Anywhere page. See [Update Anywhere](/features/remote-access/standalone#update-anywhere). A container updated that way goes back to its image's version when Docker creates it again, so pull the new image as well.

In the folder with `compose.yaml`, run:

```
docker compose pull
docker compose up -d
```

Your addresses can stop answering for up to a minute while the container restarts and reconnects. Your sign-in and your apps are kept.

## Use the command in the container

The container includes the `anywhere` command. It works on the same server as the page.

```
docker exec -it anywhere anywhere status
docker exec -it anywhere anywhere list
```

[Set up HexOS Anywhere in the terminal](/features/remote-access/standalone/terminal#commands) lists the commands.

## Remove Anywhere

1. On the Anywhere page, open **Settings** > **Server** and click **Unclaim**. Your license becomes available for another server.
2. In the folder with `compose.yaml`, run `docker compose down`. To delete the saved settings too, run `docker compose down -v`.
