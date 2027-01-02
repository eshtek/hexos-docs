---
title: Sign-in and account issues
description: Claiming your server, Command Deck login, local server authentication
published: true
date: 2026-08-20T19:30:00.000Z
tags: 
editor: markdown
dateCreated: 2026-08-20T18:00:00.000Z
---

# Sign-in and account issues

For first-time setup, use your HexOS account email at [deck.hexos.com](https://deck.hexos.com). If you see two sign-in buttons on your server, see [which sign-in to use and what each account can do](/troubleshooting/local-access#which-sign-in-should-i-use).

If your welcome email opens an error page after a guest purchase, see [Set a password after guest checkout](/troubleshooting/guest-password).

## Problems claiming your server

If you can't claim your server on deck.hexos.com:

1. **Network connectivity**
   - Ensure your server can reach the internet
   - Test that deck.hexos.com is accessible from your network
   - Check for corporate firewall restrictions

2. **Account issues**
   - Verify you're logged into the correct HexOS account
   - Ensure your account is verified and active

3. **Server already claimed**
   - Check if the server might already be claimed by another account
   - Contact support if you need to transfer ownership

4. **Server keeps restarting**
   - If the server restarts by itself every few minutes, it cannot finish connecting to HexOS, so claiming fails
   - On a UGREEN NAS, the BIOS watchdog causes this. See [UGREEN NAS keeps restarting](/troubleshooting/ugreen-watchdog)

## Login issues with deck.hexos.com

Authentication problems with the HexOS management portal:

1. **Password problems**
   - Use the **Forgot Password** feature to reset your credentials
   - Ensure you're using the correct email address
   - Check that Caps Lock isn't affecting password entry

2. **Account verification**
   - Check your email for account verification messages
   - Look in spam/junk folders for verification emails

3. **Browser issues**
   - Try clearing your browser cache and cookies ([detailed instructions](/troubleshooting/browser-cache))
   - Try a different browser or incognito/private mode
   - Disable browser extensions that might interfere

## Change your account email

You sign in with your account email, so you cannot change it in your account settings. HexOS support changes it for you.

Write to [support@hexos.com](mailto:support@hexos.com). Include the email on your account now and the new email you want to use. Keep signing in with your current email until support tells you that the change is done.

You can change your name yourself:

1. Sign in to [My Account](https://hexos.com/account) with your HexOS account. Under your email address, click **Manage account**.
2. Click **Personal**.
3. Enter your first and last name. Click **Save Changes**.

<details>
<summary>Email and name in the Personal panel</summary>

![Email and name in the Personal panel](/troubleshooting/sign-in/personal-email.png){.medium .framed}
</details>

## Server authentication problems

When you can't authenticate to your local server:

1. **Credential verification**
   - Use the default credentials from the installation process
   - Check the server console for the correct username/password

2. **Input issues**
   - Verify Caps Lock isn't affecting your password entry
   - Ensure your keyboard layout matches what you used during setup
   - Try typing the password in a text editor first to verify

**Related:** [Clear browser cache](/troubleshooting/browser-cache) — fix login and UI problems caused by stale browser data
