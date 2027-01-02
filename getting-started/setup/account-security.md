---
title: Find your HexOS account security settings
description: Open two-factor authentication settings from your HexOS account before or after setting up a server.
published: true
date: 2026-12-09T00:00:00.000Z
tags: account, security, setup
editor: markdown
dateCreated: 2026-12-09T00:00:00.000Z
---

# Find your HexOS account security settings

You can protect your HexOS sign-in before you set up your first server.

1. Sign in to [My Account](https://hexos.com/account) with your HexOS account. Under your email address, click **Manage account**.

<details>
<summary> Where to find Manage account </summary>

![Manage account under My Account](/account-security/store-security.png){.medium .framed}

</details>

2. Command Deck opens your account settings. Click **Security**.

<details>
<summary> Where to find Security in account settings </summary>

![Security in the account settings overview](/account-security/account-settings.png){.medium .framed}

</details>

3. Click **Set Up 2FA** to connect an authenticator app. If you already connected one, you’ll see it listed here.

<details>
<summary> Security in Command Deck </summary>

![The Security panel with Set Up 2FA](/account-security/deck-security.png){.medium .framed}

</details>

You can also [open Security directly](https://deck.hexos.com/account/settings?section=security).

## Set up an authenticator

1. Open your authenticator app on your phone. Add an account and scan the QR code on the **Security** screen. If you are using the same phone for both, enter the manual code shown below the QR code in your authenticator app.

2. In Command Deck, give your phone a **Device name**, enter the six-digit **Verification code** from your authenticator app, and click **Verify & Enable**.

<details>
<summary> Connect your authenticator app </summary>

![Authenticator setup with the private information hidden](/account-security/authenticator-setup.png){.medium .framed}

</details>

> **Tip:** If codes keep failing, here or when you sign in, check that your phone sets its time automatically. A phone with the wrong time shows codes that HexOS refuses.
{.is-tip}

3. Your device now appears in **Security**. Click **Generate Recovery Codes** so you can still sign in if you lose your phone.

<details>
<summary> Find your device and the recovery option </summary>

![The enrolled authenticator and recovery option](/account-security/security-after-enrollment.png){.medium .framed}

</details>

4. Click **Download** or **Copy**. Keep the codes somewhere you can reach without your phone. Click **I saved them** to activate them. Each recovery code works once.

<details>
<summary> Save and activate your recovery codes </summary>

![Save recovery codes with the private codes hidden](/account-security/save-recovery-codes.png){.medium .framed}

</details>
