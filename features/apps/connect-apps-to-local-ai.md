---
title: Connect Home Assistant and Paperless-ngx to Local AI
description: Let Home Assistant and Paperless-ngx use the AI model that runs on your own server.
published: true
date: 2026-12-26T00:00:00.000Z
tags: apps, local ai, ollama, home assistant, paperless-ngx
editor: markdown
dateCreated: 2026-12-26T00:00:00.000Z
---

# Connect Home Assistant and Paperless-ngx to Local AI

This page shows you how to connect two apps to the AI model on your server. Home Assistant can then answer questions about your home and control your devices. Paperless-ngx can suggest a title, tags and a sender for your documents.

Your questions and documents go to your own server. They don't go to an online AI service.

## Before you start

Local AI means an AI model that runs on your server's graphics card. An app called Ollama runs the model. These steps work with the Ollama app and with HexOS Compute, because both answer at the same address.

> **Requirement:** Local AI must already work on your server. Open Hexi and ask it a short question. If Hexi answers, you are ready.
{.is-success}

> **Warning:** Local AI has no sign-in. Any device on your home network can use its address. With the Ollama app, such a device can also add and delete models. With HexOS Compute, it can only use the models you have. Never forward this port on your router or open it to the internet. Your questions and documents travel over your home network without encryption.
{.is-warning}

You need three things. Write them down before you start.

| What | Where to find it |
|---|---|
| **The address of Local AI** | Your server's address on your home network, with `http://` in front of it and `:30068` after it. If your server's address is `192.168.1.50`, type `http://192.168.1.50:30068`. Yours is different. The number `30068` is the usual port. If you changed it, see [Find the port](#find-the-port). |
| **The name of the model** | In HexOS, open **Settings** > **Hexi settings**. The name is next to **Model**. |
| **The context window** | On the same screen, next to **Context window**. This is how much text the model can work with at once. |

> **Info:** Do you use HexOS Compute? Always type `16384`, even if **Hexi settings** shows another size or **Not known yet**. HexOS Compute runs models at 16K tokens. The size on that screen belongs to the Ollama app, which is stopped while HexOS Compute runs.
>
> To check, click **Apps**, then click **Installed apps**. If **Ollama** shows **Stopped** and Hexi still answers, you use HexOS Compute.
{.is-info}

If you don't use HexOS Compute, use the size HexOS shows. Home Assistant and Paperless-ngx need the context window as a full number:

| HexOS shows | Type this |
|---|---|
| **8K tokens** | `8192` |
| **16K tokens** | `16384` |
| **32K tokens** | `32768` |

If HexOS shows another size, multiply it by 1024.

If you don't use HexOS Compute and HexOS shows **Not known yet**, choose a size first. Start the Ollama app if it is stopped. Then open **Hexi settings**, click **Not known yet** and choose a size. Use that size here.

> **Tip:** Use the same number in every app. When two apps ask for different sizes, Ollama has to load the model again each time you change between them, and you wait longer for answers.
{.is-tip}

### Find the port

Most servers use port `30068`. You only need these steps if you changed the port of the Ollama app, or if an app can't connect.

1. Open TrueNAS and sign in.
2. Click **Apps** in the sidebar, then click **ollama** in the list.
3. On the **Application Info** card, click **Edit**.
4. Find **API Port** and read the number in **Port Number**.
5. Leave the screen without saving.

If the number isn't `30068`, use your number in every address on this page.

## How long answers take

The first answer is the slowest, because the model has to load. It can take a minute, and several minutes on a slower server. Later answers are usually faster. The time depends on your graphics card, your processor and the size of the model.

## Connect Home Assistant

You make three changes. First you connect Home Assistant to Local AI. Then you choose the model. Then you add an assistant you can talk to.

### Add Ollama to Home Assistant

1. Open Home Assistant and sign in with an administrator account.
2. Click **Settings** in the sidebar, then click **Devices & services**.
3. Click **Add integration**.

<details>
<summary> Add integration button </summary>

![home-assistant-add-integration.png](/features/apps/connect-apps-to-local-ai/home-assistant-add-integration.png){.medium .framed}
</details>

4. Type `ollama` in the search field, then click **Ollama** in the list.

<details>
<summary> Ollama in the search results </summary>

![home-assistant-search-ollama.png](/features/apps/connect-apps-to-local-ai/home-assistant-search-ollama.png){.medium .framed}
</details>

5. Type the address of Local AI in the **URL** field. Leave **API key** empty.

<details>
<summary> The address of Local AI in the URL field </summary>

![home-assistant-ollama-url.png](/features/apps/connect-apps-to-local-ai/home-assistant-ollama-url.png){.medium .framed}
</details>

6. Click **Submit**. When Home Assistant shows **Success**, click **Finish**.

### Choose the model

1. On the **Devices & services** screen, click **Ollama**.
2. Click **Add conversation agent**. A conversation agent is the part of Home Assistant that answers you.
3. Type a name in the **Name** field, for example `Local AI`.
4. Click the **Model** field. Search for the name of your model and click the one that ends in **(downloaded)**.

<details>
<summary> A model marked as downloaded </summary>

![home-assistant-downloaded-model.png](/features/apps/connect-apps-to-local-ai/home-assistant-downloaded-model.png){.medium .framed}
</details>

> **Warning:** Home Assistant first shows a model that may not be on your server. Always choose one marked **(downloaded)**. Any other choice starts a large download or shows an error.
{.is-warning}

5. Click the **Device control** checkbox if you want the assistant to control your devices. It can then turn on lights, for example. Without it, the AI model can't see or control your devices.
6. Type your number in the **Context window size** field.

<details>
<summary> Device control and Context window size </summary>

![home-assistant-agent-settings.png](/features/apps/connect-apps-to-local-ai/home-assistant-agent-settings.png){.medium .framed}
</details>

7. Click **Submit**, then click **Finish**.

### Add the assistant

1. Click **Settings** in the sidebar, then click **Voice assistants**.
2. Click **Add assistant**.
3. Type a name in the **Name** field, for example `Local AI`.
4. Click the **Conversation agent** field and choose the name you gave your conversation agent.

<details>
<summary> Conversation agent in the Add assistant dialog </summary>

![home-assistant-add-assistant.png](/features/apps/connect-apps-to-local-ai/home-assistant-add-assistant.png){.medium .framed}
</details>

5. Click **Create**.

### Check that Home Assistant works

1. On the **Voice assistants** screen, click the three dots next to your new assistant.
2. Click **Start conversation**.

<details>
<summary> Start conversation in the assistant's menu </summary>

![home-assistant-start-conversation.png](/features/apps/connect-apps-to-local-ai/home-assistant-start-conversation.png){.medium .framed}
</details>

3. Type `Write a one-sentence good morning message for my family` and press Enter.

Three dots show while the model works. If an answer comes back, Home Assistant is using Local AI.

<details>
<summary> An answer from Local AI </summary>

![home-assistant-answer.png](/features/apps/connect-apps-to-local-ai/home-assistant-answer.png){.medium .framed}
</details>

> **Info:** Home Assistant answers simple commands by itself, such as `Turn on the bed light`. It sends the rest to Local AI. A simple command that works doesn't show that Local AI works.
{.is-info}

> **Warning:** With **Device control** on, the assistant can control every device in the **Expose** tab. AI models make mistakes. Open the **Expose** tab and remove devices you don't want it to control. A shorter list also gives faster answers.
{.is-warning}

## Connect Paperless-ngx

1. Open Paperless-ngx and sign in with an administrator account.
2. Click **Configuration** in the sidebar, then click the **AI Settings** tab.
3. Turn on **AI Enabled**.
4. Fill in these fields. Leave the other fields empty.

| Field | What to type |
|---|---|
| **LLM Backend** | Choose **ollama**. |
| **LLM Model** | The name of your model, exactly as HexOS shows it. |
| **LLM Endpoint** | The address of Local AI, for example `http://192.168.1.50:30068`. |
| **LLM Context Size** | Your context window number, for example `16384`. |
| **LLM Request Timeout** | `1800` |

<details>
<summary> AI Settings with every field filled in </summary>

![paperless-ai-settings.png](/features/apps/connect-apps-to-local-ai/paperless-ai-settings.png){.medium .framed}
</details>

5. Click **Save**.

> **Info:** **LLM Request Timeout** is how many seconds Paperless-ngx waits for an answer. Without a number, it stops after 120 seconds. That can be too short on a slower server. `1800` gives it 30 minutes.
{.is-info}

### Check that Paperless-ngx works

1. Click **Documents** in the sidebar and open a document.
2. Click **Suggest**.

<details>
<summary> Suggest button on a document </summary>

![paperless-suggest-button.png](/features/apps/connect-apps-to-local-ai/paperless-suggest-button.png){.medium .framed}
</details>

3. Wait for the answer. A number on **Suggest** tells you how many suggestions there are.
4. Look under **Title** and **Date created**. Click a suggestion there to use it.
5. Click the arrow next to **Suggest** to see new tags, document types and correspondents. A correspondent is the person or company the document is from. Click one to use it.

<details>
<summary> Suggestions for a document </summary>

![paperless-suggestions.png](/features/apps/connect-apps-to-local-ai/paperless-suggestions.png){.medium .framed}
</details>

6. Check the fields, then click **Save**. AI models make mistakes, so check names and dates against the document.

## If it doesn't work

| What you see | What to do |
|---|---|
| Home Assistant can't connect | Check the address. It starts with `http://` and ends with `:` and the port, usually `:30068`. If it still fails, [check the port](#find-the-port). Then check that Hexi answers. If Hexi doesn't answer either, Local AI isn't running. |
| **Model downloading failed** in Home Assistant | Choose a model marked **(downloaded)**. |
| **AI backend request timed out.** in Paperless-ngx | Check that **LLM Request Timeout** is `1800`, then click **Suggest** again. |
| Paperless-ngx shows another error | Check that **LLM Model** is exactly the name HexOS shows. |
| Answers are slow every time | Check that both apps use the same context window number, the one from [Before you start](#before-you-start). |
| It stopped working after you changed the model in HexOS | Choose the new model in Home Assistant, and type its name in **LLM Model** in Paperless-ngx. |

> **Help:** If it still doesn't work, ask in the [HexOS Discord](https://discord.gg/fCW2htvYdz).
{.is-troubleshooting}

## Good to know

- Local AI answers Hexi and your apps with the same graphics card. When several ask at once, each one can wait longer.
- We tested these steps with Home Assistant 2026.12.3 and Paperless-ngx 3.6.3. Other versions can look different.
