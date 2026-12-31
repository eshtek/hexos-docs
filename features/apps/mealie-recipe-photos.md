---
title: Read recipe photos with Mealie and Ollama
description: Let Mealie turn a photo of a recipe into a recipe you can edit, using your own graphics card.
published: true
date: 2026-12-30T00:00:00.000Z
tags: apps, mealie, ollama, local ai, recipes
editor: markdown
dateCreated: 2026-12-30T00:00:00.000Z
---

# Read recipe photos with Mealie and Ollama

Mealie keeps your recipes. When you connect it to Ollama, you can upload a photo of a recipe card or a cookbook page, and Mealie turns it into a recipe you can edit.

The AI model runs on your server's graphics card. Your photos aren't sent to an online service.

## Before you start

- **Mealie 3.33 or later**, and a Mealie user who can open **Group Settings**.
- **Ollama**, installed from HexOS, with a model that can read pictures, such as Qwen 3.5.
- **A graphics card that Ollama can use.** See [Graphics cards for Local AI](/features/apps/local-ai-graphics-cards).

You also need two things. Write them down before you start.

| What | Where to find it |
|---|---|
| **The address of Ollama** | `http://`, your server's address on your home network, then `:30068/v1`. If your server's address is `192.168.1.50`, use `http://192.168.1.50:30068/v1`. The number `30068` is the usual port. To check yours, see [Find the port](#find-the-port). |
| **The name of the model** | In HexOS, click **Apps**, then click **Installed apps** and open **Ollama**. Click the **Settings** tab. The name is under **Model**. If no name is there, click **Change** next to **Model** and open the list. Use a name marked **Installed**, then close the window without saving. |

> **Warning:** Ollama has no sign-in. Any device on your home network can use it. Never forward its port on your router or open it to the internet.
{.is-warning}

### Find the port

Most servers use port `30068`. Follow these steps if you changed the port, or if Mealie can't connect.

1. Open TrueNAS and sign in.
2. Click **Apps** in the sidebar, then click **ollama** in the list.
3. On the **Application Info** card, click **Edit**.
4. Find **API Port** and read the number in **Port Number**.
5. Leave the screen without saving.

If the number isn't `30068`, use your number in the address.

## Connect Mealie to Ollama

1. Open Mealie and sign in.
2. Click your name at the top left, then click **Group Settings**.
3. Under **AI Provider Settings**, write down what **Default Provider** and **Image Provider** show now, even if they are empty. You need this if you turn Ollama off later.
4. Click **Create Provider**.
5. Fill in these fields:

| Field | What to type |
|---|---|
| **Provider Name** | `Ollama` |
| **Model** | The name of the model, exactly as Ollama's **Settings** tab shows it. For example, `qwen3.5:9b-q4_K_M`. |
| **API Key** | `ollama`. Ollama doesn't use a key, but Mealie needs something here. |
| **Base URL** | The complete address of Ollama that you wrote down, from `http://` to `/v1`. See [Before you start](#before-you-start) for how to look it up. |
| **Request Timeout (seconds)** | `600` |

6. Click **Test Connection** and wait. This can take a few minutes. When the address and the model are right, Mealie shows **Connection successful** and **Supports images**. If it shows something else, keep this window open and see [Troubleshooting](#troubleshooting).
7. Click **Create** to save the provider. **Ollama** now shows under **Providers**.
8. Under **AI Provider Settings**, choose **Ollama** as the **Default Provider** and as the **Image Provider**.
9. Click **Update** below these settings.

### After you change the model

Mealie doesn't follow a model change in HexOS. Each time you choose another model for Ollama, change it in Mealie too:

1. In HexOS, open **Ollama**, click the **Settings** tab and write down the new name under **Model**.
2. In Mealie, click your name at the top left, then click **Group Settings**.
3. Under **Providers**, click **Edit** next to **Ollama**.
4. Type the new name under **Model**. Leave **API Key** blank.
5. Click **Test Connection** and wait for **Connection successful** and **Supports images**.
6. Click **Update** to save the provider.

## Read a photo

1. Open Mealie and sign in.
2. Click **Create**, then click **Import with AI**.
3. Click **Upload files** and choose one or more photos of the recipe.
4. Click **Create** at the bottom of the page and wait.
5. Check every ingredient against the photo, and correct what is wrong or missing.

One photo can take a few minutes, because many models think before they answer.

> **Warning:** The model can misread an amount or leave out ingredients, especially with handwriting. Compare the recipe with the photo before you cook.
{.is-warning}

## Turn it off

1. In Mealie, click your name at the top left, then click **Group Settings**.
2. Under **AI Provider Settings**, set **Default Provider** and **Image Provider** back to what you wrote down before you connected Ollama. If one was empty, clear it.
3. Click **Update** below these settings.

## Troubleshooting

### The test says Connection failed

- Check that Ollama is running in HexOS.
- Check that the address starts with `http://` and ends with `/v1`.
- Check the port. See [Find the port](#find-the-port).
- Check that the model's name is the same as on Ollama's **Settings** tab in HexOS, including the part after the colon.

### The test says the model is text-only

Mealie shows **Text-only, can't be your image provider**. The model can't read pictures. Choose one that can in HexOS and write down its name. What you do next in Mealie depends on the window that is open:

- **You are still creating the provider.** Stay in the same window. Type the new name under **Model**, click **Test Connection** again, and go on with **Create** when Mealie shows **Supports images**.
- **The provider already exists.** Follow [After you change the model](#after-you-change-the-model).

### Mealie can't create a recipe from the photo

- Check that Ollama is running in HexOS.
- Take the photo again in good light, with the whole recipe in the picture.
- Choose a larger model for Ollama in HexOS if your graphics card has room for it. Then change the model in Mealie and save the provider. See [After you change the model](#after-you-change-the-model).
