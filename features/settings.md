---
title: Settings
description: Find the controls for your server, local users, storage locations and maintenance.
published: true
date: 2026-10-07T00:00:00.000Z
tags: 
editor: markdown
dateCreated: 2026-06-08T15:40:52.326Z
---

# Settings

Open **Settings** from the sidebar. Tiles are grouped into **System**, **Storage** and **Tools**. Some depend on your server's hardware, configured pools, account or available features.

<details>
<summary> Settings groups and available controls </summary>

![Settings overview](/settings/settings-overview.png){.medium .framed}
</details>

## System

### Network

Configure your server's network connection and how devices reach it. 
- Set up network interfaces with static IPs.
- Review the network interfaces and global network configuration shown for the server.

> **Info:** You can connect a computer directly to the server with an Ethernet cable for file transfers or a speed test. Both ends need a static IP address on that link, and the link has no internet access. The server's connection to your router can stay on DHCP. SMB may get confused about which link to use.
{.is-info}

### Preferences

Fine-tune your HexOS experience with dashboard controls.  
- Toggle dashboard items or sections.
- Switch to dark mode.
- Change the server name through **Personalization**.
- Choose how dates and temperatures are written. See [Personalization](/features/settings/personalization).
- Enable [experimental features](/features/settings/experimental-features/).

#### Reorder network cards

Click **Settings**, then **Preferences**, then **Customize dashboard**. Under **System**, click the up or down arrow beside a network to move its card. Use the switch to hide or show the card.

<details>
<summary> Network 2 moved above Network 1 </summary>

![Network cards with up and down arrows and visibility switches](/settings/network-card-order.png){.medium .framed}
</details>

HexOS remembers the order for your account on this server. Moving a card only changes where it appears on your dashboard. It leaves your network settings alone.

### First-time setup

Show the welcome banner again for the server you have open. See [Show the welcome banner again](/getting-started/setup/CompleteSetup#show-the-welcome-banner-again).

### Recovery key

"The key that opens this server's encrypted backups." Here you can view and copy this server's recovery key, choose who keeps it (**Managed** or **End-to-end encryption**), rotate it, and download its **Emergency kit**. See [Recovery key and emergency kit](/features/folders/recovery-key).


### Health & Capabilities

Hardware data sharing and diagnostics for the server you have open. See [Health & Capabilities](/features/health-and-capabilities).
- Choose whether this server shares hardware data with HexOS. Sharing is off until you turn it on.
- Run diagnostics to check your server's storage, memory, network, apps and hardware.


### Local users

Create and manage the local users who connect to private shared folders. These credentials are separate from your HexOS account. See [folder permissions](/features/folders#folder-permissions).

### Update and power

Use **Update** to check for operating-system updates. **Recheck** looks for TrueNAS updates only. **Power** configures a supported uninterruptible power supply (UPS) and what happens when its battery runs low.

> **Info:** HexOS updates itself. You do not need to install HexOS updates. In TrueNAS, the **Apps** screen lists HexOS as an app named **hexos**. When that row shows **Update available**, HexOS installs the update on its own. This happens when TrueNAS next reports the update, or when HexOS next restarts. During the update, the Command Deck may disconnect for about a minute.
{.is-info}

To monitor a USB UPS such as the Tripp Lite SMART1500PSGLCD, click **Power**, click **Start USB monitoring** and select the UPS. HexOS then shows its load, charge, time on battery and status. This shows readings only. It does not shut down your server when the battery runs low, and it does not change the UPS setup in TrueNAS.

HexOS does not have a setting for the low battery shutdown point yet. Depending on your setup, you can change it in TrueNAS. See [Set up a UPS in TrueNAS](#set-up-a-ups-in-truenas).

> **Warning:** Before you lower the low battery point, confirm that the battery really lasts that long. Otherwise the server could lose power before it shuts down cleanly.
{.is-warning}

> **Warning:** A UPS that shows readings in HexOS does not mean automatic shutdown works. Turn on **Shut down server when battery runs low**. It may be off by default.
{.is-warning}

If a UPS was already set up in TrueNAS, HexOS can show its readings while TrueNAS keeps managing shutdown protection. Leave the TrueNAS setup as it is. You do not need to click **Start USB monitoring** for that UPS. HexOS cannot yet take over management of an existing TrueNAS UPS setup.

If an old USB UPS remains after you replace it, see [Remove a disconnected UPS](/features/settings/remove-a-disconnected-ups).

#### If the server shuts down much sooner than the battery should last

HexOS has no fixed timer, such as 5 minutes, for shutting down on battery power. It shuts down when the UPS reports a low battery. Many UPSes decide this from the estimated time remaining. On CyberPower, this is usually 5 minutes left. An aging battery or a heavy load can make that estimate drop quickly, well before the runtime printed on the box.

To see who ended the power, open **Settings** > **Power** and check the **Shut down server when battery runs low** switch. If it is off, HexOS did not shut the server down. The UPS most likely cut power itself, which points at the battery.

#### If your UPS does not appear

HexOS shows a UPS only after NUT, the UPS software included with TrueNAS, recognizes its USB ID. If NUT does not know the model, HexOS hides it.

1. Connect the UPS to the server with its USB B data cable.
2. In TrueNAS, click **System** > **Shell**.
3. Run `lsusb` to see whether the server lists the UPS.
4. Run `sudo nut-scanner -U -q` to see whether NUT recognizes it.

> **Warning:** For a model NUT does not support, do not force a driver in the TrueNAS UPS settings. An older version of NUT may misread the battery state and shut your server down.
{.is-warning}

#### View NUT logs

The NUT logs can show why a UPS is not working. Reading them does not change any settings.

1. In TrueNAS, click **System** > **Shell**.
2. Run `sudo journalctl -b -u nut-monitor -u nut-server -u nut-driver@ups.service --no-pager -n 100`.

The command shows the last 100 log lines from the current boot.

#### Set up a UPS in TrueNAS

You can also set up a UPS directly in TrueNAS. The UPS needs a USB B data connection to the server.

1. In TrueNAS, go to **System** > **Services** and click the pencil icon on the **UPS** row.
2. Choose the driver that matches your UPS. This is the most important setting. For example, for an APC Back-UPS connected by USB, choose `APC ups 2 Back-UPS (USB) USB (usbhid-ups)`.

> **Warning:** Advanced changes made directly in TrueNAS can affect what HexOS manages. Use this only if you are not setting up the UPS from **Power**.
{.is-warning}

### Notifications

Review previous messages in **Notifications**. See [Notifications](/features/notifications).

### Reset actions

Read each reset action carefully. Some remove ownership or permanently erase data. See [Reset](/features/settings/reset).

- **Unclaim system** removes this server from your HexOS account. Check the confirmation for any hosted backups that must be deleted before unclaiming.
- **System wipe** erases every pool on this server and removes HexOS, then the server waits to be claimed again.
- **Restore previous** will let you choose to go back to a previous point in time to undo any recent changes. (Pool data will not be affected) It is not available yet.

## Storage

### Locations

Sign in with the HexOS account that owns the server. If clicking **Locations** returns you to the dashboard, check [which sign-in you used](/troubleshooting/local-access#which-sign-in-should-i-use).

Open **Settings** > **Locations** to choose which folder HexOS uses for a purpose such as downloads, documents or media. You need an available storage pool first. If you see **No storage pools present**, click **Go to Storage** to review your pools.

Click the location you want to change. If its folder hasn't been created yet, **Create Default** uses the path shown.

If you have two or more pools, you can choose a different folder for documents, downloads, media or VM installation media. To keep new ISOs on your HDD pool, open **Install Media**. If it already has a folder, click the path under **Current location** to show the folder choices. Then choose one of these options.

- Click **Existing folder** to select a folder inside your HDD pool.
- Click **New folder** to create one. Enter a folder name such as `ISOs` and select your HDD pool under **Location**. Click **Continue** to review access, options and encryption. Create the folder when the review shows the settings you want.

The **Install Media** location shows the folder path you chose.

<details>
<summary> Install Media folder choices </summary>

![Install Media folder choices](/settings/install-media-folder-choices.png){.medium .framed}

</details>

<details>
<summary> Create a folder on the HDD pool </summary>

![Create Folder with ISOs on the HDD pool](/settings/new-folder-pool.png){.medium .framed}
</details>

On a server with one pool, turn on **Expert mode** in **Settings** > **Preferences** > **Advanced settings** to see the custom folder choices during setup. Application storage and virtual disks also require **Expert mode** for a custom folder during setup. **Create Default** keeps those folders unshared.

Changing a location does not change who can open the old folder or the new one. It only tells HexOS which folder to use. When you later install or update an app that uses the new files or media folder, HexOS can add access for that app. It keeps the access that is already there.

With **Existing folder**, you can choose two kinds of folder:

- A folder made in HexOS with **New folder** or on the **Folders** screen is a dataset. TrueNAS manages a dataset as its own storage area. Apps can make their own folder inside it.
- A folder made inside another folder, for example from your computer, is usually an ordinary folder. Apps that only read it, such as a media app that reads **Movies**, can use it.

Some apps make their own folder inside a location. For example, Immich makes one in **Photos** and Paperless makes one in **Documents**. These apps cannot be installed when the location is an ordinary folder. HexOS still saves your choice and shows a notice when you open the location.

You can keep the ordinary folder if your apps work with it. If you need an app that makes its own folder, check **Used by** on the location first.

- If nothing is listed, click the path under **Current location**, then click **New folder**.
- If apps or VMs are listed, the location is locked and **New folder** is not available. You can change the location once nothing is listed there.

Files already in the old folder stay there until you move them.

Choosing a location is not a procedure for moving an existing library. Read the confirmation and any **Used by** restrictions before changing it. Use the appropriate migration guide when existing data must move.

> **Info:** A location cannot be changed while apps or VMs are using it. The **Used by** list on each location shows what is using it. A location saved as a whole pool on an earlier version is the exception. It shows a notice, and you can change it to a folder after you confirm.
{.is-info}

#### Stop using a media folder

HexOS can make folders such as **Music** or **Shows** for apps that use them. If you do not want one of these folders, turn off its location.

1. Open **Settings** > **Locations**.
2. Under **Media**, click the location, for example **Shows**.
3. Turn off **Use this location**.
4. If apps use the folder, HexOS names them and asks you to confirm. Click **Turn Off** to continue.

<details>
<summary> Use this location switch </summary>

![use-this-location.png](/settings/use-this-location.png){.medium .framed}
</details>

The location now shows **Off**. HexOS does not make the folder again when you install or update an app. An app that already uses the folder keeps it until the app's next update. Most apps work without the folder. If an app needs it, HexOS asks you to turn on the location before you install the app.

Turning off a location does not delete the folder or your files. To use the location again, turn on **Use this location**. If the folder no longer exists, click **Create Default**.

If you delete a media folder on the **Folders** screen, HexOS turns off its location for you.

Only the locations under **Media** have this switch. HexOS makes the other folders, such as **Downloads**, again when an app or a virtual machine needs them.

### Health check

Open **Health check** for the storage checks offered on this server. Review any results and the recommended action before changing drives or pools.

## Tools

**TrueNAS** opens the server's TrueNAS interface. **Bring over**, when available, helps with its supported import workflow. Advanced changes made directly in TrueNAS can affect what HexOS manages, so follow a guide for the specific task.
