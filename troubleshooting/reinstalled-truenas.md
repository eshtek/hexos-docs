---
title: Reconnect TrueNAS after a reinstall
description: Reconnect your existing HexOS server after reinstalling TrueNAS.
published: true
isPublished: true
date: 2026-12-05T17:58:27.000Z
tags: troubleshooting, servers
editor: markdown
dateCreated: 2026-12-05T17:58:27.000Z
---

# Reconnect TrueNAS after a reinstall

After you reinstall TrueNAS and keep the pool that contains the HexOS app, HexOS may see the TrueNAS install as a new server. The HexOS app can still be running from your existing pool. Reconnecting joins that TrueNAS install to the server you already use in HexOS.

> **Requirement:** Use **Reconnect server** only when this is the same physical server and you recognize its existing HexOS app and pools. If this is a different server, set it up as a new server instead.
{.is-success}

## Reconnect your server

1. Open the server in the Command Deck. In the notice that says **TrueNAS appears to have been reinstalled**, click **Reconnect server**.

<details>
<summary> Reconnect server notice </summary>

![reconnect-server-notice.png](/troubleshooting/reinstalled-truenas/reconnect-server-notice.png){.medium .framed}
</details>

2. Enter the administrator password for the new TrueNAS install. This is your TrueNAS password, not your HexOS password. If this is a catalog install and you changed the TrueNAS admin username, enter the new username too. Leave it blank to use the saved username. Click **Reconnect**.

<details>
<summary> Reconnect dialog </summary>

![reconnect-dialog.png](/troubleshooting/reinstalled-truenas/reconnect-dialog.png){.medium .framed}
</details>

If your TrueNAS account uses two-factor authentication, enter your password first. HexOS then asks for the verification code from your authenticator app.

<details>
<summary> Two-factor verification </summary>

![reconnect-two-factor.png](/troubleshooting/reinstalled-truenas/reconnect-two-factor.png){.medium .framed}
</details>

3. Wait for the notice to say that HexOS is reconnecting the server. The process can take a few minutes. Your apps may restart once.

<details>
<summary> Reconnecting status </summary>

![reconnecting-status.png](/troubleshooting/reinstalled-truenas/reconnecting-status.png){.medium .framed}
</details>

When the notice disappears, the server is reconnected. Your license stays the same. Your apps, folders and pools stay in place.

If reconnect stops before it finishes, the notice says **Reconnect didn't finish**. Click **Try again** and enter your TrueNAS administrator password. HexOS checks it directly with TrueNAS to renew the temporary login needed to reconnect. HexOS does not send your password over the TrueNAS tunnel.

<details>
<summary> Retry notice </summary>

![reconnect-retry.png](/troubleshooting/reinstalled-truenas/reconnect-retry.png){.medium .framed}
</details>

## Buddy Backup connections

Reconnect keeps existing backup data. It parks the old Buddy Backup connections, so scheduled backups do not continue automatically.

After reconnecting, set up outgoing backup connections again to resume scheduled backups. If this server stored a buddy's backups, ask your buddy to send a new request.

## If reconnect still does not finish

If the new TrueNAS install changed again, refresh the page and follow the notice shown for the current server. If reconnect keeps stopping, [contact HexOS support](mailto:support@hexos.com) and include the error shown in the notice.
