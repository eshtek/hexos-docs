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

> **Warning:** Speech to Text has no sign-in. Neither does Wyoming Piper, the app that gives Home Assistant a voice later on this page. Any device on your home network can use them. Never forward their ports on your router or open them to the internet. Your voice travels over your home network without encryption.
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

<details>
<summary> Wyoming Protocol in the search results </summary>

![Search results for wyoming, with Wyoming Protocol at the top](/features/apps/speech-to-text/wyoming-search.png){.medium .framed}
</details>

5. In the **Host** field, type your server's address on your home network, for example `192.168.1.50`. Yours is different. Don't put `http://` in front of it.
6. In the **Port** field, type the port you wrote down, normally `10300`.

<details>
<summary> Host and Port </summary>

![Wyoming Protocol form with a server address in Host and 10300 in Port](/features/apps/speech-to-text/wyoming-host-and-port.png){.medium .framed}
</details>

7. Click **Submit**, then click **Finish**.

### Choose it for your assistant

1. Click **Settings** in the sidebar, then click **Voice assistants**.
2. Click the assistant you use. To make a new one, click **Add assistant** and type a name.
3. In the **Language** field, choose the same language you chose for the app.
4. In the **Speech-to-text** field, choose **crispasr**. This is the name of the software inside the app.
5. Look at the **Text-to-speech** field. This is the voice that reads answers out loud.
   - If your assistant already has a voice, you can keep it.
   - If the assistant is new, choose **None** for now. You can add a voice later.

> **Warning:** **Google Translate** in the **Text-to-speech** field sends every answer to Google. To keep answers on your own server, use Wyoming Piper instead. See [Hear spoken answers](#hear-spoken-answers). Until then you can choose **None**, but Home Assistant then stops speaking.
{.is-warning}

6. Click **Update**, or click **Create** if the assistant is new.

> **Info:** Speech to Text only listens. Without a voice, Home Assistant answers in text, and a voice device without a screen can stay silent. See [Hear spoken answers](#hear-spoken-answers).
{.is-info}

### Check that it works

1. Open the Home Assistant app on your phone.
2. Open **Assist** and choose your assistant.
3. Tap the microphone and ask for something simple, for example `Turn on the kitchen light`. Use the name of a light you have.

Your words show on the screen, and the light turns on.

> **Info:** In a web browser, the microphone only works when you open Home Assistant with an address that starts with `https://`. The browser blocks it on other addresses. Use the phone app instead.
{.is-info}

## Hear spoken answers

The Wyoming Piper app gives Home Assistant a voice. Like Speech to Text, it runs on your server's processor. It needs a dual-core or better processor, 1 GB of memory and 1 GB of free space.

> **Info:** Wyoming Piper may not have a voice in your language. For example, it has no Japanese voice. In that case, skip this whole section. Keep the voice your assistant already has, or leave **Text-to-speech** on **None** and get no spoken replies. Speech to Text still understands your commands.
{.is-info}

### Install Wyoming Piper

1. In HexOS, click **Apps** in the sidebar.
2. Search for `Wyoming Piper` and click it.
3. Click **Install**. If a message says that the app is experimental, click **Install** again.
4. Wait until the app is running.

The first start needs an internet connection, because the app downloads its first voice.

### Check its port

The app normally uses port `10200`. If another app already used that port, HexOS gave it a different one.

1. Open TrueNAS and sign in.
2. Click **Apps** in the sidebar, then click **wyoming-piper** in the list.
3. On the **Application Info** card, click **Edit**.
4. Find **Wyoming Port** and write down the number in **Port Number**.
5. Leave the screen without saving.

### Add the voice to Home Assistant

1. Follow the steps in [Add the app to Home Assistant](#add-the-app-to-home-assistant) again. This time, type the port of Wyoming Piper, normally `10200`.
2. Click **Settings** in the sidebar, then click **Voice assistants**.
3. Click your assistant.
4. In the **Text-to-speech** field, choose **piper**. It keeps answers on your own server.
5. Choose a language and a voice. `en_US` is American English and `en_GB` is British English.
   - If your language isn't in the list, set the **Text-to-speech** field back to the voice you had, or choose **None**. Click **Update** and skip the next two steps.
6. Make sure your server is connected to the internet. The app downloads each voice the first time you use it.
7. Click **Try voice** to hear it. The first time takes longer. Then click **Update**.

<details>
<summary> Speech-to-text and Text-to-speech in the assistant's settings </summary>

![Assistant settings with crispasr for Speech-to-text and piper for Text-to-speech](/features/apps/speech-to-text/assistant-voice-settings.png){.medium .framed}
</details>

After the download, the voice works without the internet.

## Change the language

> **Info:** If you use Wyoming Piper, it may not have a voice in the new language. For example, it has no Japanese voice. Speech to Text still understands your commands without one. If you choose **None** in the **Text-to-speech** field, you get no spoken replies.
{.is-info}

1. In HexOS, click **Apps**, then click **Speech to Text**.
2. Click the **Customize** tab. Next to **Language you speak**, click **Change**.
3. Choose the new language and click **Update**. Click **Update** again to confirm.
4. When the app is running again, open Home Assistant and click **Settings** > **Devices & services** > **Wyoming Protocol**.
5. Click the three dots next to **crispasr**, then click **Reload**.

<details>
<summary> The three dots next to crispasr </summary>

![Wyoming Protocol page listing crispasr and piper, each with a three-dot menu](/features/apps/speech-to-text/wyoming-services.png){.medium .framed}
</details>

6. Click **Settings** in the sidebar, then click **Voice assistants**, and click your assistant.
7. In the first **Language** field, under **Configuration**, choose the new language.
8. In the **Speech-to-text** field, choose **crispasr** again. Home Assistant sets it to **None** when the language changes.
9. If you use Wyoming Piper, look at the **Text-to-speech** field.
   - If Wyoming Piper has a voice in the new language, check that the field still shows **piper**. Home Assistant picks a voice for you. You can choose another one in the **Voice** field.
   - If it doesn't, choose another voice you already use, or **None**.
10. Click **Update**.

## If something doesn't work

### Home Assistant can't connect

- Check that the app is running in HexOS.
- Wait a few minutes after the first start. The app doesn't answer until the speech model is downloaded.
- Check the address. Type only the address, without `http://`.
- Check the port. For Speech to Text, see [Check the port](#check-the-port). For Wyoming Piper, see [Check its port](#check-its-port).

### The app keeps stopping

[Read the app's logs](/features/apps/install-scripts/advanced/debugging#read-app-logs). If they say **Speech to Text needs a processor with AVX2**, your processor can't run this app.

### crispasr isn't in the list

Home Assistant shows only the apps that understand the assistant's language. Check that the assistant and the app use the same language.

### It gets words wrong

Speak close to the microphone and lower other sounds, such as a TV. Give your devices short, clear names in Home Assistant.
