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

- **Mealie**, installed from HexOS and up to date.
- **Ollama**, installed from HexOS, with a model that can read pictures, such as Qwen 3.5.
- **A graphics card that Ollama can use.** See [Graphics cards for Local AI](/features/apps/local-ai-graphics-cards).

## Connect Mealie to Ollama

If Ollama is already on your server when you install Mealie, the install window shows **Connect to Ollama** already selected. Leave it selected and finish the installation.

If both apps are already installed:

1. In HexOS, click **Apps** in the sidebar, then click Mealie.
2. Click the **Connections** tab.
3. Next to **Connect to Ollama**, click **Connect**.

Mealie doesn't restart, and your recipes stay as they are. If Mealie already uses another AI, HexOS leaves it alone.

When you choose another model for Ollama in HexOS, Mealie follows by itself.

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
2. Under **AI Provider Settings**, clear **Default Provider** and **Image Provider**.
3. Click **Update** below these settings.

Leave the **HexOS** provider in the list. If you delete it, HexOS adds it again the next time you choose another model for Ollama.

## Troubleshooting

### HexOS says Mealie needs a model that can read pictures

The model you chose in Ollama only reads text, or it runs online. Open Ollama in HexOS, choose a model that can read pictures, then connect Mealie again.

### Mealie can't create a recipe from the photo

- Check that Ollama is running in HexOS.
- Take the photo again in good light, with the whole recipe in the picture.
- Choose a larger model in Ollama if your graphics card has room for it.
