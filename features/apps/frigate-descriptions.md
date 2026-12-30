---
title: Describe camera events with Frigate and Ollama
description: Let Frigate write a sentence about each person or car your cameras spot, using your own graphics card.
published: true
date: 2026-12-30T00:00:00.000Z
tags: apps, frigate, ollama, local ai, cameras
editor: markdown
dateCreated: 2026-12-30T00:00:00.000Z
---

# Describe camera events with Frigate and Ollama

Frigate records your cameras and spots people, cars and other objects. When you connect it to Ollama, it also writes one short sentence about what it saw, for example "A woman walks across a wooden-floored room towards a window."

The AI model runs on your server's graphics card. Your camera pictures aren't sent to an online service.

## Before you start

- **Frigate 0.18 or later**, installed from HexOS, with at least one camera set up.
- **Ollama**, installed from HexOS, with a model that can read pictures, such as Qwen 3.5.
- **A graphics card that Ollama can use.** See [Graphics cards for Local AI](/features/apps/local-ai-graphics-cards).

## Connect Frigate to Ollama

If Ollama is already on your server when you install Frigate, the install window shows **Connect to Ollama** already selected. Leave it selected and finish the installation.

If both apps are already installed:

1. In HexOS, click **Apps** in the sidebar, then click Frigate.
2. Click the **Connections** tab.
3. Next to **Connect to Ollama**, click **Connect**.

Your cameras keep recording while HexOS connects the apps. Your other Frigate settings stay as they are.

If Frigate already uses another AI for descriptions, HexOS leaves it alone.

## Read the descriptions

1. Open Frigate and sign in.
2. Click **Explore** in the sidebar.
3. Click a picture. The sentence is under **Description**.

A description appears a few seconds after the person or car has left the picture. With many busy cameras it can take longer. Events from before you connected the apps don't get one.

> **Info:** The model can be wrong. Look at the recording before you rely on a description.
{.is-info}

## Turn descriptions off

1. In Frigate, open **Settings**.
2. Under **Global configuration**, click **Objects**.
3. At the bottom of the page, open **Advanced Settings**, then open **GenAI object config**.
4. Turn off **Enable GenAI**, then click **Save**.

HexOS doesn't turn descriptions back on after that. To use them again, turn on the same setting.

## Troubleshooting

### New events have no description

- Check that Ollama is running in HexOS. Frigate skips descriptions while Ollama is stopped, and starts again with new events when Ollama is back.
- Check that **Enable GenAI** is on in Frigate.

### HexOS says Frigate needs a model that can read pictures

The model you chose in Ollama only reads text, or it runs online. Open Ollama in HexOS, choose a model that can read pictures, then connect Frigate again.

### Cameras skip frames

This can happen when Frigate spots objects on the same Intel graphics card that Ollama uses. In Frigate's settings, change the detector's device from `GPU` to `CPU`.
