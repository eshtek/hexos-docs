---
title: Reconnect HexOS after replacing the app
description: Reopen your existing Command Deck after replacing its HexOS app in TrueNAS.
published: true
date: 2026-11-30T00:00:00.000Z
tags: troubleshooting, apps
editor: markdown
dateCreated: 2026-11-30T00:00:00.000Z
---

# Reconnect HexOS after replacing the app

If you removed the HexOS app from a licensed server, kept its volumes, and installed the catalog version, you may see **Claimed** while the deck stays offline. Leave the server claimed.

1. Open your [Command Deck](https://deck.hexos.com) and select the affected server. On the **Reconnect HexOS** screen, click **Repair HexOS**.

   <details><summary>Repair available in the Command Deck</summary>

   ![Reconnect HexOS screen with the Repair HexOS button](/troubleshooting/repair-hexos-catalog-replacement/repair.png){.medium .framed}

   </details>

2. Check the server name in the confirmation. Click **Repair HexOS** to reconnect the managed app to its saved settings.

   <details><summary>Confirm the server you want to repair</summary>

   ![Repair confirmation showing the selected server name](/troubleshooting/repair-hexos-catalog-replacement/confirm.png){.medium .framed}

   </details>

The deck opens when the app reconnects. Your server stays on your account. If the server is busy, wait for its current task to finish and try again. If the repair is unavailable or still reports an error, leave the app and its volumes in place and [contact HexOS Support](mailto:support@hexos.com).
