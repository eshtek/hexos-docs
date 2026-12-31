---
title: Add add-ons to a Minecraft Bedrock server
description: Put add-ons and worlds you downloaded onto your Minecraft Bedrock server.
published: true
date: 2026-12-23T00:00:00.000Z
tags: apps
editor: markdown
dateCreated: 2026-12-23T00:00:00.000Z
---

# Add add-ons to a Minecraft Bedrock server

Add-ons change how Minecraft looks and plays. This page shows you how to put them on your server. HexOS reads the files you downloaded and does the rest.

Players don't need to install anything first. If Minecraft asks them to download packs when they join, they should agree.

## Before you start

- Your server must be **Minecraft Server (Bedrock)**. Mods for Java Minecraft don't work on it.
- Use a computer or phone on the same home network as your HexOS server.
- Download the add-on. You don't need to open, unzip, or rename the files.

Files that work end in `.mcaddon`, `.mcpack`, `.mcworld`, or `.zip`. A folder downloaded from Google Drive is a `.zip` file, and it works too.

## Install an add-on

1. Click **Arcade** in the menu.
2. Click your Minecraft Bedrock server.
3. Click the **Add-ons** tab.
4. Click **Add add-ons**.

<details>
<summary> The Add-ons tab </summary>

![add-ons-tab.png](/features/apps/minecraft-bedrock-add-ons/add-ons-tab.png){.medium .framed}
</details>

5. Drag your files into the box, or click the box and choose them.

<details>
<summary> The box for your files </summary>

![drop-files.png](/features/apps/minecraft-bedrock-add-ons/drop-files.png){.medium .framed}
</details>

6. Read the list. Each add-on says what will happen to it.

<details>
<summary> An add-on that is ready to install </summary>

![ready-to-install.png](/features/apps/minecraft-bedrock-add-ons/ready-to-install.png){.medium .framed}
</details>

7. Click **Install and restart**.

> **Warning:** Players are disconnected while the server restarts. They can join again after about a minute.
{.is-warning}

The add-on is ready when it appears in the list on the **Add-ons** tab.

<details>
<summary> An installed add-on </summary>

![installed.png](/features/apps/minecraft-bedrock-add-ons/installed.png){.medium .framed}
</details>

> **Info:** HexOS keeps a copy of your world before it changes the add-ons. If the server doesn't start with a new add-on, HexOS takes that add-on out and starts the server again.
{.is-info}

## If an add-on needs a second file

Many add-ons come as two files. One file changes how the game plays, and the other changes how it looks. If one is missing, you see **This add-on needs a second file, usually its resource pack. Add that file too.**

<details>
<summary> An add-on that is missing a file </summary>

![needs-second-file.png](/features/apps/minecraft-bedrock-add-ons/needs-second-file.png){.medium .framed}
</details>

Go back to the page where you downloaded the add-on and download the other file. Then add it to the same box.

## Add a world and its add-ons together

Some worlds need add-ons to work. Put the world file and all of its add-on files in the box together.

<details>
<summary> A world with its add-ons </summary>

![world-with-add-ons.png](/features/apps/minecraft-bedrock-add-ons/world-with-add-ons.png){.medium .framed}
</details>

HexOS adds it as a new world and switches your server to it. Your current world is kept. To go back to it, open the **Worlds** tab.

## Turn an add-on off

1. Open the **Add-ons** tab.
2. Click the switch next to the add-on.
3. Click **Restart now**.

<details>
<summary> An add-on that is turned off </summary>

![turned-off.png](/features/apps/minecraft-bedrock-add-ons/turned-off.png){.medium .framed}
</details>

The files stay on your server. Click the switch again to turn the add-on back on.

## Remove an add-on

1. Open the **Add-ons** tab.
2. Click the three dots next to the add-on, then click **Remove**.
3. Click **Remove** again to confirm.
4. Click **Restart now**.

<details>
<summary> Removing an add-on </summary>

![remove.png](/features/apps/minecraft-bedrock-add-ons/remove.png){.medium .framed}
</details>

> **Warning:** Blocks and creatures that came from the add-on disappear from your world when it is removed or turned off.
{.is-warning}

## If something doesn't work

| What you see | What to do |
|---|---|
| **This file is made for Java Minecraft. This server runs Bedrock.** | Look for a Bedrock version of the add-on. |
| **No Minecraft add-on or world was found in this file.** | Download the file again. If you see the same message, the file isn't an add-on. |
| **Another version of this add-on is already installed. Remove that one first.** | Remove the old version, then add the new one. |
| **This add-on needs Minecraft** and a version number | Change the Minecraft version on the **Server** tab, then add the add-on again. |
| **These files are too big for the server** | Free some space on your server, then try again. One upload can hold up to 50,000 files and 500 packs. If yours has more, add fewer files at a time. |
| **The world couldn't be backed up, so nothing was changed** | Free some space on your server or turn on restore points, then try again. |
