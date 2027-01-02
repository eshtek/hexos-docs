---
title: Local access to your server
description: What local access is, how the Command Deck uses it, and where to find your server's own address
published: true
date: 2026-12-03T00:00:00.000Z
tags: local access, browser, permissions
editor: markdown
dateCreated: 2026-11-04T00:00:00.000Z
---

# Local access to your server

## Which sign-in should I use?

**If you're setting up HexOS for the first time, use your HexOS account.** Open [deck.hexos.com](https://deck.hexos.com) and sign in with the email address you used to buy HexOS. This is the account that holds your server license.

Once your server is set up, you can also open its own Command Deck on your home network. If you see two buttons, **Sign in with HexOS** uses your HexOS account. **Sign in with TrueNAS** uses the administrator username and password for that server. Both open the HexOS Command Deck. Some choices depend on which account you used.

| What you want to do | HexOS account | TrueNAS administrator |
| --- | --- | --- |
| Manage storage, folders and installed apps on this server | Yes | Yes |
| Encrypt a new folder with a passphrase you choose | Yes | Yes |
| Let HexOS generate the key for a new encrypted folder | Yes, when managed encryption is available and the server can reach HexOS Cloud | Passphrase only |
| Turn on encryption for a folder you already have | Yes, when managed encryption is available and the server can reach HexOS Cloud | Requires a HexOS sign-in |
| Choose the default folder for downloads or media in **Settings** > **Locations** | Yes, once a pool is available | Requires a HexOS sign-in |
| Add a server to your account or manage a license | Yes | Requires a HexOS sign-in |

Your server's license still applies with either sign-in. The **Direct** badge describes how your browser connects to the server. You can see it while signed in with your HexOS account.

**Already signed in?** If the new-folder wizard goes straight to **Encryption password**, or **Locations** takes you back to the dashboard, open [deck.hexos.com](https://deck.hexos.com) in a new tab and choose the same server using your HexOS account. You can leave the local tab open. Switching accounts keeps your pools and folders in place.

## How local access works

Your server has an address of its own on your home network. When the Command Deck talks to your server at that address, your files and pages stay on your own network instead of travelling through the internet, which is faster.

When you open the Command Deck at [deck.hexos.com](https://deck.hexos.com), it checks whether your browser can reach that address. When it can, the deck stays where it is and loads your server's pages straight from the server. A purple **Direct** badge appears beside your server's name at the top, and uploads and downloads in the file browser work.

![The Direct badge beside the server's name](/local-access/server-dropdown-on-your-network.png)

When the check does not succeed, no badge shows and everything keeps working through HexOS Cloud, a little slower. You do not need to update anything to get local access. The usual causes are a browser that blocks the check, or a router with DNS rebind protection turned on. To tell which one it is, open [deck.hexos.com](https://deck.hexos.com) in another browser. If the **Direct** badge shows there, the first browser is blocking the check. If it does not, see [DNS rebind protection](/troubleshooting/dns-rebind-protection). A check that does not succeed does not mean the address is unreachable: your browser may simply not allow the deck to look for your server. You can still open the address yourself.

## Find your server's local address

You can open your server's own address at any time, whether or not the deck found it for you. The address works whenever you are on the same network as your server.

- **From the server dropdown.** Open the server dropdown at the top of the Command Deck and choose **Open local deck** under your server's name. The line above it says how the deck reaches your server right now: **On your network** or **Through HexOS Cloud**.

![The server dropdown with Open local deck](/local-access/server-dropdown-on-your-network.png)

- **From Preferences.** With expert mode on, go to **Preferences** > **Advanced**. The **Local Access URL** is your server's own address; open it, or bookmark it for next time.

![The Local Access URL under Preferences, Advanced](/local-access/preferences-advanced-local-access-url.png)

If the address does not open, see [If the address cannot be reached](#if-the-address-cannot-be-reached) below.

## A local sign-in asks for a license

A TrueNAS sign-in lets you use your server locally. Your licenses belong to your HexOS account, so choosing or managing a license requires a HexOS sign-in.

1. In **License required**, click **Open Command Deck**. The hosted Command Deck opens in a new tab for the same server. Your local tab stays open.

<details>
<summary>Open the hosted Command Deck from the local license dialog</summary>

![Local license dialog](/local-access/license-local.png){.medium .framed}
</details>

2. Sign in with the HexOS account that owns the server. This is your HexOS account, not your TrueNAS administrator account.

<details>
<summary>Sign in to your HexOS account</summary>

![HexOS sign-in](/local-access/license-sign-in.png){.medium .framed}
</details>

3. Open the same feature and click the action again. For example, open **Folders** and click **New folder**. Choose a license in **License required**. If you choose a plan to buy, click **Purchase license** to open checkout. The caption names the server the purchase is for; a name such as "truenas" refers to your server.

<details>
<summary>Choose a license for the named server</summary>

![Hosted license chooser](/local-access/license-hosted.png){.medium .framed}
</details>

If the local dialog shows **Open HexOS account** instead, it could not determine a hosted address or server to open. That button opens your HexOS account in a new tab. You can also open [the Command Deck](https://deck.hexos.com) and choose your server there.

## Let the Command Deck use local access for you

The deck asks your server, at its local address, whether it is there. When it answers, the deck loads your server's pages from it directly and shows the **Direct** badge.

Newer browsers ask before a website may look for devices on your home network, and remember the answer. If the question was dismissed or answered **Block**, the deck's check cannot succeed in that browser, so everything goes through HexOS Cloud and the **Direct** badge does not show. Blocking the check does not block the address itself: the ways to open it above still work.

To let the deck reach your server directly, allow local network access for `deck.hexos.com`, then reload the page.

### Google Chrome

Chrome asks the first time with a prompt that reads **deck.hexos.com wants to look for and connect to devices on your local network**. If you missed it:

1. Open the Chrome menu (⋮) and choose **Settings**.
2. Go to **Privacy and security** > **Site settings**.
3. Under **Permissions**, open **Local network access**.
4. Move `deck.hexos.com` from **Not allowed** to **Allowed**, or remove it so Chrome asks again.
5. Reload the Command Deck.

You can also paste `chrome://settings/content/localNetworkAccess` into the address bar to open the list directly.

### Microsoft Edge

1. Open the Edge menu (⋯) and choose **Settings**.
2. Go to **Cookies and site permissions**.
3. Open **Local network access**.
4. Move `deck.hexos.com` to **Allow**, or remove it so Edge asks again.
5. Reload the Command Deck.

### Brave

1. Open the Brave menu (☰) and choose **Settings**.
2. Go to **Privacy and security** > **Site and Shields Settings**.
3. Open **Local network access** and allow `deck.hexos.com`.
4. Reload the Command Deck.

### Other Chromium browsers

Arc, Vivaldi, Opera and other browsers built on Chromium keep the same setting under their site permissions. Look for **Local network access** in the browser's privacy or site settings, allow `deck.hexos.com`, and reload the Command Deck.

### Firefox

Firefox asks the first time with a prompt about allowing the site to access your local network. If you missed it:

1. Click the permissions icon on the left of the address bar while on the Command Deck.
2. Clear the blocked **Local network** permission, or set it to **Allow**.
3. Reload the Command Deck.

If the icon shows nothing, open **Settings** > **Privacy & Security** > **Permissions** and look for a local network entry there.

If Firefox never asks, and your server's address shows an error page about DNS settings, see [Firefox shows a DNS error for your server's address](#firefox-shows-a-dns-error-for-your-servers-address).

### Safari

Safari does not have a setting of its own for this. On a Mac, the permission belongs to the operating system; see the next section.

## On a Mac: the system-wide Local Network permission

macOS keeps its own list of apps allowed to reach devices on your network, and your browser needs to be on it. The system asks once, the first time the browser tries, with a prompt that names the browser.

1. Open **System Settings** (Apple menu > **System Settings**).
2. Go to **Privacy & Security** > **Local Network**.
3. Make sure your browser is switched on in the list. If it is missing, quit the browser, open it again, open the Command Deck, and answer **Allow** when the prompt appears.

## If the address cannot be reached

When your server's own address does not open, or the **Direct** badge never appears while you are at home, the path from this device to the server is the problem rather than the browser:

- **A different network.** Local access only works from the same network as the server. On a guest network, a phone's mobile data or away from home, the deck works through HexOS Cloud when **Remote Management** is on.
- **A home network that uses public addresses.** Local access needs a private home network address. See [Your network needs private addresses](#your-network-needs-private-addresses) below.
- **A VPN.** A VPN on this device can send your server's local address out through the tunnel. Pause the VPN, or allow local network access in its settings, and try again.
- **Your router's DNS rebind protection.** Many routers refuse the kind of address HexOS uses for local access. The deck shows a **Network** message when it finds this; the steps are in [DNS rebind protection](/troubleshooting/dns-rebind-protection).
- **A server that is still updating.** The deck talks to your server directly only when the server runs the current HexOS version. Right after a HexOS release, the badge returns once your server has updated itself.
- **Remote Management is off.** A server set to be managed locally only answers its own Command Deck; use **Open local deck**.
- **Secure DNS in Firefox.** When Firefox is set to always use secure DNS, it cannot find your server's address. See [Firefox shows a DNS error for your server's address](#firefox-shows-a-dns-error-for-your-servers-address) below.
- **A firewall or an isolated Wi-Fi network.** Client isolation on a Wi-Fi network, or a firewall on this device, can block the connection to the server's ports. See [Network ports](/troubleshooting/network-ports) for what must be open.

With **Remote Management** on, everything in the Command Deck except uploads and downloads keeps working through HexOS Cloud in the meantime. Only the direct path to your server is affected.

## Your network needs private addresses

HexOS uses one of your server's addresses for local access, and it has to be a private IPv4 address. Most home routers give out private addresses, so you usually do not need to change anything. HexOS recognizes addresses in these ranges:

| Range | Example |
| --- | --- |
| `10.0.0.0` to `10.255.255.255` | 10.0.0.50 |
| `172.16.0.0` to `172.31.255.255` | 172.16.0.50 |
| `192.168.0.0` to `192.168.255.255` | 192.168.1.50 |
| `100.64.0.0` to `100.127.255.255` | 100.64.0.50 |
| `169.254.0.0` to `169.254.255.255` | 169.254.10.50 |

Some networks use other addresses at home, often because someone chose them when the router was set up. When the address that HexOS uses for your server is one of those, HexOS does not create a local address or a certificate for it. This keeps a HexOS address from ever pointing at a computer on the public internet.

Your server still works through HexOS Cloud at [deck.hexos.com](https://deck.hexos.com), unless you turned **Remote Management** off. With it off, HexOS Cloud can't open your server.

Check whether the page opens now before you change anything on your router. A server can have more than one network connection, and a separate connection with a private address can make local access work:

1. In TrueNAS, click **Apps**, select the HexOS app and click its **HexOS** button. Wait a minute. The page moves to your server's sign-in page by itself when local access works.
2. If you see **Try again**, click it. An older HexOS version can say that your server is finishing setup, even when the address is the reason.
3. If the sign-in page opens, stop here. You don't need to change your router.

If the page still doesn't open, the cause can be something else, such as a certificate that isn't ready yet or a DNS problem. Check which address HexOS uses before you change anything:

1. In TrueNAS, click **Apps**, select the HexOS app, then click **Edit**.
2. Scroll to **LOCAL_LAN_IP** and read only that address. Don't change anything, and leave the page without saving.
3. Click **System** > **Network** and look at the addresses under **Interfaces**. These are the addresses your server has now.
4. Compare both with the table above.

Don't change your router when any of these is true:

- **LOCAL_LAN_IP** is in one of the ranges in the table, and your server still has that address. Follow [If the address cannot be reached](#if-the-address-cannot-be-reached) instead.
- Your server no longer has the address in **LOCAL_LAN_IP**, so HexOS has an old address. If your server now has exactly one address that is in the table and you know your devices can use it, follow [The HexOS app on your server](/troubleshooting/server-address-changed#the-hexos-app-on-your-server) to enter it. If it has none, if it has more than one, or if you are not sure, don't save anything. Ask in the [HexOS Discord Community](https://discord.gg/fCW2htvYdz).
- Another connection on your server that you can use has an address in one of those ranges. Ask in the [HexOS Discord Community](https://discord.gg/fCW2htvYdz) how to use it.
- **LOCAL_LAN_IP** is missing or empty, or you are not sure. Ask there too.

If none of these is true and the address is outside all of the ranges, local access needs your router's home network to use one of the first three ranges: the ones that start with 10, with 172.16 to 172.31, or with 192.168. Do not choose the last two for a home router, because they are reserved for other uses.

> **Warning:** If your server has a fixed address that you or someone else typed in, stop here and don't change the router. The server would keep its old address and you could lose access to it. Ask the person who looks after your network to plan the change for the router and the server together, and to test a way back in first.
{.is-warning}

If your server gets its address from your router automatically, which is how most home servers are set up:

1. Change the range in your router's settings.
2. Restart your server, so it picks up a new address from the router.
3. Update the other devices that saved the old address. See [Your server's address changed](/troubleshooting/server-address-changed).

## Firefox shows a DNS error for your server's address

Firefox can look up website addresses with secure DNS, which it calls **DNS over HTTPS**. Secure DNS asks an online service for each address instead of your home router. When Firefox is set to always use it, Firefox refuses any answer that points to a device in your home, and your server is one of those devices. Your server's address then shows an error page about DNS settings, and the Command Deck cannot find the server. Because Firefox never reaches the server, it may also never ask you about local network access.

You can keep secure DNS on and tell Firefox to skip it for HexOS server addresses only:

1. In Firefox, open the menu (☰) and click **Settings**.
2. Click **Privacy and security**, then scroll down to **DNS over HTTPS** and click **Advanced settings**.

<details>
<summary> DNS over HTTPS in Firefox settings </summary>

![firefox-dns-over-https-card.png](/local-access/firefox-dns-over-https-card.png){.medium .framed}
</details>

3. Check the settings. This problem happens when **Custom** is chosen and **Always warn me if secure DNS isn’t available** is ticked. Older versions of Firefox call the same setting **Max Protection**. Click **Manage exceptions**.

<details>
<summary> Custom with Always warn me ticked, and Manage exceptions </summary>

![firefox-dns-over-https-advanced.png](/local-access/firefox-dns-over-https-advanced.png){.medium .framed}
</details>

4. In **Enter website domain name**, type `local.hexos.com` and click **Add**. This one entry covers your server's address, so you do not need to type the long name in front of it.
5. Click **Save changes**.

<details>
<summary> local.hexos.com added as an exception </summary>

![firefox-dns-over-https-exceptions.png](/local-access/firefox-dns-over-https-exceptions.png){.medium .framed}
</details>

6. Reload the Command Deck, or open your server's address again.

To check that it worked, open the server dropdown and choose **Open local deck**. Your server's sign-in page should open instead of the error page.

> **Tip:** Leave the exception in place. If you remove it, your server's address keeps working for about a minute, then the error comes back.
{.is-tip}

Secure DNS stays on for every other website. If you would rather not add an exception, untick **Always warn me if secure DNS isn’t available**, or choose **Default** or **Off**. Firefox then uses your home router for addresses that secure DNS cannot find.
