---
title: Describe camera events with Frigate and Ollama
description: Let Frigate write a short description of what your cameras spot, using your own graphics card.
published: true
date: 2026-12-31T00:00:00.000Z
tags: apps, frigate, ollama, local ai, cameras
editor: markdown
dateCreated: 2026-12-30T00:00:00.000Z
---

# Describe camera events with Frigate and Ollama

Frigate watches your cameras and spots people, cars and other objects. When you connect it to Ollama, it can also write what it saw, for example "A small red car is driving on a road."

The AI model runs on your server's graphics card. With a model that runs on your server, your camera pictures aren't sent to an online service.

You set this up in Frigate's own settings. There are two parts: you add Ollama, then you turn on descriptions.

## Before you start

- **Frigate 0.18 or later**, with at least one camera set up. Update Frigate first if yours is older.
- **A Frigate admin sign-in.** Only an admin can change these settings.
- **Ollama**, installed from HexOS, with a model that can read pictures, such as Qwen 3.5. Don't choose a cloud model, because it sends your pictures to an online service.
- **A graphics card that Ollama can use.** See [Graphics cards for Local AI](/features/apps/local-ai-graphics-cards).

You also need two things. Write them down before you start.

| What | Where to find it |
|---|---|
| **The address of Ollama** | `http://`, your server's address on your home network, then `:30068`. If your server's address is `192.168.1.50`, use `http://192.168.1.50:30068`. Don't add `/v1` at the end. The number `30068` is the usual port. To check yours, see [Find the port](#find-the-port). |
| **The name of the model** | In HexOS, click **Apps**, then click **Installed apps** and open **Ollama**. Click the **Settings** tab. The name is under **Model**. If no name is there, click **Change** next to **Model** and open the list. Use a name marked **Installed**, then close the window without saving. |

> **Warning:** Ollama has no sign-in. Any device on your home network can use it. Never forward its port on your router or open it to the internet.
{.is-warning}

### Find the port

Most servers use port `30068`. Follow these steps if you changed the port, or if Frigate can't connect.

1. Open TrueNAS and sign in.
2. Click **Apps** in the sidebar, then click **ollama** in the list.
3. On the **Application Info** card, click **Edit**.
4. Find **API Port** and read the number in **Port Number**.
5. Leave the screen without saving.

If the number isn't `30068`, use your number in the address.

## Add Ollama in Frigate

1. Open Frigate and sign in as an admin.
2. Click the gear icon at the bottom left, then click **Settings**.
3. Click **Enrichments**, then click **Generative AI**.
4. Click **Add**.
5. Fill in these fields. Leave the other fields empty.

| Field | What to enter |
|---|---|
| **Provider name** | `ollama`. You can't change this name after you save. |
| **Provider** | Choose **ollama**. The list starts on **openai**. |
| **Base URL** | The address of Ollama that you wrote down. |

6. Click the button with two round arrows next to **Model**. When Ollama answers, Frigate shows **Successfully fetched model list**. If it shows something else, see [Troubleshooting](#troubleshooting).

<details>
<summary> Ollama answered </summary>

![refresh-models.png](/features/apps/frigate-descriptions/refresh-models.png){.medium .framed}
</details>

7. Click **Select or enter a model…** and choose the model you wrote down.
8. Under **Roles**, turn on **Descriptions**. Leave the others off. If you can't turn it on, see [If you already use another AI](#if-you-already-use-another-ai).
9. Click **Save**. Frigate shows **Settings saved successfully**.

<details>
<summary> Example: a model chosen and Descriptions turned on </summary>

![descriptions-role.png](/features/apps/frigate-descriptions/descriptions-role.png){.medium .framed}
</details>

The model in this picture is only an example. Choose the one you wrote down.

> **Info:** The model list only shows that Ollama answers. It doesn't show which models can read pictures. The test below checks that.
{.is-info}

## Turn on descriptions

1. In Frigate's **Settings**, click **Global configuration**, then click **Objects**.
2. At the bottom of the page, click **Advanced Settings**, then click **GenAI object config**.
3. Turn on **Enable GenAI**.
4. Click **Save**.

<details>
<summary> Enable GenAI turned on </summary>

![enable-genai.png](/features/apps/frigate-descriptions/enable-genai.png){.medium .framed}
</details>

You don't have to restart Frigate. Sometimes the page shows the old setting again after you save. Refresh the page in your browser to see what Frigate saved.

## Test a description

You can test with something Frigate has already spotted.

1. In Frigate, click the magnifying glass icon on the left (**Explore**).
2. Click a picture.
3. Next to **Description**, click the stars icon (**Regenerate**).
4. Click **Regenerate from Thumbnails** and wait. The new text shows under **Description**. It replaces any description that was there.

<details>
<summary> Ask for a description </summary>

![regenerate-menu.png](/features/apps/frigate-descriptions/regenerate-menu.png){.medium .framed}
</details>

<details>
<summary> The finished description </summary>

![finished-description.png](/features/apps/frigate-descriptions/finished-description.png){.medium .framed}
</details>

If the text matches the picture, this one request worked. It doesn't show yet that Frigate writes descriptions by itself. To check that:

1. Wait until a camera spots something new, such as a person or a car, and it has left the picture.
2. Open the new picture in **Explore**. Don't click **Regenerate**.
3. Wait a few minutes, then refresh the page and look under **Description**.

If there is text, Frigate wrote it by itself. If it's still empty, see [New descriptions stay empty](#new-descriptions-stay-empty).

> **Warning:** The model can be wrong. Look at the recording before you rely on a description.
{.is-warning}

## Settings you already have

### Your own prompts

A prompt is the text that tells the model what to write. Adding Ollama and turning on descriptions doesn't change your prompts.

Frigate's own prompt asks what the person or car might be planning to do. If you prefer one short sentence, open **GenAI object config** again and replace the text in **Caption prompt**. The example on this page used:

`Describe the {label} in one short sentence. Say what it looks like and what it is doing.`

### If you already use another AI

Only one AI provider can have the **Descriptions** role. If another provider has it, you can't turn on **Descriptions** under **ollama**. The switch is disabled. In the picture below, it looks paler than the other two switches, which are only turned off.

<details>
<summary> Another provider has the Descriptions role </summary>

![role-in-use.png](/features/apps/frigate-descriptions/role-in-use.png){.medium .framed}
</details>

To use Ollama instead, turn off **Descriptions** under the other provider, turn it on under **ollama**, then click **Save**. The other provider keeps its other settings. If you use Frigate's review summaries, they move to Ollama too.

### Cameras with their own setting

A camera can have its own **Enable GenAI** setting. That camera doesn't follow the setting under **Global configuration**. To change it:

1. In **Settings**, click **Camera configuration** and choose the camera at the top right.
2. Click **Objects**, then **Advanced Settings**, then **GenAI object config**.
3. Turn **Enable GenAI** on or off, then click **Save**.

## After you change the model

Frigate doesn't follow a model change in HexOS. Each time you choose another model for Ollama, change it in Frigate too:

1. In HexOS, open **Ollama**, click the **Settings** tab and write down the new name under **Model**.
2. In Frigate's **Settings**, click **Enrichments**, then click **Generative AI**.
3. Click the button with two round arrows next to **Model**.
4. Click the old model name and choose the new one.
5. Click **Save**, then [test a description](#test-a-description).

## Turn it off

1. In Frigate's **Settings**, click **Global configuration**, then click **Objects**.
2. Click **Advanced Settings**, then click **GenAI object config**.
3. Turn off **Enable GenAI**, then click **Save**.
4. If a camera has its own setting, turn it off there too. See [Cameras with their own setting](#cameras-with-their-own-setting).

Descriptions that Frigate already wrote stay. You can leave Ollama under **Generative AI** for later.

## Troubleshooting

### Frigate says No models returned

- Check that Ollama is running in HexOS.
- Check that the address starts with `http://` and doesn't end with `/v1`.
- Check the port. See [Find the port](#find-the-port).
- Check that **Provider** is **ollama**.

### The description stays empty

Frigate doesn't show an error on this screen when a description fails. Check these things:

- Ollama is running in HexOS.
- The model can read pictures, and its name in Frigate is the same as in HexOS.
- The model is fast enough. Frigate stops waiting after two minutes. If your graphics card is slow or busy, choose a smaller model in HexOS, then follow [After you change the model](#after-you-change-the-model).

### New descriptions stay empty

If **Regenerate from Thumbnails** works but Frigate doesn't write a description for something new, check these things:

- The camera can have its own **Enable GenAI** setting that is turned off. See [Cameras with their own setting](#cameras-with-their-own-setting).
- Frigate stops waiting after two minutes, so a slow model leaves the description empty. If your graphics card is slow or busy, choose a smaller model in HexOS, then follow [After you change the model](#after-you-change-the-model).

### There is no stars icon next to Description

- Check that **Enable GenAI** is on, also for that camera. See [Cameras with their own setting](#cameras-with-their-own-setting).
- Wait until the person or car has left the picture. The icon only shows after that.

### Frigate says a role is assigned to both providers

Two providers can't have the same role. Under **Roles**, turn on **Descriptions** for **ollama** only, and turn it off for the other provider. See [If you already use another AI](#if-you-already-use-another-ai).
