---
title: HexOS Anywhere on other systems
description: Run HexOS Anywhere on a server that doesn't run HexOS, and use its web page to give your apps their own web addresses
published: false
date: 2026-12-22T00:00:00.000Z
tags: hexos anywhere, remote access, docker, unraid, umbrelos, zimaos, terminal, local address, pin code, password, usage
editor: markdown
dateCreated: 2026-12-18T00:00:00.000Z
---

# HexOS Anywhere on other systems

<!--
Before publishing:
- The store repository github.com/eshtek/hexos-apps is public since 2026-12-18, and holds release 0.5.4. The installer, the downloads and the Unraid plugin file are in it. The image is eshtek/anywhere on Docker Hub, public since 2026-12-18.
- Signing in works on production. Checked on 2026-12-22 with a Linux server on release 0.5.3.
- The three screenshots were taken on Anywhere 0.4.1 in dark mode with sample data. The Apps screen has gained a Status column since. Retake all three in light mode, which the style guide asks for.
- The Games section describes the screen. Confirm that game traffic is carried before this goes out.
-->

HexOS Anywhere also runs on a server that doesn't run HexOS. It gives an app on your network its own web address, such as `https://jellyfin.k7pqm4tz.relay.hexos.com`. You can open that address from anywhere. You don't change anything on your router, and your home IP address stays private.

Anywhere installs as one small app. It has a web page where you choose which apps get an address. This guide explains that page. If you prefer a terminal, the `anywhere` command does everything the page does.

[HexOS Anywhere](/features/remote-access) explains how the relay works and what we can and can't see.

## What you need

- A HexOS account.
- An Anywhere license for each server you set up. You can buy one at [hexos.com/anywhere](https://hexos.com/anywhere).
- A server that stays on and can reach the internet. It can be the machine your apps run on, or another machine on the same network.

## Install Anywhere

Choose the guide for your system.

- [umbrelOS](/features/remote-access/standalone/umbrelos)
- [ZimaOS](/features/remote-access/standalone/zimaos)
- [Unraid](/features/remote-access/standalone/unraid)
- [Docker Compose](/features/remote-access/standalone/docker-compose), for any other system that runs Docker
- [The terminal](/features/remote-access/standalone/terminal), for Linux or macOS without Docker

## Set up your server

1. Open the Anywhere page. On most systems its address is `http://<your server's address>:43710`. The guide for your system gives the exact address.
2. Click **Get started**. Your browser goes to the HexOS sign-in page.
3. Sign in with your HexOS account. Your browser returns to the Anywhere page.
4. Under **Choose a license**, select a license marked **Available**. A license marked **In use by** another server can't be selected.
5. Type a **Server name**. Only lowercase letters, numbers, and hyphens are allowed.
6. Click **Continue**. The **Apps** screen opens.

If the page says "You do not have a license for HexOS Anywhere", click **Buy a license**. The store opens in a new tab. After you buy a license, return to the Anywhere page and click **Check again**.

If the page says "You do not have any licenses that can be assigned to this application", every license you own is in use. Each one shows which server uses it. Click **Manage licenses** to open them in your HexOS account.

The next time you open the page, it asks you to sign in. Click **Sign in with HexOS** and use the account that set up the server.

## Find your way around

The sidebar shows your server's name and its connection. **Connected, 100 Mbps** means the server has reached the relay, and your license allows 100 Mbps in each direction.

| Screen | What it does |
| --- | --- |
| **Apps** | Gives a web app its own address. |
| **Games** | Gives a game server an address and ports that players join. |
| **Usage** | Shows how much traffic each app used, and how close you came to your speed limit. |
| **Settings** | Holds your server's name, license, sign-in method, visitor limits and custom domain. |

<details>
<summary> Apps screen </summary>

![Apps screen with eight apps, their Anywhere addresses, local addresses and authentication methods](/features/remote-access/standalone/apps-screen.png){.medium .framed}
</details>

Click your email address at the bottom of the sidebar to change the theme or the language, open your HexOS account, or log out. Logging out only signs this browser out of the page. Your apps keep their addresses.

## Add an app

1. Open **Apps** and click **Add an app**.
2. Under **Choose an app**, select an app from the list and click **Continue**. The list shows the apps Anywhere found on this server.
3. Under **Address setup**, check the **Anywhere address**. This is the first part of the app's web address, such as `jellyfin`. Only lowercase letters, numbers, and hyphens are allowed.
4. Check the **Local address and port number**. Anywhere fills this in for an app it found. See [Local address](#local-address) if you need to type it yourself.
5. Click **Continue**.
6. Under **Authentication method**, choose what a visitor enters before they reach the app (see [Authentication](#authentication)), and click **Continue**.
7. Under **Review**, check the addresses and click **Add an app**.

The app appears on the **Apps** screen. Your server gets one certificate for all its Anywhere addresses, so the first app you add can take a few minutes to open. Its **Status** shows **Starting** until then. On your own domain, each address gets its own certificate.

### If your app isn't in the list

The list shows apps that run in Docker on this server. There are two ways to add any other app.

- **Scan your network.** Click **Scan your network** under the list. Anywhere looks for web pages on other machines on your network and lists them under **On your network**. A scan takes up to a minute. Apps that Anywhere doesn't recognize are hidden at first. Click **Show all apps** to see everything the scan found. The scan leaves out pages on ports 80 and 443, so set those up manually.
- **Set up manually.** Click **Set up manually**, then type the Anywhere address and the local address yourself.

The scan only looks at your own network, and only when you ask. Nothing it finds leaves your server.

### Local address

The local address tells Anywhere where to find the app on your network. It is an IP address and a port number with a colon between them, such as `192.168.1.10:8096`. The port is the number you type after the colon when you open the app at home.

Which address you use depends on where the app runs.

| Where the app runs | Local address to use | Example |
| --- | --- | --- |
| On the same server as Anywhere | `127.0.0.1` and the app's port | `127.0.0.1:8096` |
| On the same server as Anywhere, when Anywhere runs in a container without host networking | The server's address on your network and the app's port | `192.168.1.10:8096` |
| On another machine on your network | That machine's address on your network and the app's port | `192.168.1.25:8096` |

Every install guide here sets Anywhere up so that `127.0.0.1` reaches your server. On Unraid and in the terminal, Anywhere runs on the server itself. On umbrelOS, on ZimaOS and with Docker Compose, Anywhere runs in a container with host networking. Host networking means the container shares the server's own network. Without it, `127.0.0.1` leads back to the Anywhere container, not to your server. The app isn't found then.

Three more things can apply:

- **An app that answers over HTTPS.** You don't have to type `https://`. When you save an app, Anywhere checks whether it answers over HTTP or HTTPS. If the app is off at that moment, save it again once it's running. A self-signed certificate works.
- **An app whose container publishes no port.** Some systems, such as umbrelOS, don't give an app a port on the server. Anywhere lists those apps at their container's own address, such as `172.18.0.4:8096`. Docker can change that address when the container restarts. Anywhere checks every 30 seconds and follows the container to its new address.
- **A server whose address changes.** If you use the server's address on your network, give the server a reserved IP address in your router. Otherwise the app stops answering when the address changes.

To change a local address later, open the app from the **Apps** screen and click **Edit**.

## Manage an app

The **Status** column shows whether your server can reach each app.

| Status | What it means |
| --- | --- |
| **Online** | The app answers at its local address. |
| **Starting** | The app's certificate isn't ready yet. |
| **Not responding** | Nothing answers at the app's local address. |
| **Unknown** | Your server can't tell. Some game servers show this while they work normally. |

Click an app on the **Apps** screen to open its details.

- **Open** opens the app in a new tab. It uses the app's address on your network. An app that only your server can reach opens at its Anywhere address.
- **Copy address** copies the Anywhere address.
- **Edit** changes the Anywhere address, the local address or the authentication method. When you change the Anywhere address, the old address stops working.
- **Remove** takes the address down. The app itself keeps running. Anyone connected through the address loses access.

## Authentication

Authentication is the page a visitor meets before they reach an app. They enter a PIN code or a password, and then the app opens. If the app has a login of its own, it still asks for it.

Each app uses one of four methods.

| Method | What a visitor enters |
| --- | --- |
| **Global setting** | The PIN code or password you set once for the whole server. |
| **Password** | A password only this app uses, with 8 to 128 characters. |
| **PIN code** | A 6-digit PIN code only this app uses. |
| **None** | Nothing. The visitor reaches the app's own login page. |

To set the global PIN code or password, open **Settings** > **Authentication** and click **Set up**. To change it later, click **Edit**. **Global setting** can't be chosen for an app until you have set one.

- **Signed in for 30 days.** A browser that signs in stays signed in on that address for 30 days. Each address is separate.
- **Too many wrong tries.** After five wrong tries from one internet address in 15 minutes, that visitor is turned away for 15 minutes.
- **A PIN code has an extra limit.** After 30 wrong PIN codes in 15 minutes, PIN sign-in is paused for 15 minutes for everyone.
- **A change signs everyone out.** When you change an app's PIN code or password, everyone signed in to that app has to sign in again.

Choose **None** for an app that has a strong login of its own and is used with phone or TV apps that can't show a web page, such as streaming apps. Anywhere still watches the app. After 20 refused requests from one internet address in 15 minutes, that visitor is blocked for 15 minutes.

> **Warning:** An app with **None** is open to anyone on the internet who finds its address. Keep that app up to date.
{.is-warning}

## Add a game server

1. Open **Games** and click **Add a game**.
2. Under **Choose a game server**, select a server Anywhere found and click **Continue**. To look on other machines, click **Scan your network**. To pick the game yourself, click **Set up manually** and select it under **Choose a game**.
3. Under **Address and ports**, check the **Local address**. This is the address of the server or container the game runs on.
4. Under **Ports**, type a **Local port** only where your server uses a different port from the game's usual one. Leave a box empty to use the usual port.
5. Click **Continue**, check the **Review** step, and click **Add a game**.

Click the game on the **Games** screen to see the address players join, such as `minecraft.k7pqm4tz.relay.hexos.com:25565`. **Copy** offers the address and the port separately, for games that ask for them in two boxes. The **Ports** list shows each local port and the Anywhere port players use for it.

<details>
<summary> Game server details </summary>

![Details for a Minecraft Java Edition server, with its Anywhere address, local address and ports](/features/remote-access/standalone/game-details.png){.medium .framed}
</details>

A mod or an admin panel with a web page is an app, not a game server. Add it on the **Apps** screen.

## Check your usage

**Usage** shows the traffic that passed through the relay for the past **24 hours**, **7 days** or **30 days**.

- **Total throughput** is everything your apps sent and received.
- **Peak speed** is the fastest your traffic went, next to your license's limit.
- **Saturation percentage** is the share of the time you used all of your upload or download limit.
- **Busiest app** is the app with the most traffic.

**Usage by app** draws each app's speed over time, with a dashed line at your limit. Switch between **Download** and **Upload** above the chart.

<details>
<summary> Usage screen </summary>

![Usage screen with total throughput, peak speed, saturation percentage, busiest app and a chart of each app's speed](/features/remote-access/standalone/usage-screen.png){.medium .framed}
</details>

When your traffic spends a lot of the week at the limit, the screen shows "You frequently hit the limits of your speed tier". Click **Upgrade speed** to see faster licenses, or close the notice. A closed notice stays away for 30 days.

## Settings

### Server

**Settings** > **Server** shows your server's name, its base address, its connection and the Anywhere version.

- **Rename** changes the server's name.
- **Unclaim** signs the server out of your HexOS account. Type the server's name to confirm. The Anywhere addresses for your apps stop working, and your license becomes available for another server. Your apps themselves aren't touched.

### Update Anywhere

When a newer version is out, it shows on the server card in the sidebar and under **Settings** > **Server**. Click **Update**, then click **Update** again to confirm. Your app addresses stop working for up to a minute, and the page reloads when the new version is running.

Anywhere checks GitHub for a new version when you open the page, at most once every 6 hours. On Unraid, update from the **Plugins** tab instead.

If a new version doesn't come back online within five minutes, Anywhere goes back to the version you had. This works for updates from version 1.0.0 on.

### License

**Settings** > **License** shows whether your license is active and its speed. When a license is **Paused**, the page says why, and your Anywhere addresses don't work until that is fixed. **Manage** opens your licenses in your HexOS account. **Upgrade** opens the store with the next faster speed. It isn't shown on the fastest speed, or on a license that has no plan to change.

### Limit where visitors come from

**Settings** has two ways to keep visitors out. Both apply to every address on the server.

- **Geo-restrictions.** Choose the regions you and your people connect from. Everyone else is turned away, and that includes you when you travel somewhere else.
- **Blocked IP addresses.** Type an address, or a range such as `198.51.100.0/24`, to block it.

[Limit where visitors come from](/features/remote-access#limit-where-visitors-come-from) explains both, and what a blocked visitor sees.

### Custom domain

If you own a domain, your apps can use it: Jellyfin answers at `jellyfin.example.com` instead of its relay address. Open **Settings** > **Custom domain**, type your domain, and add the DNS record the page shows.

[Use your own domain with HexOS Anywhere](/features/remote-access/custom-domain) lists the records and what to watch for at common DNS providers.

## When something needs attention

- **The sidebar says Connecting.** The server hasn't reached the relay. Check that the server can reach the internet. The page keeps trying.
- **An app shows Not responding, or its address shows a connection error.** Open the app at its local address from a device at home. If it doesn't open there, the app is stopped or its local address is wrong. See [Local address](#local-address).
- **A new address shows a certificate error.** Your server is still getting its certificate. Wait a few minutes and reload.
- **The page says HexOS is taking too long to answer.** HexOS is busy. Wait a few minutes. Check whether your change was saved before you try again.
- **Your apps open at home but not from somewhere else.** Check **Geo-restrictions** first. A mobile network or a VPN can make you appear to be in another country.
