---
title: HexOS Anywhere
description: Reach your apps from anywhere at their own web addresses, with no router changes and your home IP address kept private
published: true
date: 2026-10-28T00:00:00.000Z
tags: hexos anywhere, remote access, relay, sign-in, password, pin code, devices, geo-restrictions, custom domain
editor: markdown
dateCreated: 2026-10-28T00:00:00.000Z
---

# HexOS Anywhere

HexOS Anywhere gives an app on your server its own web address, such as `https://jellyfin.k7pqm4tz.relay.hexos.com`. You can open it from anywhere: a phone on mobile data, a laptop at work, or a friend's TV. You don't change anything on your router, and your home IP address stays private.

You choose which apps get an address. Every other app, and the rest of your server, stays reachable only at home.

> **Info:** This guide is for a server that runs HexOS. For Unraid, umbrelOS, ZimaOS or any other system, see [HexOS Anywhere on other systems](/features/remote-access/standalone).
{.is-info}

## How it works

1. A visitor away from home opens your app's address. The visit goes through our relay.
2. The relay passes the visit on to your server over a private, encrypted link. It doesn't decrypt anything: the connection stays encrypted from the visitor's browser all the way to your server.
3. Your server holds the certificate for the address. It shows the sign-in page and decides who gets in.
4. A visitor who gets in reaches the app's own web page, just as they would at home.

Because the relay never decrypts the connection, we can't see the pages, passwords or files that pass through it. The relay does see which address was visited, the visitor's internet address, when, and how much data moved. Visitors see the relay's internet address, never yours.

## Get HexOS Anywhere

HexOS Anywhere is an add-on for HexOS Lifetime, at $29 a year for each server you add it to. Every HexOS plan includes it.

- **You already own Lifetime.** Add HexOS Anywhere to a server from your account on [hexos.com](https://hexos.com).
- **You're buying Lifetime.** Checkout offers HexOS Anywhere for each server the license covers. You can leave it off and add it later from your account.

HexOS Anywhere renews every year. If you cancel, it stops renewing and keeps working until the end of the year you paid for.

On a server without it, the app's **Anywhere** tab and **Settings** > **Anywhere** still open, with "HexOS Anywhere needs a license to use" at the top. The notice offers a way to add it to that server.

<details>
<summary> Anywhere needs a license </summary>

![anywhere-tab-license-notice.png](/features/remote-access/anywhere-tab-license-notice.png){.medium .framed}
</details>


If HexOS Anywhere ends on a server, for example when a payment is past due, its addresses are paused. Each one shows **Paused**, and visitors can't reach it. Nothing is deleted: your addresses, your sign-in, your devices and your rules stay as they are. Once the server has HexOS Anywhere again, the same addresses start working again. While an address is paused, you can still turn it off or remove your domain.

## Turn on HexOS Anywhere for an app

If you've just verified your own domain, **Choose an app** on the **Custom domain** tab takes you directly to the selected app's **Anywhere** tab. Sharing starts when you turn on the switch.

1. Open the app from your dashboard or the **Apps** screen, and click its **Anywhere** tab.
2. Turn on the **Anywhere** switch.

<details>
<summary> Anywhere tab with the switch off </summary>

![anywhere-tab-switch-off.png](/features/remote-access/anywhere-tab-switch-off.png){.medium .framed}
</details>

3. The first time you turn on an app, the Command Deck asks you to **Choose how visitors sign in**. Pick **Password** or **PIN code**, type it, and click **Save** (see [Sign-in](#sign-in)).

<details>
<summary> Choose how visitors sign in </summary>

![sign-in-method-dialog.png](/features/remote-access/sign-in-method-dialog.png){.medium .framed}
</details>


**Connecting** means HexOS is setting up the address. **On** means sharing is enabled. If the server is still waiting for its domain certificate, you'll see a note beside the switch.

<details>
<summary> Sharing is on while the server waits for its certificate </summary>

![Certificate message beside the Anywhere switch](/features/remote-access/anywhere-certificate-wait.png){.medium .framed}
</details>

A new address can take a few minutes or several hours to open securely. If your browser shows a security warning, leave the switch on and try again later. If the warning persists the next day, see [An address that never finishes connecting](#an-address-that-never-finishes-connecting).

There is no Apply button in this tab. Each switch saves on its own a moment after you flip it.

Click the address to open it, or click the copy button next to it (**Copy address**) to share it.

<details>
<summary> An app's address with the badge On </summary>

![anywhere-tab-turned-on.png](/features/remote-access/anywhere-tab-turned-on.png){.medium .framed}
</details>


> **Tip:** Away from home, **Launch** opens the app's HexOS Anywhere address or offers **Turn on and open** if you haven't set one up. Apps that only work on your home network always open their local address. Connect to your home network to use them.
{.is-tip}

### Your address

Until you add a domain of your own, an address has three parts: the name of the app, a short label we pick for your server, and `relay.hexos.com`. Every app on the server shares the same label. **Settings** > **Anywhere** > **Overview** shows your server's part under **Remote access URL**, and lists every app you share under **Apps**.

<details>
<summary> Anywhere overview </summary>

![settings-overview.png](/features/remote-access/settings-overview.png){.medium .framed}
</details>


With your own domain, the address is the app's name followed by your domain, such as `jellyfin.example.com`. See [Use your own domain](#use-your-own-domain).

### Apps with more than one web page

Some apps have more than one web page. Scrutiny, for example, also has an InfluxDB page. The **Anywhere** tab of such an app has one section for each page, titled with its name, such as **Anywhere: InfluxDB**. Each page gets its own switch and its own address (`scrutiny` and `scrutiny-influxdb`), so you can share one without the other.

### If an app has no Anywhere tab

An app has an **Anywhere** tab only when it has a web page that TrueNAS lists for it. The tab doesn't appear for:

- **Apps that only work at home**, such as Ollama.
- **Apps with no web page listed.** You can spot these: the app's **Launch** button stays grayed out even while the app is running.

An app with no web page listed usually has **Host Network** turned on in TrueNAS. With that setting on, TrueNAS doesn't list the app's web page, so HexOS has no page to give an address to. HexOS installs most apps, Plex and Jellyfin among them, with **Host Network** off.

> **Warning:** AdGuard Home, Kodi, Pi-hole and Scrypted need **Host Network**, and HexOS installs them with it on. Leave it on for these apps. Turning it off for AdGuard Home or Pi-hole can stop the internet working for every device in your home.
{.is-warning}

A custom app that you added with your own Compose file needs a list of its web pages. Add a top-level `x-portals` section to the file, with the port that the app publishes on your server:

```yaml
x-portals:
  - name: Web UI
    scheme: http
    host: 0.0.0.0
    port: 8096
    path: /
```

Change `8096` to your app's published port. A published port alone does not tell TrueNAS which page is the web page.

To turn **Host Network** off for an app:

1. In the Command Deck, open **Settings** > **TrueNAS** and click the **TrueNAS** button. Sign in with the username `truenas_admin` and your server password.

<details>
<summary> TrueNAS button in Settings </summary>

![settings-truenas-button.png](/features/remote-access/settings-truenas-button.png){.medium .framed}
</details>

2. In the TrueNAS menu on the left, click **Apps**.

<details>
<summary> Apps in the TrueNAS menu </summary>

![truenas-apps-menu.png](/features/remote-access/truenas-apps-menu.png){.medium .framed}
</details>

3. Click the app in the list, then click **Edit**.

<details>
<summary> Edit button for the app </summary>

![truenas-app-edit-button.png](/features/remote-access/truenas-app-edit-button.png){.medium .framed}
</details>

4. Scroll down to **Network Configuration** and untick **Host Network**.

<details>
<summary> Host Network checkbox </summary>

![truenas-host-network-on.png](/features/remote-access/truenas-host-network-on.png){.medium .framed}
</details>

5. A port section for the app's web page appears, such as **WebUI Port** for Plex. Make sure **Port Bind Mode** is set to **Publish port on the host for external access**. Leave the port number as it is (32400 for Plex).

<details>
<summary> WebUI Port section </summary>

![truenas-webui-port.png](/features/remote-access/truenas-webui-port.png){.medium .framed}
</details>

6. Scroll to the bottom and click **Update**. The app restarts, which takes a minute or two. Its data and settings stay as they are.

<details>
<summary> Update button </summary>

![truenas-update-button.png](/features/remote-access/truenas-update-button.png){.medium .framed}
</details>

7. Back in the Command Deck, reload the page and open the app. Its **Launch** button works again, and its **Anywhere** tab is there.

### Change an address

If the app already has several addresses, the **Anywhere** tab shows a section for each one. Find the address you want to change. Click **Edit address** next to it, type a new name, and click **Save**. Use lowercase letters, numbers and hyphens. Press Escape to keep the old name.

<details>
<summary> Editing an address </summary>

![edit-address-field.png](/features/remote-access/edit-address-field.png){.medium .framed}
</details>


The old address stops working at once, and it doesn't send visitors on to the new one. Update your bookmarks and the address in any TV or phone app. Browsers have to sign in again on the new address. Devices you approved keep their approval.

Each name can be used once across all the servers on your account. If another app already uses it, the Command Deck says which one, for example "Jellyfin on old-nas uses this address. Pick another."

### Turn it off

Turn off the **Anywhere** switch. The address stops working at once. If you turn it on again later, the app gets the same address back, with the same sign-in setting.

Uninstalling an app turns its address off too. If you install the app again and turn it on, it gets its old address back.

## Sign-in

With **Require sign-in** on, a visitor opening the address through the relay sees the Anywhere sign-in page if their browser hasn't already signed in. They enter your server's password or PIN code, and then they reach the app. If the app has a login of its own, it still asks for it.

- **One password or PIN code for the whole server.** Every app with sign-in on asks for the same one. A password has at least 8 characters. A PIN code has exactly 6 digits.
- **Signed in for 30 days.** A browser that signs in stays signed in on that address for 30 days. Each address is separate: signing in to Jellyfin doesn't sign you in to Immich.
- **Too many wrong tries.** After five wrong tries from one internet address in 15 minutes, we turn that visitor away from every app on your server for 15 minutes. They see "Too many attempts. Try again in 15 minutes."
- **A PIN code has an extra limit.** After 30 wrong PIN codes from any addresses in 15 minutes, we pause PIN sign-in for 15 minutes. Browsers already signed in and devices you approved keep working.
- **A change signs everyone out.** TV and phone apps that got in because someone signed in (listed as **Signed in**) have to get in again too. Devices you approved yourself stay approved.

To change it, open **Settings** > **Anywhere** > **Security**. Under **Sign-in**, click **Change**. You can switch between a password and a PIN code there. We keep only a scrambled form of it, so the Command Deck can never show it to you. If you forget it, set a new one.

<details>
<summary> Anywhere security settings </summary>

![settings-security.png](/features/remote-access/settings-security.png){.medium .framed}
</details>


### Turning sign-in off

With **Require sign-in** off, anyone who has the address reaches the app's own login page. **Settings** > **Anywhere** marks these apps **No sign-in**.

We still watch an app without sign-in: if the app turns one visitor away ten times in 10 minutes, we block that visitor for 30 minutes.

When you turn sign-in back on, the Command Deck asks you to confirm, because TV and phone apps will be turned away until you approve each one.

> **Warning:** An app without sign-in is open to anyone on the internet who finds its address. Turn sign-in off only for an app with a strong login of its own, and keep that app up to date.
{.is-warning}

## TV and phone apps

Apps on a TV or a phone, such as the Plex and Jellyfin apps, can't show a sign-in page. Neither can the Plex app for Windows, Mac and Linux. The first time one connects to an address with sign-in on, we turn it away, and it waits for you to approve it.

1. You get a notification, such as "A device is waiting to use Jellyfin". Click **Review devices**.

<details>
<summary> Device waiting notification </summary>

![device-waiting-notification.png](/features/remote-access/device-waiting-notification.png){.medium .framed}
</details>

2. The app's **Anywhere** tab lists the device under **Waiting for approval**, with the app and device it says it is, and the address it came from.
3. Click **Approve**.

<details>
<summary> A device waiting for approval </summary>

![anywhere-tab-device-waiting.png](/features/remote-access/anywhere-tab-device-waiting.png){.medium .framed}
</details>


Approve only a device you just tried to connect. If you don't recognize one, click **Ban**. A device you leave waiting is dropped after 7 days.

If the request says **Applies to this app session**, approve the phone you just signed in on. It can then use Wi-Fi or cellular. A second phone needs its own approval, even if it uses the same account. If the phones look alike, finish connecting the first before signing in on the second.

After you approve a phone, ask the person to close and reopen the app. Some apps, such as Immich for Android, finish setting up only when they start again.

<details>
<summary> Two Immich sessions in the Anywhere tab </summary>

![An Immich phone waiting for approval above another approved phone](/features/remote-access/anywhere-session-approval.png){.medium .framed}
</details>

If the row says **Applies to all devices using this app login**, approval covers every client using that credential. Removing that approval affects those clients together.

If a row says **Open the app again to request approval for its current sign-in**, HexOS can't tell which sign-in the request belongs to, so you can't approve it. Ask the person to close and reopen the app, then approve the new sign-in that shows up under **Waiting for approval**.

If the request shows none of these lines, two phones of the same model, with the same app, on the same Wi-Fi look alike to HexOS. After you approve one, the other may connect for up to a day while it is still listed under **Waiting for approval**. Approve it too, so it keeps working away from home and after that day.

Once approved, the device works from any network. An approval covers one app: a TV you approved for Jellyfin still needs approval for Plex.

If you use Moonfin with Remux from the TrueNAS app catalog, leave **Require sign-in** on. Enter the full Remux Anywhere address in Moonfin and try to sign in. In the Command Deck, open the **Anywhere** tab for Remux and approve the device you just used. Then try signing in to Moonfin again with your Remux username and password.

Some apps show the Anywhere sign-in page inside the app. If Anywhere recognizes the device and grants it access through that sign-in, its entry says **Signed in**.

With sign-in off, TV and phone apps go straight to the app and need no approval.

> **Info:** A device can wait for approval only when its app tells us which device it is. The Jellyfin TV apps and Swiftfin, the Emby and Plex apps, the Immich phone apps, and the Bitwarden phone apps with Vaultwarden do. Many other apps' clients send nothing we can tell apart from a stranger, so they are turned away and never show up under **Waiting for approval**. See [Apps that never wait for approval](#apps-that-never-wait-for-approval).
{.is-info}

### Apps that never wait for approval

Some phone and computer apps can't wait for approval. We turn them away, and they never show up under **Waiting for approval**, so there is nothing to approve. Some examples:

- Apps for Navidrome, such as Narjo, Substreamer and other Subsonic apps
- Apps for Kavita and Paperless-ngx made by other developers
- The Audiobookshelf app for Android. The Audiobookshelf website works in the browser on your phone with **Require sign-in** on
- The Nextcloud apps (see [A Nextcloud phone app can't connect away from home](#a-nextcloud-phone-app-cant-connect-away-from-home))
- The Bitwarden desktop app and the Bitwarden browser extension (read [Bitwarden on a computer](#bitwarden-on-a-computer) before you turn off sign-in for Vaultwarden)

To use one of these apps away from home, turn off **Require sign-in** for the app it connects to:

If you've just verified your own domain, **Choose an app** on the **Custom domain** tab takes you directly to the selected app's **Anywhere** tab. Sharing starts when you turn on the switch.

1. Open the app from your dashboard, such as Navidrome, and click its **Anywhere** tab.
2. Turn off **Require sign-in**.

<details>
<summary> Require sign-in switch </summary>

![anywhere-tab-turned-on.png](/features/remote-access/anywhere-tab-turned-on.png){.medium .framed}
</details>

3. In the app on your phone or computer, connect with the HexOS Anywhere address. Copy it with the copy button next to the address in the **Anywhere** tab.

The app still asks for its own username and password, so use a strong password for every user. Read the warning in [Turning sign-in off](#turning-sign-in-off) before you do this.

### The Jellyfin app on an Android phone

The Jellyfin app for Android phones can't show our sign-in page, and it never shows up under **Waiting for approval**. With **Require sign-in** on, it can't connect.

To use it away from home, turn off **Require sign-in** for Jellyfin:

1. Open Jellyfin from your dashboard and click its **Anywhere** tab.
2. Turn off **Require sign-in**.

<details>
<summary> Require sign-in switch </summary>

![anywhere-tab-turned-on.png](/features/remote-access/anywhere-tab-turned-on.png){.medium .framed}
</details>

3. In the Jellyfin app on your phone, connect to Jellyfin's HexOS Anywhere address, such as `https://jellyfin.k7pqm4tz.relay.hexos.com`.

Jellyfin still asks for its own username and password, so use a strong password for every Jellyfin user. Read the warning in [Turning sign-in off](#turning-sign-in-off) before you do this.

### Bitwarden on a computer

The Bitwarden apps for Android and iOS wait for approval like other devices. The Bitwarden desktop app and the Bitwarden browser extension can't. They never show up under **Waiting for approval**. With **Require sign-in** on, the desktop app can't connect to Vaultwarden's HexOS Anywhere address.

The browser extension can connect only while the browser it is installed in is signed in to Vaultwarden's HexOS Anywhere address. When that sign-in ends, the extension can't connect until you sign in again in the browser. Some browsers keep an extension apart from the sign-ins of the pages you open, and there the extension can't connect at all.

On a computer away from home, you have two choices:

- Keep **Require sign-in** on. Open Vaultwarden's HexOS Anywhere address in your browser, sign in, and use the Vaultwarden web vault there.
- Turn off **Require sign-in** for Vaultwarden if you need the Bitwarden desktop app. Open Vaultwarden from your dashboard, click its **Anywhere** tab, and turn off **Require sign-in**. Then enter Vaultwarden's HexOS Anywhere address as the server address in the desktop app.

> **Warning:** With **Require sign-in** off, anyone who knows the address can reach Vaultwarden. Unless new account sign-ups are turned off in Vaultwarden, a stranger can create an account on your server. Turn off new sign-ups first. Give every Vaultwarden user a strong master password and turn on two-step login. Read [Turning sign-in off](#turning-sign-in-off) before you do this.
{.is-warning}

### Manage your devices

**Settings** > **Anywhere** > **Devices** shows the access requests, approvals and bans saved for this server. **Waiting for approval** comes first. Below it, each app has its own list of devices that have access or are banned. An app's **Anywhere** tab shows the entries for that app's selected web address.

<details>
<summary> A waiting phone and approvals grouped by app </summary>

![A phone waiting for Immich approval above the saved approvals for Immich and Plex](/features/remote-access/settings-devices.png){.medium .framed}
</details>


A saved approval can still appear after the app disconnects. For current sessions, check the app's own activity or sessions screen, if it has one. For example, the Plex Dashboard shows current streams under **Now Playing**. [Plex Dashboard guide](https://support.plex.tv/articles/200871837-status-and-dashboard/)

**Why can a phone connect without appearing here?** On cellular, a browser can sign in with your Anywhere password or PIN code and open the app. The browser keeps a cookie for that address. That sign-in alone doesn't add a row. The Plex app on the same phone can ask for approval separately. The phone can appear again for another app. Some apps, such as Immich, can also ask again after a fresh sign-in on that phone.

When **Require sign-in** is off, a visit doesn't create an approval request. At home, a direct connection can skip Anywhere sign-in and leave the list unchanged. An app that still requires approval at home can appear here. Devices on home Wi-Fi that connect through the relay follow the same rules as visitors away from home. See [TV and phone apps](#tv-and-phone-apps) for clients that can ask for approval.

**Can I sign out one browser here?** The Devices list has no control for ending one browser's Anywhere session. Changing the server's Anywhere password or PIN code ends all Anywhere browser sessions on that server. It also ends access granted through **Signed in**. Approvals you granted yourself stay in place. **Remove** or **Ban** lets you withdraw a listed approval separately. See [Sign-in](#sign-in).

- **Remove** takes away the selected app approval. A supported app can ask for access again.
- **Ban** turns a device away for good. It isn't told it's banned, and it doesn't show up as waiting again.
- **Unban** lets a banned device ask to connect again.

Remove and Ban are in the menu next to a device you let in.

## Limit where visitors come from

**Settings** > **Anywhere** > **Security** has two more ways to keep visitors out. Both apply to every address on the server, and to your Command Deck address. The relay checks them before a visitor reaches your server.

On a server that doesn't run HexOS, they are **Settings** > **Geo-restrictions** and **Settings** > **Blocked IP addresses** on the Anywhere page.

- **Geo-restrictions.** Click **Select regions**, choose the regions you and your people connect from, and click **Apply**. From then on, only those regions can reach your apps. Everyone else is turned away, and that includes you when you travel somewhere else. To take a region off the list, click the X on its chip. With no regions listed, every region can connect. You can list up to 50.

<details>
<summary> Select regions </summary>

![select-regions-picker.png](/features/remote-access/select-regions-picker.png){.medium .framed}
</details>

- **Blocked IP addresses.** Type an address, or a range such as `198.51.100.0/24`, and click **Block**. To unblock one, click the X next to it. You can block up to 200.

Regions follow where the relay thinks a visitor's internet address is. A visitor using a VPN can appear to be somewhere else.

A change stops new connections. A device that is already connected stays connected until it reconnects. A listed app device can be banned in the **Devices** tab. For a browser without an entry, see [Manage your devices](#manage-your-devices).

### What a blocked visitor sees

The relay turns a visitor away before any page loads, so it can't show a message. The browser shows a connection error instead, such as `ERR_SSL_PROTOCOL_ERROR`. A phone app usually says it can't connect. Nothing is wrong with your server when this happens.

When your apps open from home but not from somewhere else, check your Geo-restrictions first. A mobile network or a VPN can make a visitor appear to be in another country, and that includes you.

### When HexOS tells you a region was blocked

When Geo-restrictions turn visitors away, HexOS tells you. The alert shows in the app's **Anywhere** tab, in **Settings** > **Anywhere**, and in the notifications under **Needs attention**. It names the app and the country, for example "Geo-restrictions blocked at least 12 connections to Immich from United States."

Open the notification bell and click **Notifications**. Under **Needs attention**, click **View** on the alert for your app.

<details>
<summary> View a blocked region alert in Notifications </summary>

![View link on a blocked region alert](/features/remote-access/blocked-region-notification.png){.medium .framed}
</details>

**View** opens the installed app's **Anywhere** tab. If HexOS is still loading the app list or the app is no longer installed, **View** opens **Settings** > **Anywhere** > **Overview**, where you can review the same alert. Opening the alert leaves your country restrictions in place.

<details>
<summary> Blocked region alerts in Anywhere Overview </summary>

![geo-alert-overview.png](/features/remote-access/geo-alert-overview.png){.medium .framed}
</details>

The count is a lower bound. The relay records a burst of attempts as one, so the real number can be higher.

- To let that country in, click **Allow** with the country's name, then click it again in the dialog to confirm. HexOS adds only that country to your list. Your other regions and blocked IP addresses stay as they are.

<details>
<summary> Allow a country </summary>

![geo-allow-confirm.png](/features/remote-access/geo-allow-confirm.png){.medium .framed}
</details>

- To keep your regions as they are, click **Keep my settings**, then **Dismiss alert**. The alert goes away until visitors from that country are turned away again after you next change your regions.

<details>
<summary> Keep your settings </summary>

![geo-keep-confirm.png](/features/remote-access/geo-keep-confirm.png){.medium .framed}
</details>

When the relay can't tell which country a visitor came from, the alert says so. It offers **Review regions** instead of **Allow**, which opens the **Security** tab. When your list already has 50 regions, remove one before you can add another.

Each address with Geo-restrictions also shows **Only reachable from:** and the regions on your list, so you can see the limit where you use the address.

> **Tip:** Before you save a list that leaves out the country you're connecting from, the **Security** tab warns you that it would block you. Click **Include** with your country's name to add it, or **Save anyway**.
{.is-tip}

> **Help:** If your own Command Deck address is blocked, open [deck.hexos.com](https://deck.hexos.com) and change your regions there. When Remote Management is off, use the local Command Deck at home.
{.is-troubleshooting}

## Use your own domain

If you own a domain, your apps can use it: Jellyfin answers at `jellyfin.example.com` instead of its relay address.

1. Open **Settings** > **Anywhere** > **Custom domain**.
2. Type your domain and click **Continue**.

<details>
<summary> Custom domain tab </summary>

![custom-domain-empty.png](/features/remote-access/custom-domain-empty.png){.medium .framed}
</details>

3. Add the DNS record the Command Deck shows at your DNS provider, then click **Re-check** until the badge reads **Verified**.

<details>
<summary> The DNS record to add </summary>

![custom-domain-dns-record-pending.png](/features/remote-access/custom-domain-dns-record-pending.png){.medium .framed}
</details>


Once your domain is verified, each app you share answers only at its address on your domain, and its relay address stops working. Update your bookmarks and the addresses in TV and phone apps. If you remove the domain later, your apps go back to their relay addresses.

<details>
<summary> An app's address on your own domain </summary>

![anywhere-tab-own-domain.png](/features/remote-access/anywhere-tab-own-domain.png){.medium .framed}
</details>


The records, and what to watch for at common DNS providers, are in [Use your own domain with HexOS Anywhere](/features/remote-access/custom-domain).

## Open your Command Deck from anywhere

With your domain verified, you can give your server's Command Deck an address on it too, such as `deck.example.com`. Under **Command Deck** in the **Custom domain** tab, type a name and click **Apply**. It needs no extra DNS record (unless your provider doesn't accept `*`), and you sign in there with your HexOS account as usual. See [Command Deck](/features/remote-access/custom-domain#command-deck) for the details.

If you run your own reverse proxy, you can serve the Command Deck from it instead, without HexOS Anywhere. See [Open the Command Deck through your own reverse proxy](/features/remote-access/own-reverse-proxy).

<details>
<summary> Command Deck address field </summary>

![command-deck-name.png](/features/remote-access/command-deck-name.png){.medium .framed}
</details>


## Good to know

- **Speed.** Visits through the relay share your server's speed limit. The default is 10 Mbit/s in each direction. A direct connection at home uses your home network's speed. Large downloads and very high-quality video can be slower than at home.
- **VPN.** An app whose internet traffic goes through a VPN can have a HexOS Anywhere address too. Visits still reach it.
- **Plain http.** A visitor who types an address with `http://` is sent on to `https://`.
- **One set of rules per server.** The sign-in, the regions and the blocked addresses belong to the server. There are no separate passwords or rules for each app.
- **Certificate alerts.** Your server watches the public logs where certificates are listed. If a certificate appears for one of your addresses that your server didn't ask for, you get a notification, such as "A certificate for `jellyfin.example.com` was issued outside HexOS". If you or someone you trust asked for it, you can ignore it. If not, contact us.

## Matrix servers and other ports

You can run a Matrix server as a custom app and give its web address HexOS Anywhere. HexOS does not include a Matrix server in its app list.

- **Only HTTPS on port 443.** An address does not open an app's other ports. Matrix servers talk to each other on port 8448 by default, so federation needs [delegation to port 443](https://spec.matrix.org/latest/server-server-api/#server-discovery).
- **Sign-in.** Matrix apps and other Matrix servers cannot pass the Anywhere sign-in page. They need **Require sign-in** off. Read [Turning sign-in off](#turning-sign-in-off) first.
- **Speed.** The relay speed limit applies. See [Good to know](#good-to-know).
- **Several servers.** Each app gets its own address. With your own domain, each one is a name under it. See [Can I use more than one domain?](/features/remote-access/custom-domain#can-i-use-more-than-one-domain).

## Why is Plex slow or limited away from home?

Two limits can apply. Visits through the relay are limited to your server's relay speed (see [Good to know](#good-to-know)). Plex also has its own **Internet upload speed** setting, and uses only 80% of the value you enter for streams. With 10 Mbps entered, about 8 Mbps is expected. Many of Plex's bandwidth settings need Plex Pass. See [Plex's bandwidth guide](https://support.plex.tv/articles/227715247-server-settings-bandwidth-and-transcoding-limits/).

**Direct Play** means Plex sends the file without converting it. It does not show that Plex treats your connection as local.

## When something needs attention

The badge beside the app's **Anywhere** switch shows its sharing status. You can also see apps that need attention in **Settings** > **Anywhere** > **Overview**.

If you recently recreated your pools in TrueNAS, see [Links stop working after you recreate your pools](#links-stop-working-after-you-recreate-your-pools).

| Badge | What it means |
|---|---|
| **Off** | HexOS Anywhere is off for this app. |
| **Connecting** | We are setting the address up. This can take a few minutes or several hours. If it still says this the next day, see [An address that never finishes connecting](#an-address-that-never-finishes-connecting). |
| **On** | Sharing is enabled. A new address may still be waiting for its security certificate. |
| **Needs attention** | Something went wrong. The reason is written under the badge. |
| **Paused** | The server doesn't have HexOS Anywhere right now. See [Get HexOS Anywhere](#get-hexos-anywhere). |

When an address needs attention, we try again every few minutes on our own. To try again now, turn the **Anywhere** switch off, then on again. The app keeps the same address.

| You see | What to do |
|---|---|
| **This address has conflicting settings. Contact HexOS support to recover it.** | Keep the address and its sign-in settings as they are. Tell [HexOS support](mailto:support@hexos.com) which app and server show the message. |
| The relay could not be updated | Wait a few minutes, or turn **Anywhere** off and on in the app's **Anywhere** tab. |
| The relay holds an entry for this address that this HexOS did not make | Choose another address, or contact support to have it released. |
| Jellyfin on old-nas uses this address. Pick another. | Choose another name. A server you still own keeps its names, even while it's offline, until you unclaim it or change its address. |
| **This app has multiple saved addresses. Contact HexOS support to rename one.** | Tell [HexOS support](mailto:support@hexos.com) which address you want to rename. |
| An app has no **Anywhere** tab | See [If an app has no Anywhere tab](#if-an-app-has-no-anywhere-tab). |
| OpenCloud shows "Missing or invalid configuration", or its apps say "Server doesn't seem to support any authentication method supported by this app" | See [Use OpenCloud away from home](#use-opencloud-away-from-home). |
| OpenCloud shows "Not logged in" in your browser after you signed in | Click **Re-run** next to **Enable Anywhere for OpenCloud**. See [If OpenCloud shows "Not logged in"](#if-opencloud-shows-not-logged-in). |
| A TV, phone or Plex desktop app can't connect | Look for it under **Waiting for approval** in the app's **Anywhere** tab. If it never shows up there, see [TV and phone apps](#tv-and-phone-apps). |
| Too many attempts. Try again in 15 minutes. | Wait 15 minutes, then sign in with the right password or PIN code. |

### An address that never finishes connecting

An address can take a few minutes or several hours to go from **Connecting** to **On**. Until your server has its certificate, a browser that opens the address can show a security or certificate error, such as `SSL_ERROR_INTERNAL_ERROR_ALERT` in Firefox. This can also go on for a while after the badge reads **On**. It doesn't mean anything is broken.

If it still says **Connecting** after a few hours:

1. Check that your server is turned on and shows as online in the Command Deck. An address can't connect while its server is offline.
2. Leave the **Anywhere** switch on. We keep trying on our own, and wait longer between tries each time one fails, so you usually don't need to restart anything. Don't reinstall the app or HexOS.
3. Did you unclaim this server and claim it again, without restarting it since? Wait for any active jobs to finish, then restart the server once from the HexOS power menu. A connection left over from before you unclaimed it can block the new one, and a restart clears it.

If an address shows **On** but won't open after you claim the server again, it may need a new certificate. HexOS can request one for the same name 36 hours after the last certificate was issued. If those 36 hours have already passed, there's no extra wait for this limit. Leave **Anywhere** on so HexOS can try again.

If HexOS saved the same app address more than once with the same settings, Anywhere uses one copy automatically. Your address and its sign-in setting stay the same. You can keep using your bookmark.

If the app also had another name, an old public address might still be saved from a rename. Anywhere leaves that public address off until you choose to share it again.

1. Open **Apps**, choose the app and click **Anywhere**.
2. Find the public address you still use and turn on its switch. Anyone with that address can reach the app without signing in to Anywhere. Leave an old address off.

<details>
<summary> A public address paused during recovery </summary>

![The public address has its own switch, which is off until you choose to share it again](/features/remote-access/anywhere-address-confirmation.png){.medium .framed}
</details>

If the saved settings disagree about which app to open or whether to ask for sign-in, Anywhere keeps that address closed and shows **Needs attention**. Other addresses can still work.

<details>
<summary> An app address with conflicting settings </summary>

![Anywhere shows Needs attention for an app address with conflicting settings](/features/remote-access/anywhere-address-conflict.png){.medium .framed}
</details>

If it still says **Connecting** the next day, [ask us on Discord](https://discord.com/invite/DjEp3WRHKz) and tell us your server's name and the affected app. Keep its address and sign-in settings as they are so support can check them.

### Links stop working after you recreate your pools

After you recreate your pools in TrueNAS, check that your server is online in the Command Deck. If the app shows **Connecting** or is waiting for a certificate, leave **Anywhere** on and follow the [connection checks](#an-address-that-never-finishes-connecting). Allow time for the server to try again.

If the address still won't open the day after these checks, keep the address and sign-in settings as they are. Tell [HexOS support](mailto:support@hexos.com) which server and app are affected and that you recreated your pools.

### A Nextcloud phone app can't connect away from home

The Nextcloud apps for phones and computers don't tell us which device they are, so they can't wait for approval (see [TV and phone apps](#tv-and-phone-apps)). To use them away from home:

1. Open Nextcloud from your dashboard and click its **Anywhere** tab.
2. Turn off **Require sign-in**. Nextcloud still asks for its own username and password. Read the warning in [Turning sign-in off](#turning-sign-in-off) first.
3. In the Nextcloud app, sign in with Nextcloud's HexOS Anywhere address. Copy it with the copy button next to the address in the **Anywhere** tab.

<details>
<summary> Require sign-in switch and copy button </summary>

![anywhere-tab-turned-on.png](/features/remote-access/anywhere-tab-turned-on.png){.medium .framed}
</details>

If the app fails with an error such as "308", it saved the address starting with `http://`. We send every `http://` visit on to `https://`, and some apps don't follow that. Sign out of the app, or remove the server from it, and sign in again with the address starting with `https://`.

### Use Forgejo away from home

Forgejo uses one address for its links and its emails. When you turn on its HexOS Anywhere address, you can sign in at that address and at your home address. Forgejo's emails still link to the home address, though, and its admin pages show a warning that you are viewing Forgejo "through a different URL".

To give Forgejo its HexOS Anywhere address everywhere, move it there.

> **Warning:** After you move Forgejo, you can't sign in at its home address. Use the HexOS Anywhere address at home too. You can move Forgejo back at any time.
{.is-warning}

1. Open Forgejo from your dashboard and click its **Anywhere** tab.
2. Turn on **Anywhere**, and wait until the badge reads **On**.

<details>
<summary> Forgejo's Anywhere tab </summary>

![forgejo-anywhere-tab.png](/features/remote-access/forgejo-anywhere-tab.png){.medium .framed}
</details>

3. Click the **Customize** tab, then click **Run** next to **Enable Anywhere for Forgejo** (**Re-run** if it already shows **Done**). Forgejo restarts, which takes a minute or two.

<details>
<summary> Enable Anywhere for Forgejo after it has run </summary>

![forgejo-enable-anywhere.png](/features/remote-access/forgejo-enable-anywhere.png){.medium .framed}
</details>

4. In Forgejo's **Anywhere** tab, click the address to open Forgejo, and sign in there. Use this address from now on, at home too. If you saved a bookmark for the home address, replace it.

If you rename the address later, Forgejo normally follows on its own. If you turn **Anywhere** off, HexOS normally moves Forgejo back to its home address.

**If Forgejo keeps an old address after a restore.** After you restore Forgejo from a backup or a restore point, HexOS may no longer know that it set the address. If you then rename the address or turn **Anywhere** off, Forgejo can stay on its old HexOS Anywhere address. Its links and emails then point to an address that no longer works, and you can't sign in at home. To fix this:

1. Open the **Customize** tab and click **Run** next to **Use its home address** (**Re-run** if it already shows **Done**). Forgejo then uses its home address.
2. If you want Forgejo to use its current HexOS Anywhere address, wait until the first step is done. Then click **Run** or **Re-run** next to **Enable Anywhere for Forgejo**.

**If you open the home address.** Forgejo shows a red message with the address to use, and signing in there does not work. Open the address in the message instead.

<details>
<summary> Forgejo opened at its home address after the move </summary>

![forgejo-different-address.png](/features/remote-access/forgejo-different-address.png){.medium .framed}
</details>

**Git over HTTPS.** Git can't get past the HexOS Anywhere sign-in. To clone or push with the HexOS Anywhere address, turn off **Require sign-in** in Forgejo's **Anywhere** tab. Forgejo still asks for its own username and password for private repositories, but anyone who finds the address can see your public ones. Read [Turning sign-in off](#turning-sign-in-off) first.

**Git over SSH.** SSH works only on your home network, with your server's home address and Forgejo's SSH port. HexOS Anywhere carries web traffic only.

**Passkeys and security keys.** You can add these in Forgejo once it uses its HexOS Anywhere address. Each one works only at the address where you added it. It stops working if you rename the address, turn **Anywhere** off or move Forgejo back to its home address, and you then add it again.

> **Warning:** If you use a passkey or security key as the second step of your Forgejo sign-in, also set up an authenticator app in Forgejo. Without one, you can't sign in after the address changes.
{.is-warning}

**Going back.** If you want Forgejo to use its home address again, open the **Customize** tab and click **Run** next to **Use its home address** (**Re-run** if it already shows **Done**). You can then sign in at home again.

**If your server gets a new address on your home network.** While Forgejo uses its HexOS Anywhere address, you don't need to do anything. If Forgejo uses its home address, run **Use its home address** again to give it the new one.

> **Info:** If you typed your own address into Forgejo's **Web address** setting, for your own proxy, what HexOS does depends on the address:
> - An address that starts with `https://` stays as it is when you run **Enable Anywhere for Forgejo**. **Use its home address** replaces it.
> - An `http://` address with a name, such as `http://git.example.com`, stays as it is with both. To change it, click **Change** next to **Web address**.
> - An `http://` address with numbers, such as `http://192.168.1.50:3000`, counts as a home address. Both can replace it.
{.is-info}

### Use OpenCloud away from home

OpenCloud works at one address only. Until you move it, OpenCloud's HexOS Anywhere address shows "Missing or invalid configuration", and its phone and computer apps can't sign in. After you move it, its HexOS Anywhere address works everywhere, at home too, and its home address stops working.

> **Warning:** Phones and computers you set up with OpenCloud's home address stop syncing when you move it. Add the server to them again with the new address. Your files stay on the server and on your devices.
{.is-warning}

**Sign-in and PIN codes.** In a web browser, OpenCloud works with **Require sign-in** on or off. OpenCloud's phone and computer apps only work with it off. Documents that open in ONLYOFFICE, Euro-Office or Collabora away from home need it off for the office app too. To keep it on for the office app, edit your documents at home, with OpenCloud on its home address. See **Going back** below.

1. Open OpenCloud from your dashboard and click its **Anywhere** tab.
2. Turn on **Anywhere**, and wait until the badge reads **On**.
3. Choose what to do with **Require sign-in**:
   - If you only use OpenCloud in a web browser, leave it on. You sign in to HexOS Anywhere first, then to OpenCloud.
   - If you use OpenCloud's phone or computer apps, turn it off. The apps can't get past the HexOS Anywhere sign-in. OpenCloud still asks for its own username and password. Read the warning in [Turning sign-in off](#turning-sign-in-off) first.

<details>
<summary> OpenCloud's Anywhere tab </summary>

![opencloud-anywhere-tab.png](/features/remote-access/opencloud-anywhere-tab.png){.medium .framed}
</details>

4. Click the **Customize** tab, then click **Run** next to **Enable Anywhere for OpenCloud**. OpenCloud restarts, which takes a minute or two.

<details>
<summary> Enable Anywhere for OpenCloud after the action has run </summary>

![Enable Anywhere for OpenCloud showing Done and Re-run](/features/remote-access/opencloud-enable-anywhere.png){.medium .framed}
</details>

5. Open OpenCloud with **Launch**. It now opens at its HexOS Anywhere address, at home too.
6. In OpenCloud's phone and computer apps, add the server with that address. Copy it with the copy button next to the address in the **Anywhere** tab.

If you rename the address or turn **Anywhere** off later, OpenCloud follows on its own. Turning it off moves OpenCloud back to its home address.

**Documents.** To open documents away from home, the office app linked to OpenCloud (ONLYOFFICE, Euro-Office or Collabora) needs its own HexOS Anywhere address too. Turn on **Anywhere** for the office app with **Require sign-in** off, then click **Run** next to **Enable Anywhere for OpenCloud** on OpenCloud again (**Re-run** if it already shows **Done**). Do the same if you rename the office app's address later. We suggest ONLYOFFICE or Euro-Office for this: they share a secret with OpenCloud. Collabora has no sign-in of its own, so its address is open to anyone who finds it.

**Speed.** OpenCloud uses your server's relay speed limit when the connection goes through the relay (see [Good to know](#good-to-know)). For full speed at home, set up a [direct connection at home](/features/remote-access/direct-connection): devices at home then reach the same address straight at your server.

**Going back.** To use OpenCloud at home only, click **Run** next to **Use its home address** on the **Customize** tab. Do this also when HexOS Anywhere stops for your server, for example when your license ends: the Anywhere address then stops working, and OpenCloud would open nowhere until it is back on its home address.

> **Info:** If you typed your own address into OpenCloud's **Web address** setting, for your own proxy, HexOS leaves it as it is.
{.is-info}

#### If OpenCloud shows "Not logged in"

If you moved OpenCloud to its HexOS Anywhere address some time ago and **Require sign-in** is on, your browser can show "Not logged in" after you sign in to OpenCloud. HexOS now fixes this when you run **Enable Anywhere for OpenCloud** once more.

<details>
<summary> OpenCloud's "Not logged in" page </summary>

![opencloud-not-logged-in.png](/features/remote-access/opencloud-not-logged-in.png){.medium .framed}
</details>

1. Open OpenCloud from your dashboard and click its **Customize** tab.
2. Click **Re-run** next to **Enable Anywhere for OpenCloud**. OpenCloud restarts, which takes a minute or two.
3. Open OpenCloud with **Launch** and sign in. You now see your files.

Your files and OpenCloud's settings stay as they are.

> **Help:** If something here doesn't match what you see, or an address stays stuck, [ask us on Discord](https://discord.com/invite/DjEp3WRHKz).
{.is-troubleshooting}

> **Contribute:** to help to improve HexOS documentation [join the #Docs channel on Discord](https://discord.com/invite/DjEp3WRHKz) today! Send feedback, suggestions or contribute a guide.
{.is-contribute}
