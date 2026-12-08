---
title: Install HexOS
description: Create an installation USB, start your server from it and install HexOS from your browser.
published: true
date: 2026-11-16T12:00:00.000Z
tags: install, installation, usb, imager, iso, installer code
editor: markdown
dateCreated: 2026-06-08T15:41:01.586Z
---

# Install HexOS

> **Thank you:** @Mawson for the original guide, with edits by @gingerling
{.is-contribute}

This guide takes you from a new server to a server that runs HexOS and is on your HexOS account. You write the HexOS installer to a USB drive and start your server from it. You do the rest in a browser on your phone or computer. The server does not need a monitor or a keyboard.

If you would rather install at the server itself, see [Install with a monitor and keyboard](#install-with-a-monitor-and-keyboard).

## Before you begin

You will need:

- A HexOS license. [Purchase one in the HexOS store](https://hexos.com/store) if you do not have one yet.
- [Server hardware](/getting-started/overview#system-requirements)
- An 8 GB or larger USB drive that can be safely erased
- An ethernet cable to connect your server to your router or network switch
- A separate computer to create the installation USB
- A phone or computer where you can sign in to HexOS. You install and set up your server from its browser. It can be the computer you create the installation USB on.

A monitor and a keyboard for the server are optional. You need them only if you want to watch the server's screen, or if you choose the standard installer, which needs a monitor and a keyboard for the whole install. A few [start-up problems](#if-your-server-does-not-start-from-the-usb-drive) also need them once.

## Create the installation USB

The recommended way is **HexOS Imager**. It downloads the latest HexOS installer, checks that the download is complete and unmodified, and writes it to your USB drive in one step. There is no separate file to find or verify.

> **Warning:** The USB drive will be **erased** during this process. Make sure there is nothing on it you want to keep.
{.is-warning}

### Install HexOS Imager

Download the version for your computer. These are all the same release, built for each operating system:

<!-- Release: update this table and the release page link below to the HexOS Imager release that writes the installer with an installer code. -->

| Your computer | Download |
|---|---|
| Windows | [HexOS-Imager-v2.1.6-20261011-Setup.exe](https://github.com/eshtek/etcher/releases/download/v2.1.6%2B20261011/HexOS-Imager-v2.1.6-20261011-Setup.exe) |
| Mac with Apple silicon (M1 or newer) | [HexOS-Imager-v2.1.6-20261011-arm64.dmg](https://github.com/eshtek/etcher/releases/download/v2.1.6%2B20261011/HexOS-Imager-v2.1.6-20261011-arm64.dmg) |
| Mac with an Intel processor | [HexOS-Imager-v2.1.6-20261011-x64.dmg](https://github.com/eshtek/etcher/releases/download/v2.1.6%2B20261011/HexOS-Imager-v2.1.6-20261011-x64.dmg) |
| Linux, Debian or Ubuntu (x64) | [HexOS-Imager-v2.1.6-20261011-x64.deb](https://github.com/eshtek/etcher/releases/download/v2.1.6%2B20261011/HexOS-Imager-v2.1.6-20261011-x64.deb) |
| Linux, Debian or Ubuntu (arm64) | [HexOS-Imager-v2.1.6-20261011-arm64.deb](https://github.com/eshtek/etcher/releases/download/v2.1.6%2B20261011/HexOS-Imager-v2.1.6-20261011-arm64.deb) |
| Linux, Fedora or RHEL (x64) | [HexOS-Imager-v2.1.6-20261011-x64.rpm](https://github.com/eshtek/etcher/releases/download/v2.1.6%2B20261011/HexOS-Imager-v2.1.6-20261011-x64.rpm) |
| Linux, Fedora or RHEL (arm64) | [HexOS-Imager-v2.1.6-20261011-arm64.rpm](https://github.com/eshtek/etcher/releases/download/v2.1.6%2B20261011/HexOS-Imager-v2.1.6-20261011-arm64.rpm) |

All downloads, including a `SHA256SUMS.txt` file for checking them, are on the [HexOS Imager release page](https://github.com/eshtek/etcher/releases/tag/v2.1.6%2B20261011). HexOS Imager does not update itself yet, so check that page for newer versions. If your copy of HexOS Imager does not show the screens described below, download the current version.

> **Info:** On Windows, the installer is signed by Eshtek Inc. Because the signing certificate is new, Windows may still show a "Windows protected your PC" message. Click **More info** and check that the publisher reads **Eshtek Inc.**, then click **Run anyway**. Do not continue if the publisher does not match.
{.is-info}

> **Info:** On a Mac, the app is signed and notarized. macOS can still ask you to confirm opening a downloaded app the first time.
{.is-info}

### Write HexOS to the USB drive

1. Plug the USB drive into your computer. Open **HexOS Imager**.

<details>
<summary> Open HexOS Imager </summary>

![HexOS Imager with the Download HexOS, Select target and Flash buttons](/installation-guide/imager-start.png){.medium .framed}
</details>

2. Click **Download HexOS**. The **Download HexOS** dialog says **This installer sets up your server from a browser. The server does not need a monitor or a keyboard.** Leave this choice as it is.

<details>
<summary> The Download HexOS dialog </summary>

![Download HexOS dialog that says the installer sets up your server from a browser, with the Use the standard installer link](/installation-guide/imager-download-browser-installer.png){.medium .framed}
</details>

> **Info:** The **Use the standard installer** link switches to the standard installer, which needs a monitor and a keyboard connected to the server for the whole install. Click it only if you want to [install with a monitor and keyboard](#install-with-a-monitor-and-keyboard).
{.is-info}

3. Click **Download and verify**. Wait for the download and the check to finish. If a matching installer is already saved, HexOS Imager uses that copy.

4. Click **Select target**. If a drive is already selected, click **Change** to check it. Click the checkbox beside your USB drive, then **Select 1**. Check its name and size carefully. The test drive shown below has a different name from your USB drive. Select one drive only. Each installer gets its own installer code, so HexOS Imager writes this installer to one drive at a time.

<details>
<summary> Choose only the USB drive you intend to erase </summary>

![Target list in HexOS Imager with one USB drive selected](/installation-guide/imager-target.png){.medium .framed}
</details>

5. Check the installer and target drive once more. Click **Flash!**. Everything on that USB drive will be erased.

<details>
<summary> Check the target before clicking Flash </summary>

![HexOS Imager with the installer and the target drive chosen, ready to flash](/installation-guide/imager-ready.png){.medium .framed}
</details>

6. Wait while HexOS Imager writes and checks the USB drive. Leave the drive connected until this finishes. While it writes, HexOS Imager shows your **Installer code** below the progress bar. The code stays on screen when the flash is done.

<details>
<summary> The installer code while the USB drive is written </summary>

![HexOS Imager writing the USB drive with the installer code shown below the progress bar](/installation-guide/imager-writing-installer-code.png){.medium .framed}
</details>

7. Check that **Flash Completed!** appears. The screen shows your **Installer code**, a **Copy** link, a QR code labeled **Scan to open HexOS** and an **Open HexOS** button. Save the code before you leave this screen. The next section explains how.

<details>
<summary> Flash completed, with your installer code </summary>

![Flash Completed screen with the installer code, Copy, a QR code and the Open HexOS button](/installation-guide/imager-finish-installer-code.png){.medium .framed}
</details>

8. Remove the USB drive. It is ready to use in [Start your server](#start-your-server). If flashing or verification fails, leave the server running its existing system and try writing the USB again.

> **Warning:** If Windows asks to format the USB drive after flashing, cancel. Formatting it would erase the installer.
{.is-warning}

> **Tip:** If you already have a HexOS installer file, you can use **Flash from file** instead of **Download HexOS**. The rest of the steps are the same. HexOS Imager shows an installer code for the installer. It shows none for the standard installer.
{.is-tip}

### Your installer code

The installer code has 12 characters, shown in three groups like `K7Q2-M9XD-4TPR`. HexOS Imager makes a new code for each installer it writes and puts it on the USB drive.

The code proves that the server is yours when HexOS cannot find it on your network. You do not need it when your phone or computer is on the same network as the server.

Before you leave the **Flash Completed!** screen, do one of these:

- Write the code down, or click **Copy** and paste it somewhere private.
- Scan the QR code with your phone. It opens HexOS with the code already filled in.
- Click **Open HexOS** to open HexOS in your browser on this computer with the code already filled in.

HexOS Imager does not save the code. After you leave this screen, the code is only on the USB drive, and HexOS Imager cannot show it again.

> **Warning:** Keep the code private. Anyone who has it can set up a server that is started from this USB drive. HexOS support may ask for the code to find your install. Share it only with HexOS support, never in a public channel. If you give the USB drive to someone else, write it again first so that it gets a new code.
{.is-warning}

A lost code is not a problem. You can still show that the server is yours in the [other ways](#show-that-the-server-is-yours), or write the USB drive again to get a new code. See [Your installer code](/getting-started/installation/installer-code) for more.

### Alternative: use your own imaging tool

If you would rather use a tool you already have, download the installer yourself and write it with [Balena Etcher](https://etcher.balena.io/#download-etcher) or another imaging tool that supports ISO files.

Only HexOS Imager writes an installer code. The installer works the same when another tool writes it, but it then has no installer code. To show that the server is yours, use **Check my network**, a phone on your server's network, or the code on your server's screen. See [Show that the server is yours](#show-that-the-server-is-yours).

The links below download the standard installer, which needs a monitor and a keyboard connected to the server. After you write it, follow [Install with a monitor and keyboard](#install-with-a-monitor-and-keyboard).

<!-- Release: add the download links and the SHA256 checksum for the installer here. The links below are the standard installer's. -->

Current version: **HexOS 25.10.7**, released September 3, 2026.

- [Download HexOS 25.10.7](https://downloads.hexos.com/TrueNAS-SCALE-25.10.7-HexOS.iso)
- [Backup download link](https://hexos-downloads.sfo3.cdn.digitaloceanspaces.com/TrueNAS-SCALE-25.10.7-HexOS.iso), if the first link is slow or unavailable
- SHA256 checksum: `a7abaf7636a57e62ca65ad324c906b4059c0963da2a238f8bfb96ee7476ffbb2`

Compare the checksum against the file you downloaded before writing it. A checksum that does not match means the download is incomplete or corrupted, and the resulting USB will not install correctly.

> **Warning:** Do not use Rufus to create the installation USB. It has caused unbootable installers for HexOS users. Use HexOS Imager or Balena Etcher.
{.is-warning}

<details>
<summary> Verify your download (optional) </summary>

Two small files are published next to the installer:

- [Checksum file](https://downloads.hexos.com/TrueNAS-SCALE-25.10.7-HexOS.iso.sha256), the SHA256 checksum shown above
- [Signature file](https://downloads.hexos.com/TrueNAS-SCALE-25.10.7-HexOS.iso.gpg), a GPG signature from the iXsystems security team

**Check the checksum**

Run one of the following commands in the folder where you saved the installer, then compare the result to the SHA256 checksum shown above. The two must match exactly.

- Windows (PowerShell): `Get-FileHash TrueNAS-SCALE-25.10.7-HexOS.iso -Algorithm SHA256`
- macOS: `shasum -a 256 TrueNAS-SCALE-25.10.7-HexOS.iso`
- Linux: `sha256sum TrueNAS-SCALE-25.10.7-HexOS.iso`

**Check the signature**

Checking the signature confirms that the installer was built by iXsystems, the makers of TrueNAS. This needs GPG installed on your computer, for example [Gpg4win](https://www.gpg4win.org/) on Windows or [GPG Suite](https://gpgtools.org/) on macOS. Most Linux distributions include it.

1. Download the signature file to the same folder as the installer.
2. Import the iXsystems signing key: `gpg --keyserver hkps://keys.openpgp.org --recv-keys C8D62DEF767C1DB0DFF4E6EC358EAA9112CF7946`
3. Verify the installer: `gpg --verify TrueNAS-SCALE-25.10.7-HexOS.iso.gpg TrueNAS-SCALE-25.10.7-HexOS.iso`

The output should include `Good signature from "IX SecTeam <security-officer@ixsystems.com>"` and the key fingerprint `C8D6 2DEF 767C 1DB0 DFF4 E6EC 358E AA91 12CF 7946`.

> **Info:** GPG will also print a warning that the key is not certified with a trusted signature. This is expected. It only means you have not personally marked the iXsystems key as trusted on your computer.
{.is-info}

</details>

## Start your server

1. Plug the USB drive into your server.
2. Connect your server to your router or network switch with the ethernet cable. The installer needs the internet to reach HexOS.
3. Turn the server on. You do not need to connect a monitor or a keyboard, and you do not need to press anything.
4. Wait about a minute. The server starts from the USB drive and connects to HexOS by itself.

Nothing on the server's drives changes yet. Drives are erased only after you review them and click **Install HexOS** in your browser.

Continue with [Set up from your browser](#set-up-from-your-browser).

### What the server's screen shows

You can skip this section if no monitor is connected.

With a monitor connected, the screen first says **The HexOS installer is getting ready.** After about a minute it says **This server is ready for HexOS.** It shows a QR code and a code of 8 characters, with the buttons **Restart**, **Shut down** and **Install manually**.

- Scan the QR code with your phone to open HexOS and go straight to this server.
- The code of 8 characters is another way to [show that the server is yours](#enter-a-code). It changes every 10 minutes. The last code still works for a short while after the screen changes.
- **Install manually** opens the installer you use with a keyboard. See [Install with a monitor and keyboard](#install-with-a-monitor-and-keyboard).

If the screen says **This server cannot reach HexOS.**, check the network cable and your internet connection. The screen changes by itself once the server connects.

<details>
<summary> The server's screen when it is ready </summary>

![Server screen that says This server is ready for HexOS, with a QR code, a code and the Restart, Shut down and Install manually buttons](/installation-guide/server-screen-ready.png){.medium .framed}
</details>

Once someone has shown that the server is theirs, the screen names that HexOS account. The account is partly hidden, as in `j***@e***.com`, and the line ends with **is setting up this server from HexOS.** The next line says **If that is not you, restart this server.**

<details>
<summary> The server's screen names the account that is setting it up </summary>

![Server screen with a partly hidden account that is setting up this server from HexOS, and the line If that is not you, restart this server](/installation-guide/server-screen-owner.png){.medium .framed}
</details>

If the account is yours, nothing is wrong. If it is not yours, someone else has used your installer code:

1. Restart the server. With a keyboard, choose **Restart** on the server's screen. Without one, press the power button once to turn the server off, then press it again to turn it on. The restart ends the other person's connection to your server.
2. When the screen says **This server is ready for HexOS.** again, show that the server is yours before anyone else does. Use **Check my network** or the code on the server's screen, not the installer code.
3. Make a new installer before you use the USB drive again. Write the USB drive again with HexOS Imager, because the old code is known to someone else.

If the other account appears again before you can do step 2, turn the server off, write the USB drive again and start the server from the new installer.

### If your server does not start from the USB drive

Your server should appear in HexOS within a few minutes of turning it on. If it does not, first check these without a monitor:

- The USB drive is pushed in all the way. Try another USB port.
- The ethernet cable is connected at both ends, and your internet connection works.
- Your phone or computer is on the same network as the server. See [Find your server](#find-your-server).

If the server still does not appear, it is probably not starting from the USB drive. The following are common causes. Each of the first three is fixed in the server's BIOS, so you need to connect a monitor and a keyboard to the server once. You can disconnect them again when the server starts from the USB drive.

#### Boot device order

Needs a monitor and a keyboard once.

Your server might be trying to boot from a different drive, for example an old Windows install on one of the hard drives.
To fix this, first enter the BIOS. Usually this is done by pressing `F1`, `F2`, `F10`, `F12` or `Del` while the machine is turning on.
Then in the BIOS, change the order of boot drives so your USB drive is at the top. Then save and restart.

#### UGREEN NAS: turn off the watchdog

Needs a monitor and a keyboard once.

Some UGREEN configurations have a watchdog that can interrupt installation by restarting the system. Without a monitor, you see the server appear in HexOS and disappear again every few minutes, or an install that stops partway. If yours repeatedly restarts, check the model-specific guidance in [UGREEN NAS keeps restarting](/troubleshooting/ugreen-watchdog) to turn it off.

#### Disabling Secure Boot

Needs a monitor and a keyboard once.

If the installer reports a "security policy violation", check the firmware's Secure Boot setting and your motherboard's boot instructions. The message alone does not establish the cause. The message appears only on the server's own screen. Without a monitor, the server simply never appears in HexOS.

For instructions on how to disable Secure Boot, search for "[your motherboard model here] disable secure boot". You can also search for the motherboard user manual, and search within that for "secure boot".

#### Start the USB drive in UEFI mode

You do not need a monitor to find this out. You need a monitor and a keyboard once to fix it.

Some HexOS features, such as the memory test, need your server to start in UEFI mode. The mode you start the USB drive in is the mode HexOS is installed in.

When you install from your browser, HexOS checks the mode for you. If the server started the USB drive in legacy mode, the **Install HexOS** screen shows **Switch this server to UEFI mode** before anything is erased. You can fix it then, or click the checkbox **I understand. Continue without UEFI.** to install anyway.

To fix it, restart the server and use your motherboard's boot menu. It often shows the USB drive twice. Choose the entry whose name starts with **UEFI**, for example **UEFI: USB Flash Disk 1.00, Partition 1**. See [UEFI boot mode](/troubleshooting/uefi-boot-mode) for pictures and the boot menu key for your motherboard.

## Set up from your browser

Use a phone or computer that is on the same network as your server, if you can. For a phone, that means the same Wi-Fi, not mobile data. Turn off any VPN. If you cannot be on the same network, you can still install. See [Show that the server is yours](#show-that-the-server-is-yours).

> **Tip:** If HexOS Imager still shows your installer code, click **Open HexOS**, or scan its QR code with your phone, and sign in. A page titled **Waiting for your server** stays open until your server has started. Then the **Install HexOS** screen opens by itself with your server already confirmed. Continue at [Name your server and choose a password](#name-your-server-and-choose-a-password).
{.is-tip}

### Find your server

1. Go to [deck.hexos.com](https://deck.hexos.com). Enter your HexOS email and password, and click **Sign In**. This opens the Command Deck, where you install and manage your server.

2. On the first screen, click **Find my server**. HexOS looks for servers on your network.

3. Wait for a row that says **A server is ready for HexOS**. It shows the server's address on your network. Click **Install HexOS** on that row.

<details>
<summary> A server that is ready for HexOS </summary>

![Find my server list with a row that says A server is ready for HexOS and an Install HexOS button](/installation-guide/deck-find-my-server-ready.png){.medium .framed}
</details>

The **Install HexOS** screen opens.

If no row appears after a few minutes, see [If your server does not start from the USB drive](#if-your-server-does-not-start-from-the-usb-drive). If your phone or computer is on another network, click **Having problems?**, then **entering the code**, and type your installer code. See [Enter a code](#enter-a-code).

### Show that the server is yours

Before HexOS lets you install, it checks that the server is yours. This keeps anyone else from installing on your server. There are three ways. Use the first one that fits.

| Way | Use it when |
|---|---|
| **Check my network** | Your phone or computer is on the same network as the server. |
| **Use a phone on your server's network** | Your computer is on another network or a VPN, but you have a phone on the same Wi-Fi as the server. |
| **Enter a code** | You cannot reach the server's network at all, or you prefer to type a code. |

#### Check my network

1. On the **Install HexOS** screen, click **Check my network**. A new tab opens for a moment and brings you back. While HexOS checks, the button says **Waiting for your server**.

<details>
<summary> Check my network on the Install HexOS screen </summary>

![Install HexOS screen with the Check my network button and the server that was found](/installation-guide/deck-check-my-network.png){.medium .framed}
</details>

2. Check that the screen says **We confirmed this is your server.** It also shows the HexOS version that will be installed and how many drives were found. Click **Continue**.

<details>
<summary> The server is confirmed </summary>

![Install HexOS screen that says We confirmed this is your server, with the HexOS version, the number of drives and the Continue button](/installation-guide/deck-server-confirmed.png){.medium .framed}
</details>

> **Info:** The **Install HexOS** screen may say that a newer HexOS version is available than the one on your USB drive. You can install now and update after setup. To install the newest version from the start, write the USB drive again with HexOS Imager.
{.is-info}

If no tab opens, your browser may have blocked it. Click **If no tab opened, open the page on your server.**

If the screen says **This device could not reach your server. Join the server's network, not guest Wi-Fi, mobile data or a VPN. Then try again.**, connect your phone or computer to the server's network and click **Try again**. The screen now also shows **Other ways to show that the server is yours**, with the two ways below.

<details>
<summary> Other ways to show that the server is yours </summary>

![Install HexOS screen with the cards Use a phone on your server's network and Enter a code](/installation-guide/deck-other-ways.png){.medium .framed}
</details>

#### Use a phone on your server's network

The cards under **Other ways to show that the server is yours** appear after **Check my network** could not confirm your network. They also appear when you found the server by entering your network's public IP address.

If your computer is on another network, the server is not listed by itself. On the screen where HexOS looks for servers, click **Having problems?**, then **entering the server IP manually**. Type the public IP address of the server's network. The server then appears in the list, and you can click **Install HexOS**.

1. On the **Install HexOS** screen, click **Use a phone on your server's network**. A dialog shows a QR code.
2. Connect your phone to the same Wi-Fi as your server. Scan the QR code with the phone's camera.
3. On the phone, sign in with the same HexOS account.
4. Wait for the dialog on your computer to close by itself. The screen says **We confirmed this is your server.** Click **Continue**.

<details>
<summary> The QR code for a phone on your server's network </summary>

![Use a phone on your server's network dialog with a QR code, Copy link and Waiting for your phone](/installation-guide/deck-phone-dialog.png){.medium .framed}
</details>

> **Tip:** A phone on the same Wi-Fi as the server can also do the whole install. Open [deck.hexos.com](https://deck.hexos.com) on the phone and use **Check my network** there.
{.is-tip}

#### Enter a code

You can use either of two codes:

- Your installer code from HexOS Imager. It has 12 characters.
- The code on your server's screen, if a monitor is connected. It has 8 characters and changes every 10 minutes. The last code still works for a short while.

1. Open the **Enter a code** dialog. On the **Install HexOS** screen, click the **Enter a code** card. On the screen where HexOS looks for servers, click **Having problems?**, then **entering the code**.
2. Type the code in **Code**. You can leave out the hyphens.
3. Click **Connect**. The **Install HexOS** screen says **We confirmed this is your server.** Click **Continue**.

<details>
<summary> Enter a code </summary>

![Enter a code dialog with the Code field and the Connect button](/installation-guide/deck-enter-a-code.png){.medium .framed}
</details>

If the dialog says **No server has started with this code yet.**, your server has not connected to HexOS yet. Check the code, check that the server is on, and try again in a minute.

If HexOS says **More than one server has started with this code. Use Check my network, or the code on your server's screen.**, two servers that are waiting to be installed carry the same installer code. HexOS refuses the code for both, because it will not guess which server is yours. Use **Check my network**, or the code on that server's screen.

See [Your installer code](/getting-started/installation/installer-code) for more about the installer code.

### Name your server and choose a password

1. On the **Server basics** screen, enter a name in **Server name**. Use 2 to 15 letters, numbers or hyphens. Start with a letter and end with a letter or number, for example **HexOS-Server**.
2. Choose your **Time zone**.
3. Enter a password in **Admin password** and again in **Confirm admin password**. Use at least 8 characters. This is the password for the server's administrative user, `truenas_admin`.
4. Click **Continue**.

> **Danger:** Save this password. You will need it later to reach the TrueNAS interface and to recover the server.
{.is-danger}

<details>
<summary> Server basics </summary>

![Server basics screen with the server name, time zone, admin password and confirm admin password fields](/installation-guide/deck-install-server-basics.png){.medium .framed}
</details>

### Choose the install drive

HexOS needs one drive for itself. That drive is erased and cannot be used for storage. Nothing is erased on this screen. Drives are erased when you click **Install HexOS** on the next screen.

1. On the **Install drive** screen, read the note under each drive. It says what was found on the drive and what installing there erases.
2. Under **Where should HexOS be installed?**, choose the drive to install HexOS on. HexOS selects a drive for you when it finds a safe one, and marks it **We recommend this drive.**
3. Click **Continue**.

<details>
<summary> Choose the drive to install HexOS on </summary>

![Install drive screen with a list of drives, one recommended, and a note under each drive](/installation-guide/deck-install-drive.png){.medium .framed}
</details>

If the drive you chose is part of a storage pool, a dialog asks you to type the pool's name before you can continue. If the pool's name could not be read, you type `ERASE` instead. Do this only if you are sure that the pool and everything in it can be erased. Then click **Erase and continue**.

#### A drive with an older HexOS system

Most new servers do not have such a drive, and you can skip this section. It applies when you reinstall HexOS, or reuse drives from another HexOS server.

HexOS cannot start while another drive in the server holds an older HexOS system. What happens to that drive depends on what else is on it:

- A drive that holds only an older HexOS system is erased with the install. Its note says **This drive has an older HexOS system. It is erased whichever drive you choose.**
- A drive that holds an older HexOS system and something else, such as a storage pool or other data, is never erased for you. You decide what happens to it.

When your server has a drive of the second kind, the **Install drive** screen shows a red message. For one drive with a storage pool it says **One drive has an older HexOS system and a storage pool. HexOS can't start beside that older system. We never erase a storage pool for you. Install HexOS on that drive, or choose to erase it when you install on another drive, or take it out.**

You have three choices for each such drive:

- Install HexOS on it. Choose it under **Where should HexOS be installed?** Everything on it is erased.
- Take it out. Turn the server off, remove the drive and turn the server on again. Nothing on the drive changes. Use this choice to keep what is on the drive. The server then starts from the USB drive again, and you start again at [Find your server](#find-your-server).
- Erase it. Install HexOS on another drive and choose to erase this one, as follows.

1. Choose the drive to install HexOS on. A card titled **Another drive with an older HexOS system** appears below the list. With more than one such drive, its title is **Other drives with an older HexOS system**.
2. Read the card. Each drive in it has its own checkbox, which starts with **Also erase** and names the drive's size and model. Under it you see what the drive holds. Every checkbox is off when the screen opens.
3. Click the checkbox of each drive you want to erase. A drive whose checkbox is off is not erased. You cannot continue while such a drive is still in the server, so take it out if you want to keep it.

<details>
<summary> Choose which other drives to erase </summary>

![Install drive screen with the card Another drive with an older HexOS system and an Also erase checkbox that is on](/installation-guide/deck-install-drive-also-erase.png){.medium .framed}
</details>

> **Danger:** A drive whose checkbox is on is permanently erased with everything on it, including any storage pool on it. A storage pool that loses one of its drives this way is lost on its other drives too. Nothing is erased unless its checkbox is on.
{.is-danger}

4. Click **Continue**. A dialog asks you to confirm, with a title such as **Erase 2 drives?** The number counts the install drive too. The dialog lists the install drive and every drive you chose, with what each one holds.
5. Type `ERASE` in the field and click **Erase and continue**. You type the word once for the whole list.

<details>
<summary> Confirm the drives to erase </summary>

![Erase 2 drives dialog that lists the install drive and the drive chosen to be erased, with ERASE typed and the Erase and continue button](/installation-guide/deck-erase-drives-dialog.png){.medium .framed}
</details>

### Review and install

1. On the **Ready to install** screen, read every list before you go on:
   - **Drives to erase** lists the drive HexOS is installed on, every drive you chose to erase and every other drive that holds only an older HexOS system. Each entry says what the drive holds and names any storage pool that will be lost. A drive you chose says **You chose to erase it, because HexOS can't start beside the older HexOS system on it.**
   - **Storage pool that will be lost** lists drives that are not erased but lose their storage pool, because one of that pool's drives is erased.
   - **Storage pool that may be lost** appears when the installer could not read everything on a drive.
   - **Not changed** lists the drives that are left alone.

> **Danger:** Installation erases every partition and file on the drives listed under **Drives to erase**, and every storage pool the screen names is lost. This cannot be undone. These drives will not be available for your storage pools.
{.is-danger}

2. Click the checkbox **I understand that any existing data on these drives will be permanently deleted.**
3. Click **Install HexOS**.

<details>
<summary> Review what will be erased </summary>

![Ready to install screen with the Drives to erase and Not changed lists, the checkbox and the Install HexOS button](/installation-guide/deck-ready-to-install.png){.medium .framed}
</details>

If the drives in your server changed since you chose, nothing is erased. The screen says **The drives in your server changed. Please choose again.** and you choose the drive again.

HexOS checks your account for a license before it erases anything. If the screen says **You need a license to add this server. Get one in the HexOS store.**, nothing was erased. Click **Go to the store**, get a license, then come back and click **Install HexOS** again.

4. Wait on the **Installing HexOS** screen. It shows the steps **Preparing drives**, **Copying HexOS** and **Finishing up** with a percentage. This takes a few minutes. Keep the server on and leave the USB drive in it. You can leave the page and come back.

<details>
<summary> Installing HexOS </summary>

![Installing HexOS screen with the list of steps and a percentage beside the running step](/installation-guide/deck-installing.png){.medium .framed}
</details>

### Remove the USB drive and restart

1. Wait for the screen to say **HexOS is installed**.
2. Remove the USB drive from your server. This is the only time you need to go to the server during the install. The Command Deck calls the USB drive "the installer".
3. Click **Restart server**.

<details>
<summary> HexOS is installed </summary>

![HexOS is installed screen that says Remove the installer from your server, then restart it, with the Restart server button](/installation-guide/deck-hexos-is-installed.png){.medium .framed}
</details>

4. Stay on the page. The server restarts, which takes a few minutes. The steps **Restarting**, **Waiting for connection** and **Adding your server** finish one after another. HexOS adds the server to your account by itself, with the name, time zone and admin password you chose.

<details>
<summary> The server restarts and is added to your account </summary>

![HexOS is installed screen while the server restarts, with the steps Restarting, Waiting for connection and Adding your server](/installation-guide/deck-adding-your-server.png){.medium .framed}
</details>

5. Check that the **License** screen opens. Your server now runs HexOS and is on your account. Continue with [Complete server setup](/getting-started/setup/CompleteSetup#license).

If the screen says **Your server started from the installer again. Remove the installer, then restart the server.**, the USB drive is still in the server. Remove it. Press the server's power button once to turn the server off, then press it again to turn it on. The page carries on by itself.

If the screen says **HexOS is installed, but your server has not connected yet.**, check that the USB drive is removed, that the server is on and that its ethernet cable is connected. Then click **Find my server**. If the server still does not appear, connect a monitor and a keyboard and check the [boot device order](#boot-device-order).

If something else goes wrong, the screen gives a reason and a reference such as `HX-4WVZ-4C1B`. See [Installation issues](/troubleshooting/installation).

### If your server is not added by itself

Rarely, HexOS cannot add your server by itself. This can happen when HexOS itself was updated while your server was installing, or when the server was restarted long after the install finished. Your server is installed and nothing is lost. HexOS only needs the admin password you chose once more.

You can do this from any device and any network, for 7 days after the install finished.

1. Go to [deck.hexos.com](https://deck.hexos.com) and sign in. If your account already has a server, open the list of your servers and click **Add Server**. The screen that looks for servers lists your server first, with the name you chose.
2. Read what the row says:
   - **HexOS is being installed on your server** means the install is still running. Click **View progress**.
   - **HexOS is installed on your server** means the server has not started HexOS yet. Remove the USB drive from the server, then start the server. The row changes once the server has started.
   - **Your server is almost ready** means the server is waiting for you. Click **Enter password**.

<details>
<summary> Your server is almost ready </summary>

![List of servers with the row Your server is almost ready and the Enter password button](/installation-guide/deck-your-server-is-almost-ready.png){.medium .framed}
</details>

3. On the **Server basics** screen, check the name and the time zone. They are already filled in. The screen says **Your server is installed. Enter the admin password you chose to finish adding it.**
4. Type the admin password you chose before the install in **Admin password**, then click **Continue**.

<details>
<summary> Enter the admin password to finish adding the server </summary>

![Server basics screen with the name and time zone filled in and the message Your server is installed. Enter the admin password you chose to finish adding it](/installation-guide/deck-server-basics-enter-password.png){.medium .framed}
</details>

5. Check that the **License** screen opens. Continue with [Complete server setup](/getting-started/setup/CompleteSetup#license).

If the **Installing HexOS** page was still open when this happened, it opens **Server basics** by itself, and you start at step 3.

After 7 days the row is no longer listed. Use a phone or computer on the same network as the server, click **Find my server**, then click **Claim** on your server's row. See [Complete server setup](/getting-started/setup/CompleteSetup).

## Install with a monitor and keyboard

Use this section if you want to install at the server itself. You need a monitor and a keyboard connected to the server for the whole install. A mouse is optional.

There are two ways to start:

- **With the standard installer.** In HexOS Imager, click **Download HexOS**, then click **Use the standard installer**. The dialog now says **The standard installer needs a monitor and a keyboard connected to the server for the whole install.** Click **Download and verify**, then write the USB drive as in [Write HexOS to the USB drive](#write-hexos-to-the-usb-drive). The standard installer has no installer code. When writing finishes, **Flash Completed!** shows **1 Successful target**.
- **With the installer.** If you already wrote the installer as in [Write HexOS to the USB drive](#write-hexos-to-the-usb-drive), you do not need to write the USB drive again. Start the server from it and choose **Install manually** on the server's screen.

<details>
<summary> The standard installer in HexOS Imager </summary>

![Download HexOS dialog with the standard installer chosen and the Use the recommended installer link](/installation-guide/imager-download-standard-installer.png){.medium .framed}
</details>

<details>
<summary> Flash completed for the standard installer </summary>

![Flash Completed screen that shows 1 Successful target](/installation-guide/imager-complete.png){.medium .framed}
</details>

### Installation process

- Connect the monitor and keyboard to your server.
- Insert the USB into your server and power it on.

If you do not see one of the screens below right away, see [If your server does not start from the USB drive](#if-your-server-does-not-start-from-the-usb-drive).

#### Boot screen

Once you see this screen, you are ready to boot into HexOS and install it:

- Choose **Start HexOS Installation** (the default option).
- The installer continues automatically if you leave this option selected.

<details>
<summary> HexOS installer boot screen </summary>

![1.png](/installation-guide/1.png){.medium .framed}
</details>

#### Install manually

This step is only for the installer. With the standard installer, go to the next step.

When the screen says **This server is ready for HexOS.**, use the arrow keys to choose **Install manually**, then press `Enter`. The screen asks **Install HexOS manually from this screen?** Choose **Install manually** again and press `Enter`. The installation menu opens.

<details>
<summary> Install manually on the server's screen </summary>

![Server screen that asks Install HexOS manually from this screen, with the Cancel and Install manually buttons](/installation-guide/server-screen-install-manually.png){.medium .framed}
</details>

#### Installation menu

- Once the system loads, use the arrow keys to choose **Install/Upgrade**, then press `Enter`.

<details>
<summary> Install/Upgrade menu option </summary>

![install-menu.png](/installation-guide/install-menu.png){.medium .framed}
</details>

#### Select installation drive

What you see now will depend on how many drives you have in your server. The drive or drives you choose to install HexOS on will not be available to store data on.

- Use the arrow keys to choose your installation drive or drives. Press the space bar to select each drive.
- **[*]** in the first column indicates the device is selected.
- Check the selected drives, then press `Tab` to highlight **OK** and press `Enter`.

<details>
<summary> Installation drive selection </summary>

![select-boot-drive.png](/installation-guide/select-boot-drive.png){.medium .framed}
</details>

#### Confirm drive erasure

Check the drive names in the warning. Use the arrow keys to choose **Yes** only if every listed drive can be erased, then press `Enter`.

> **Danger:** Installation erases every partition and file on the selected drives. These drives will not be available for your storage pools.
{.is-danger}

<details>
<summary> Drive erasure confirmation </summary>

![erase-boot-drive.png](/installation-guide/erase-boot-drive.png){.medium .framed}
</details>

#### User account setup

Enter a password for the administrative user `truenas_admin`. Press `Tab` to move to **Confirm Password** and enter it again. Press `Tab` to highlight **OK**, then press `Enter`.

> **Danger:** Save this password. You will need it later to reach the TrueNAS interface and to recover the server.
{.is-danger}

> **Info:** If you use a non-US keyboard, be careful with special characters in the password. The installer uses a [US keyboard layout](https://en.wikipedia.org/wiki/British_and_American_keyboards#/media/File:KB_United_States-NoAltGr.svg), so some symbols may not be the ones printed on your keys.
{.is-info}

<details>
<summary> Administrative password entry </summary>

![admin-password.png](/installation-guide/admin-password.png){.medium .framed}
</details>

#### Installation progress

Wait for the installation to finish. The screen shows progress as HexOS copies files and configures the system.

<details>
<summary> Installation progress screen </summary>

![installation-progress.png](/installation-guide/installation-progress.png){.medium .framed}
</details>

#### Installation complete

When **Installation Succeeded** appears, press `Enter` with **OK** selected. Remove the installation USB drive.

<details>
<summary> Installation complete prompt </summary>

![installation-complete.png](/installation-guide/installation-complete.png){.medium .framed}
</details>

Use the arrow keys to choose **Reboot System**, then press `Enter`.

<details>
<summary> Reboot menu option </summary>

![reboot-system.png](/installation-guide/reboot-system.png){.medium .framed}
</details>

### First boot

#### Boot screen

The installed system’s boot menu appears. Leave the first **HexOS GNU/Linux** entry selected. It starts automatically.

<details>
<summary> Boot selection screen </summary>

![first-boot-menu.png](/installation-guide/first-boot-menu.png){.medium .framed}
</details>

#### Wait for startup to finish

The console shows startup messages. Wait for the **Console setup** screen to list the server's web addresses.

> **Tip:** If boot fails, check that HexOS is at the top in your BIOS boot device order. The instructions are in [Boot device order](#boot-device-order).
{.is-tip}

<details>
<summary> Console setup screen </summary>

![console-setup.png](/installation-guide/console-setup.png){.medium .framed}
</details>

**Installation complete!**

A server installed this way is not added to your account by itself. You add it in the next step.

## Next step

- If you installed from your browser, your server is already on your account. Continue with [Complete server setup](/getting-started/setup/CompleteSetup#license) at the **License** screen.
- If you installed with a monitor and keyboard, open a browser window on your laptop and go to [https://deck.hexos.com/](https://deck.hexos.com/) to configure your server. Follow [Complete server setup](/getting-started/setup/CompleteSetup) from the start.

> **Help:** Installer will not boot, or stuck partway? See [Installation issues](/troubleshooting/installation) or ask in the [HexOS Discord Community](https://discord.gg/fCW2htvYdz).
{.is-troubleshooting}


> **Contribute:** to help to improve HexOS documentation [join the #Docs channel on Discord](https://discord.com/invite/DjEp3WRHKz) today! Send feedback, suggestions or contribute a guide.
{.is-contribute}
