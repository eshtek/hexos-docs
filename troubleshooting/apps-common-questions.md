---
title: Common questions about apps
description: Short answers to questions people often ask HexOS support about apps, updates, folders and backups.
published: true
isPublished: true
date: 2026-12-18T08:00:00.000Z
tags: apps, troubleshooting
editor: markdown
dateCreated: 2026-12-11T00:00:00.000Z
---

# Common questions about apps

This page answers questions that people often ask HexOS support about apps. Each answer says what is happening and what is safe to do next.

> **Warning:** Do not uninstall an app or delete its folders to fix a problem unless HexOS support asks you to. Deleting a folder removes the files in it. Keep the app and its folders in place while you check the error or contact HexOS support.
{.is-warning}

## How do you find an app's local web port when away from home?

When another app asks for a port to connect to a web interface on your server, use the number shown in the installed app's details. You can look it up from home or away.

1. In the Command Deck, click **Apps**, then click **Installed apps**.

<details>
<summary> The Installed apps button in Apps </summary>

![Installed apps button](/apps-common-questions/installed-apps-link.png){.small .framed}

</details>

2. Click the app you want to connect to.

<details>
<summary> HandBrake in the installed apps list </summary>

![HandBrake in the installed apps list](/apps-common-questions/installed-app.png){.small .framed}

</details>

3. Read **Local web port** in the app details. If you see **Local web ports**, use the number beside the web page you want.

<details>
<summary> HandBrake shows its local web port in its details </summary>

![HandBrake details with the local web port](/apps-common-questions/local-web-port.png){.medium .framed}

</details>

Use the number from your own server. **Launch** can open an Anywhere address when you are away. Looking up the port does not turn on remote access. The field only appears when HexOS can read the app's details and identify a local web page.

## Palworld respawn settings

In **Arcade**, open Palworld, click **Settings** and search for `respawn`. **Player respawn delay** sets the starting wait in seconds after a player dies. **Resource respawn time** controls how quickly trees and rocks return.

If you see only **Resource respawn time**, leave it unchanged. Arcade shows **Player respawn delay** only when it can read that value from your server.

<details>
<summary>Palworld settings for players and resources</summary>

![The search results show a player delay of 0 seconds and a separate setting for resources.](/apps-common-questions/player-and-resource.png){.medium .framed}

</details>

For a one-second delay, enter `1` in **Player respawn delay**. Enter `0` to remove the starting delay. Clearing the search keeps your edits. **Reset changes** discards all unsaved edits, including ones hidden by the search.

<details>
<summary>A one-second delay with changes pending</summary>

![Player respawn delay set to 1 with Reset changes and Save and restart below it.](/apps-common-questions/player-delay.png){.medium .framed}

</details>

**Save and restart** interrupts play on a running server. If the server is stopped, **Save** applies the change the next time it starts.

## Does resetting app curation move or delete my files?

No. A curation is the set of settings HexOS prepares for an app. **Reset App Curation** applies the newest HexOS settings to the app. It does not move, copy or delete files.

The reset can replace settings you changed in TrueNAS. By default, the app keeps the folders it uses now.

To open the reset:

1. In the Command Deck, click **Apps**, then click the app.
2. Click the **Customize** tab, then click **Reset** beside **App curation**.

<details>
<summary> Reset beside App curation on the Customize tab </summary>

![customize-reset-curation.png](/apps-common-questions/customize-reset-curation.png){.medium .framed}
</details>

3. Read the dialog. You can close it here without changing anything. To apply the changes, click **Reset App Curation**. For an app that asks setup questions, the button reads **Update** instead.

<details>
<summary> The reset dialog with the folder option unchecked </summary>

![reset-curation-dialog.png](/apps-common-questions/reset-curation-dialog.png){.medium .framed}
</details>

The two screenshots show Sonarr. On another app, the button and the folder option can differ as described here.

If the app uses folders that are not the HexOS defaults, the dialog shows a box that starts with **Also reset** and names your app.

- **Box unchecked:** the app keeps its current folders. This is the safe choice when your files are in those folders. The exception is a folder location that you turned off in HexOS: the app stops using that folder, and its files stay where they are.
- **Box checked:** the app starts using the HexOS default folders and volumes. If a folder changes, its files stay in the old folder, and the app no longer sees them. HexOS does not copy them to the new folder.

> **Tip:** If you are not sure, leave the box unchecked. You can ask HexOS support before you change which folders an app uses.
{.is-tip}

## Will resetting app curation move my Immich photos?

No. **Reset App Curation** never moves photos.

On a new Immich install from HexOS, the photos and videos you upload go in an **immich** folder inside your **Photos** folder. It keeps the Immich database in your **Applications** folder. An older install can use other folders.

If you reset an older install and leave the folder box unchecked, Immich keeps its current folders and no files move. If you turned off a folder location in HexOS, Immich may stop seeing that folder. Its files stay where they are. If you check the box, Immich starts using the default folders. Files in a folder that changed stay in the old folder, and photos can disappear from Immich.

To move an older library, do not use the reset. If your Immich settings in TrueNAS show **Use Old Storage Configuration (Deprecated)**, read [Update an older Immich storage layout](/troubleshooting/migrating/immich-storage). Check the requirements at the top of that guide before you start. For any other layout, or if you are not sure, email [HexOS support](mailto:support@hexos.com) before you change anything.

## What do I need to back up for Immich?

You need two things. One without the other is not a full backup.

- **Your photos and videos.** On a new HexOS install, the photos and videos you upload to Immich go in the **immich** folder inside your **Photos** folder. If you use an external library or an older layout with separate folders, include those folders too.
- **The Immich database.** It records where your photos and videos are stored and keeps information about them. Immich uses it to find your files. A new HexOS install keeps it in your **Applications** folder.

Immich also helps with the database. By default, it saves a database backup file each day into a **backups** folder inside its photo folder. On a new HexOS install, a backup of the whole **immich** folder inside **Photos** then includes those files. An older install can keep them in a different folder, so check where yours are. The Immich guide to [backup and restore](https://docs.immich.app/administration/backup-and-restore/) explains this and how to restore.

What HexOS backups cover:

- [Buddy Backups](/features/backups) copies the folders you choose, such as **Photos**, to another HexOS server.
- [App backups](/features/storage/app-backups) keeps a nightly copy of the **Applications** folder on your apps drive on another pool in the same server, when your server is set up for it. It does not copy the **Photos** folder. If your Immich database is outside that **Applications** folder, it is not copied either.

> **Warning:** A copy on the same server does not protect your photos if the whole server is lost. Keep a copy of both the photos and the database on another device.
{.is-warning}

## Why does my Immich external library show copies of my own photos?

On a new HexOS install, Immich saves your uploads and thumbnails in the **immich** folder inside your **Photos** folder. If an Immich external library scans the whole **Photos** folder, it also scans that folder and adds those files again.

Keep the photos for an external library in a different folder. If the library has to scan the **Photos** folder, add the exclusion pattern `**/immich/**` before you scan it. In Immich, open **Administration** > **External Libraries**, open the library and click **Add** under **Exclusion Patterns**. This pattern skips every folder named **immich**, so keep no other photos in a folder with that name.

> **Danger:** If Immich already added these copies, adding the pattern marks them as offline on the next scan, and Immich moves them to its trash. Make a separate backup of your photos and the Immich database first. Do not empty the trash or delete files until you know your originals are safe. If you are not sure, ask [HexOS support](mailto:support@hexos.com) before you change anything.
{.is-danger}

See the [Immich external library guide](https://docs.immich.app/features/libraries/#exclusion-patterns).

## An app update failed and says there were too many downloads

An app's program is downloaded from a website that limits how many downloads it allows in a short time. An update or start can fail when the server needs to download part of the app and the website refuses the download. HexOS may then say **Too many downloads from the image site right now.** and **Wait an hour, then try again.** Some errors show the words `toomanyrequests` or `pull rate limit` instead.

The limit is temporary. Some messages say to wait a few hours instead of one. The error happens while the program is downloaded, before the app starts.

The app can show the newer version number even though the update did not finish. TrueNAS saves the new version number before it downloads the program.

1. Wait as long as the message says. If it gives no time, wait an hour.
2. In the Command Deck, click **Apps**, then click the app.
3. If the app shows **Stopped**, click **Start** to try again. The server tries to download any missing parts while the app starts.

<details>
<summary> Start on a stopped app </summary>

![start-stopped-app.png](/apps-common-questions/start-stopped-app.png){.medium .framed}
</details>

4. Wait until the app shows **Running**, then open the app and check that your content is there.
5. If the app's page still says **An update is available**, click **Update now**.

If the same message comes back, wait longer before the next try.

> **Help:** If the app still does not start after you wait and try again, see [If an app update fails](/troubleshooting/apps#if-an-app-update-fails) to read the reason, or ask HexOS support.
{.is-troubleshooting}

## An app says it is running but does not work

**Running** is the status TrueNAS reports for the whole app. Many apps are made of several parts, such as the app itself and a database. TrueNAS can report **Running** while one part is not working. For example, a part can be started but unable to reach its database. When a part keeps restarting, HexOS shows **Needs attention** on the app's card instead.

1. Wait a few minutes after the app starts. Some apps need time before their page opens.
2. If the app still does not work, read its logs. See [Read app logs](/features/apps/install-scripts/advanced/debugging#read-app-logs). Look for an error from the time the problem started, even if it appears only once.
3. Send HexOS support the app's name, its version and the lines that show the error. See [What should I send to support?](#what-should-i-send-to-support-when-an-app-will-not-install-or-start) below.

> **Warning:** Logs can contain private details. Remove passwords before you share log lines, and do not post them in a public place.
{.is-warning}

## Why does Minecraft stay stopped after I change server software?

Saving a change from Vanilla to NeoForge, or back again, keeps a stopped server stopped. In **Arcade**, open your Minecraft server. If its status says **Stopped**, click **Start**.

<details>
<summary>See Start on a stopped Minecraft server</summary>

![A Minecraft server in Arcade shows Stopped and has a Start button.](/apps-common-questions/minecraft-stopped.png){.medium .align-center}

</details>

When the status changes to **Running**, try joining from Minecraft using the address below the server name. The first start with NeoForge needs an internet connection to download its files.

<details>
<summary>See the address for a running Minecraft server</summary>

![A running Minecraft server shows its join address below its name.](/apps-common-questions/minecraft-running.png){.medium .align-center}

</details>

If HexOS names a port conflict, check the port number and the other app named in the message. Crafty 4 can use ports 25565 through 25575. Minecraft needs its own game port outside any range Crafty uses. Port 25575 is also the usual remote console (RCON) port. With the standard Minecraft settings, that console is available inside the container. It only needs a separate host port if you publish it.

A folder such as `world-26.4` holds the world saved by that version when Arcade moved it aside for an older version. Keep the folder. Its presence does not say whether the new server started.

## What does "A folder is in the way" mean?

HexOS makes its own folders for each app. The message means that an ordinary folder with the same name is already there, so HexOS stopped. Nothing in that folder was changed. The error names the folder.

> **Warning:** Do not rename or move the folder. Apps, virtual machines or shares may use it.
{.is-warning}

Contact [HexOS support](mailto:support@hexos.com). Send the name of the folder and say what you were doing, such as installing or updating an app.

## Can two apps use the same folder?

Yes, two apps can use the same shared folder. For example, with the default HexOS settings, Paperless-ngx uses a **paperless** folder inside **Documents**, and OpenCloud uses an **opencloud** folder inside **Documents**. Each app has its own place to store files. Both apps also keep other data in **Applications**. Some apps, such as Plex, use a whole shared folder, such as **Movies**.

Paperless-ngx and OpenCloud can use **Documents** at the same time. If one of them does not start, check its logs for the error. See [An app says it is running but does not work](#an-app-says-it-is-running-but-does-not-work) above for how to find the cause.

## Do app updates change the permissions on my shared folders?

When you install or update an app through the Command Deck, current HexOS versions keep the existing permissions on shared folders, such as your media folders. If an app has no access to a shared folder it needs, HexOS adds access for that app when it is safe to do so. It leaves the existing permissions in place. Files that were already in the folder keep their own permissions, so the app may still be unable to open some of them.

Older HexOS versions could replace custom permissions on a shared folder during an app update. HexOS cannot bring back permissions that were removed then. If you set custom permissions in TrueNAS and they are gone, set them again in TrueNAS.

If an app cannot read the files in a folder, see [Fix an app that cannot read a folder](/features/folders/repair-access#fix-an-app-that-cannot-read-a-folder). If your computers cannot open a folder, see [Repair access to a folder](/features/folders/repair-access).

## Media library skipped a connection

You can leave a skipped connection as it is. To finish one later:

1. In the Command Deck, click **Settings** > **Notifications**. Open the message for your Media library run. Click **Configuring apps** to see which connection was skipped. Older runs may show only **Skipped**.

<details>
<summary> A Media library run with skipped connections </summary>

![media-library-links.png](/apps-common-questions/media-library-links.png){.medium .framed}
</details>

2. Click **Apps** and open each app in the link. Check that each shows **Running** under its name. If a connection already works, including one you set up yourself, leave it as it is.

<details>
<summary> Running under the app name </summary>

![plex-running.png](/apps-common-questions/plex-running.png){.medium .framed}
</details>

3. If the missing link is from Plex to Seerr, click **Apps** > **Plex** > **Connections**. Find **Connect to Seerr**. Click **Connect** only if you want that link. Sign in with the Plex account that owns the server.

<details>
<summary> The Seerr connection in Plex </summary>

![plex-connections.png](/apps-common-questions/plex-connections.png){.medium .framed}
</details>

4. If Seerr says it still needs setup, open **Apps** > **Seerr** and click **Launch**. On the welcome screen, choose your media server, such as **Configure Plex**. Sign in and finish the setup screens.

<details>
<summary> Choosing a media server in Seerr </summary>

![seerr-choose-server.png](/apps-common-questions/seerr-choose-server.png){.medium .framed}
</details>

A Radarr or Sonarr install you already had keeps its profiles. If HexOS installed the manager fresh and it has all six Profilarr profiles, connecting Seerr can remove unused, unchanged starter profiles. A Seerr default that alone uses one of those profiles can move to Profilarr's everyday profile.

5. Return to **Seerr** > **Connections**. Choose **Connect** beside the missing manager, such as Radarr. If you have multiple copies, check the name before you connect it.

<details>
<summary> The Radarr connection in Seerr </summary>

![seerr-connections.png](/apps-common-questions/seerr-connections.png){.medium .framed}
</details>

**Pre-configure Plex** does more than sign you in. When Plex recognizes the existing claim, setup keeps the server name and remote stream limit. It turns on automatic library scans and schedules a scan every 12 hours. It enables publishing the server to your Plex account and can fill in Plex's **LAN Networks** setting when it is empty. On versions with automatic public port setup, it can also turn on the manual public port when Plex uses a container network and has no manual port configured. It checks for libraries at your media paths and adds missing ones. When it can confirm that the server is linked to a Plex account, it also makes Plex ask for a sign-in on your home network, unless you chose your own networks that skip it. See [Why does Plex open at home without asking me to sign in?](#why-does-plex-open-at-home-without-asking-me-to-sign-in). You can skip setup if you want to keep your preferences as they are.

You can finish one link without resetting an app or running the collection again.

## Why does Plex open at home without asking me to sign in?

Plex has a list of networks that can open it without signing in. TrueNAS fills this list with every home network address when it installs Plex. Any device on your home network can then open your Plex server.

**Pre-configure Plex** can empty this list for you. It also changes other Plex settings, such as library scans and publishing. If you want to change only the sign-in list, use [the steps in TrueNAS and Plex](#empty-the-list-yourself) instead.

To make Plex ask for a sign-in at home with **Pre-configure Plex**:

1. In the Command Deck, click **Apps** > **Plex**.
2. Find **Pre-configure Plex** and run it.
3. Sign in with the Plex account that owns the server.
4. When setup finishes, look for a check mark beside **Requiring sign-in on your home network**.

If that step has a check mark, the list is empty and stays empty when Plex restarts. HexOS restarts Plex once if it has to change the list in TrueNAS.

Setup can finish even when that step was skipped. Your home devices may then still open Plex without signing in. The reason then appears in place of the step's name:

- **HexOS needs an update.** Update HexOS, then run **Pre-configure Plex** again.
- **Plex is not linked to a Plex account yet,** or HexOS could not confirm it. Finish setting up Plex, then run **Pre-configure Plex** again.
- **HexOS could not read or change the list.** Run **Pre-configure Plex** again with the account that owns the server.
- **You chose the networks yourself.** HexOS empties the list only when it has exactly the three networks TrueNAS put there: `10.0.0.0/8`, `172.16.0.0/12` and `192.168.0.0/16`. It keeps any other list, and devices on those networks still open Plex without signing in.

**Pre-configure Plex** is optional. If you turn it off for a new install, the list stays as TrueNAS made it, because Plex needs it to show its first setup page to your other devices. If you already had Plex, nothing changes until you run **Pre-configure Plex** again or empty the list yourself.

> **Warning:** If you empty the list only in the Plex settings, it comes back the next time Plex restarts.
{.is-warning}

> **Info:** Plex checks sign-ins over the internet. If your internet connection is down, some devices at home may not be able to open Plex while the list is empty.
{.is-info}

Plex has a second setting with a similar name, **LAN Networks**. It does not change who has to sign in. It tells Plex which devices are at home, so they do not get the speed limit for remote streams. Leave it as it is.

### Empty the list yourself

Do this only after your server is linked to your Plex account. Without the list, a server that is not linked refuses your other devices. Change the list in both places, in this order:

1. In TrueNAS, open **Apps**, choose **Plex** and click **Edit**. Under **Plex Configuration**, remove every entry from **Local Networks** and save. Plex restarts.
2. In Plex, open **Settings** > **Network** and click **Show Advanced**. Empty **List of IP addresses and networks that are allowed without auth** and save.

### Let a device open Plex without signing in

If a device at home can no longer open Plex, add it to **Local Networks** in TrueNAS and save. Plex restarts.

- **One device:** Enter its address followed by `/32`, such as `192.168.1.50/32`. Reserve that address for the device in your router so that it does not change.
- **Your whole home network:** Enter the network address and prefix your router uses, such as `192.168.1.0/24`. Look for the local network or LAN settings in your router. A subnet mask of `255.255.255.0` is the prefix `/24`. Other networks use a different prefix, and you can't tell which one from your server's address alone.

HexOS keeps a list you enter yourself. Do not enter TrueNAS's three networks again as the whole list. HexOS can't tell that list from the one TrueNAS made, so the next **Pre-configure Plex** empties it.

## Plex remote access stopped working after I moved Plex to HexOS

If you set up a port forward on your router for your old computer, it may still point there. Plex on HexOS runs at your server's address on your home network. It normally uses port 32400. If another app already used that port when you installed Plex, HexOS chose a different one.

To find the port, open the Command Deck on your home network. Click **Apps** > **Plex**, then **Launch**. If HexOS offers to set up remote access, click **Open on my network**. Look at the local address in the new browser tab. For example, in `http://192.168.1.20:32401/web`, the local port is `32401`. Use the number shown for your own server. An Anywhere address or the Plex website does not show your local port. You can also read the port in the Plex app details, even when you are away from home. See [How do you find an app's local web port when away from home?](#how-do-you-find-an-apps-local-web-port-when-away-from-home)


<details>
<summary> Launch in the installed Plex app </summary>

![plex-launch.png](/apps-common-questions/plex-launch.png){.medium .framed}
</details>

Plex can ask some routers to open the port automatically. This does not work on every network. If Plex says your server is not available outside your network, set the port forward on your router yourself:

- **Internal address:** your server's address on your home network. See [Find your server's local address](/troubleshooting/local-access#find-your-servers-local-address).
- **Internal port:** the port Plex uses on your server, normally 32400. The protocol is TCP.
- **External port:** the same number, or another free port you choose.

If an old forward points to your old computer, change it or remove it. Then, in Plex, turn on the setting to specify the public port manually and enter the same external port. The Plex guide to [troubleshooting remote access](https://support.plex.tv/articles/200931138-troubleshooting-remote-access/) shows each step. If HexOS chose a different port for Plex, use that port as the internal port, even where the Plex guide says 32400. Your router's manual shows where its port forward settings are.

> **Tip:** Ask your router to always give your server the same address. If the address changes, the forward stops working. See [Keep the address from changing](/troubleshooting/server-address-changed#keep-the-address-from-changing).
{.is-tip}

## ARM takes a long time to start the first time

The first start of Automatic Ripping Machine (ARM) can take several minutes on hard drives. During that time the app can show **Installing** or **Deploying**.

A new install of ARM from HexOS allows 10 minutes for this first start before a failed start check counts against the app. Wait at least 10 minutes before you try anything else.

If ARM has not started after that, do not delete its folders. Send HexOS support the details listed in [What should I send to support?](#what-should-i-send-to-support-when-an-app-will-not-install-or-start) below.

If ARM runs but Radarr or Sonarr cannot see its rips, see [Connect ARM to Radarr or Sonarr](/troubleshooting/arm-folder-access).

## Nextcloud does not start after it updated itself

Nextcloud can update its own files from inside the app. The files are then newer than the app's program, and Nextcloud refuses to start. HexOS shows **Deploying** or **Crashed**. When an update is available that brings the program up to the version of the files, HexOS offers it as the fix. See [App stuck starting](/troubleshooting/app-stuck-starting).

## All my apps disappeared after a TrueNAS update

If your apps are gone from both TrueNAS and HexOS after an update, but they are still running, you can bring them back with one command in the TrueNAS shell. See [Apps missing after a TrueNAS update](/troubleshooting/apps#apps-missing-after-a-truenas-update).

## What is the hexos app in TrueNAS, and should I update it?

The **hexos** app in the TrueNAS **Apps** screen is HexOS itself. You do not need to update it. HexOS installs its own updates. See the note about updates in [Settings](/features/settings).

## What should I send to support when an app will not install or start?

A message such as "try again or contact support" does not say what went wrong. These details let HexOS support find the cause faster:

- The app's name and what its page in the Command Deck shows, such as **Deploying**, **Crashed** or **Stopped**.
- The error message, copied exactly as you see it.
- What you did just before the problem started, such as an update or a change in TrueNAS.
- A diagnostics report. See [Run diagnostics](/features/health-and-capabilities#run-diagnostics) and [Copy the report for support](/features/health-and-capabilities#copy-the-report-for-support).

Email these to [HexOS support](mailto:support@hexos.com). The diagnostics report includes details about your server, so do not post it in a public place.

For the steps to try first, see the [Application troubleshooting guide](/troubleshooting/apps).
