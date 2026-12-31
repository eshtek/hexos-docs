---
title: Speak to Home Assistant with Speech to Text
description: Let Home Assistant understand your voice, using your own server instead of an online service.
published: true
date: 2026-12-29T00:00:00.000Z
tags: apps, home assistant, voice, speech to text
editor: markdown
dateCreated: 2026-12-29T00:00:00.000Z
---

# Speak to Home Assistant with Speech to Text

This page shows you how to install the Speech to Text app and connect it to Home Assistant. You can then control your home by speaking.

The app turns what you say into text. Home Assistant reads the text and does what you asked. Your voice goes to your own server, not to an online service.

## Before you start

- **Home Assistant** must already work on your home network. It can run on your HexOS server or on another device.
- **A dual-core or better processor with AVX2.** AVX2 is a processor feature that some low-cost Celeron, Pentium and Atom models don't have. Speech to Text will not start without it.
- **Memory and space.** Your server needs at least 2 GB of memory for the app and 3 GB of free space.
- **An internet connection for the first start.** The app downloads its speech model once, about 500 MB. After that it works without the internet.
- **Something to speak into.** You can use the Home Assistant app on your phone, or a voice device made for Home Assistant.

You don't need a graphics card.

> **Warning:** Speech to Text has no sign-in. Any device on your home network can use it. Never forward its port on your router or open it to the internet. Your voice travels over your home network without encryption.
{.is-warning}

## Install Speech to Text

1. In HexOS, click **Apps** in the sidebar.
2. Search for `Speech to Text` and click it.
3. Click **Install**. A message says that the app is experimental. Click **Install** again.
4. Under **Language you speak**, choose your language, then click **Continue**.
5. Click **Install** and wait until the app is running.

The first start takes longer, because the app downloads the speech model.

You can choose Arabic, Chinese, Dutch, English, French, German, Greek, Italian, Japanese, Korean, Polish, Portuguese, Spanish or Vietnamese. The app understands one language at a time.

## Connect Home Assistant

### Check the port

The app normally uses port `10300`. If another app already used that port, HexOS gave Speech to Text a different one.

1. Open TrueNAS and sign in.
2. Click **Apps** in the sidebar, then click the Speech to Text app in the list.
3. On the **Application Info** card, click **Edit**.
4. Find the host port that is mapped to container port `10300`, and write it down. This is the number Home Assistant needs.
5. Leave the screen without saving.

### Add the app to Home Assistant

1. Open Home Assistant and sign in with an administrator account.
2. Click **Settings** in the sidebar, then click **Devices & services**.
3. Click **Add integration**.
4. Type `wyoming` in the search field, then click **Wyoming Protocol**. Wyoming is the way Home Assistant talks to voice apps.
5. In the **Host** field, type your server's address on your home network, for example `192.168.1.50`. Yours is different. Don't put `http://` in front of it.
6. In the **Port** field, type the port you wrote down, normally `10300`.
7. Click **Submit**, then click **Finish**.

### Choose it for your assistant

1. Click **Settings** in the sidebar, then click **Voice assistants**.
2. Click the assistant you use. To make a new one, click **Add assistant** and type a name.
3. In the **Language** field, choose the same language you chose for the app.
4. In the **Speech-to-text** field, choose **crispasr**. This is the name of the software inside the app.
5. Click **Update**, or click **Create** if the assistant is new.

> **Info:** Speech to Text only listens. To hear spoken answers, you also need to choose something in the **Text-to-speech** field. Without it, Home Assistant answers in text.
{.is-info}

### Check that it works

1. Open the Home Assistant app on your phone.
2. Open **Assist** and choose your assistant.
3. Tap the microphone and ask for something simple, for example `Turn on the kitchen light`. Use the name of a light you have.

Your words show on the screen, and the light turns on.

> **Info:** In a web browser, the microphone only works when you open Home Assistant with an address that starts with `https://`. The browser blocks it on other addresses. Use the phone app instead.
{.is-info}

## Change the language

1. In HexOS, click **Apps**, then click **Speech to Text**.
2. Click the **Customize** tab. Next to **Language you speak**, click **Change**.
3. Choose the new language and click **Update**. Click **Update** again to confirm.
4. When the app is running again, open Home Assistant and click **Settings** > **Devices & services** > **Wyoming Protocol**.
5. Click the three dots next to **crispasr**, then click **Reload**.
6. Choose the new language in your assistant, as in [Choose it for your assistant](#choose-it-for-your-assistant).

## If something doesn't work

### Home Assistant can't connect

- Check that the app is running in HexOS.
- Wait a few minutes after the first start. The app doesn't answer until the speech model is downloaded.
- Check the address. Type only the address, without `http://`.
- Check the port. See [Check the port](#check-the-port).

### The app keeps stopping

[Read the app's logs](/features/apps/install-scripts/advanced/debugging#read-app-logs). If they say **Speech to Text needs a processor with AVX2**, your processor can't run this app.

### crispasr isn't in the list

Home Assistant shows only the apps that understand the assistant's language. Check that the assistant and the app use the same language.

### It gets words wrong

Speak close to the microphone and lower other sounds, such as a TV. Give your devices short, clear names in Home Assistant.
