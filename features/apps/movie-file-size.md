---
title: Choose a movie file size
description: Choose how much space future DVD and HD Blu-ray movies use on your server.
published: false
isPublished: false
date: 2026-12-11T00:00:00.000Z
tags: apps, automatic ripping machine, movies
editor: markdown
dateCreated: 2026-12-11T00:00:00.000Z
---

# Choose a movie file size

The Automatic Ripping Machine app starts with **Original quality**. Choose **Smaller files** if you want to trade some picture quality for more space. The choice applies to movies you start ripping after you save it.

## Choose a file size

1. In the Command Deck, open **Apps**, then **Installed apps**. Click **Automatic Ripping Machine**.

2. Open **Customize**. Find **Movie file size**. Click **Run**. If you've used this action before, click **Re-run**.

   <details>
   <summary>Movie file size under Customize</summary>

   ![The Movie file size row and its Run button under Customize](/features/apps/movie-file-size/customize.png){.medium .framed}

   </details>

3. Click **Provide Input**.

   <details>
   <summary>Provide Input button</summary>

   ![The Provide Input button beside Movie file size](/features/apps/movie-file-size/provide-input.png){.medium .framed}

   </details>

4. Choose **Smaller files**, then click **Continue**. Your next eligible movie will use this setting.

   <details>
   <summary>Movie file size choices</summary>

   ![The menu showing Original quality and Smaller files](/features/apps/movie-file-size/choices.png){.medium .framed}

   </details>

To switch back, follow the same steps and choose **Original quality**. If HexOS asks you to run **Pre-configure Automatic Ripping Machine**, run that action under **Customize**, then return to **Movie file size**.

## What happens after a rip

For a standard DVD or HD Blu-ray movie, HexOS compresses the main feature into an H.264 video in an MKV file. It copies the audio tracks, subtitles and chapters. The server needs some working space for the second file. Encoding takes extra time after the drive finishes reading the disc. If the result would be larger, or the encode fails its checks, HexOS keeps the original.

UHD, HDR and 3D movies, TV episodes, extras and music keep their original quality. A disc with more than one long title, such as two cuts of the same movie, also keeps its original quality. A connected Radarr receives the finished movie and applies its usual import rules. Sonarr continues to receive episodes.

You can change the setting while a disc is ripping. That disc finishes with the setting it started with. Movies already in your library keep their existing files. If the Command Deck asks you to stop the app before an update, let the current rip and any compression finish first. Your saved choice carries over.

> **Warning:** Let compression finish before you stop or restart Automatic Ripping Machine. If the app stops while it compresses a movie, the original rip stays in the app's own folder inside Downloads. The movie isn't sent to Radarr.
{.is-warning}
