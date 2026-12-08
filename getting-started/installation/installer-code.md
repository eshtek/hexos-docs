---
title: Your installer code
description: What the installer code from HexOS Imager is for, how to use it and what to do if you lose it.
published: false
isPublished: false
date: 2026-11-16T12:00:00.000Z
tags: install, installation, imager, installer code
editor: markdown
dateCreated: 2026-11-16T12:00:00.000Z
---

# Your installer code

This page explains the installer code that HexOS Imager shows when it writes your installation USB. You will learn what the code is for, how to use it, how to keep it safe and what to do if you lose it.

You do not need anything to read this page. To use the code, you need the USB drive that HexOS Imager wrote and a phone or computer where you can sign in to HexOS. The steps for the whole install are in [Install HexOS](/getting-started/installation/InstallGuide).

## What the installer code is

The installer code has 12 characters, shown in three groups like `K7Q2-M9XD-4TPR`. HexOS Imager makes up a new code each time it writes the installer. It writes the code onto the USB drive.

The code proves that a server is yours. Before HexOS lets you install on a server, it checks that you are the person who has that server. Usually your phone or computer is on the same network as the server, and HexOS can check that. When it cannot, you give HexOS the code instead. The code works from any network.

A few facts about the code:

- The code belongs to the USB drive. It is not linked to your HexOS account.
- The code never expires. You can make the USB drive today and use it next month.
- The code is not your HexOS password and not your server's admin password.
- The standard installer, which needs a monitor and a keyboard, has no installer code.
- An installer written with another tool, such as Balena Etcher, has no installer code.

The installer code is not the code on your server's screen. A server with a monitor shows its own code of 8 characters, which changes every 10 minutes. The last one still works for a short while. HexOS accepts either code in the same place.

## Where to find it

HexOS Imager shows the code under **Installer code** in two places:

- Below the progress bar while it writes the USB drive.
- On the **Flash Completed!** screen when it has finished.

<details>
<summary> The installer code on the Flash Completed screen </summary>

![Flash Completed screen in HexOS Imager with the installer code, Copy, a QR code labeled Scan to open HexOS and the Open HexOS button](/installer-code/imager-flash-completed.png){.medium .framed}
</details>

HexOS Imager does not save the code and cannot show it again. After you click **Flash another** or close HexOS Imager, the code is only on the USB drive.

Before you leave the **Flash Completed!** screen, do one of these:

- Write the code down.
- Click **Copy** and paste the code somewhere private, such as a password manager.
- Scan the QR code labeled **Scan to open HexOS** with your phone.
- Click **Open HexOS**.

## Use the code

There are two ways to use the code. Both end on the **Install HexOS** screen with your server confirmed.

### Open the link from HexOS Imager

1. On the **Flash Completed!** screen, click **Open HexOS** to use this computer. To use your phone, scan the QR code with its camera.
2. Sign in with your HexOS email and password if HexOS asks.
3. Plug the USB drive into your server and turn the server on, if you have not done so yet. The page says **Waiting for your server** until the server has started.
4. Leave the page open. When the server has started, the **Install HexOS** screen opens by itself. Check that it says **We confirmed this is your server.**
5. Click **Continue** and follow [Name your server and choose a password](/getting-started/installation/InstallGuide#name-your-server-and-choose-a-password) in the installation guide.

### Type the code in the Command Deck

1. Start your server from the USB drive and wait about a minute.
2. Go to [deck.hexos.com](https://deck.hexos.com) and sign in. This opens the Command Deck.
3. Click **Find my server**.
4. Click **Having problems?**, then **entering the code**. The **Enter a code** dialog opens.

<details>
<summary> The link to enter a code under Having problems </summary>

![Having problems dialog with the entering the code link at the end of the list](/installer-code/having-problems-entering-the-code.png){.medium .framed}
</details>

5. Type the code in **Code**. Capital letters and hyphens are optional.
6. Click **Connect**. The **Install HexOS** screen opens. Check that it says **We confirmed this is your server.**

<details>
<summary> Enter a code </summary>

![Enter a code dialog with an installer code typed in the Code field and the Connect button](/installer-code/enter-a-code.png){.medium .framed}
</details>

The **Enter a code** dialog opens from two other places too. When HexOS finds no server, the card says **If your server is on another network, use a code from HexOS Imager or from your server's screen.** Click **Enter a code** there. On the **Install HexOS** screen, the **Enter a code** card appears under **Other ways to show that the server is yours** after **Check my network** could not confirm your network.

## What "Waiting for your server" means

The code exists as soon as HexOS Imager writes the USB drive. HexOS only learns about the code when a server starts from that USB drive and connects to the internet. Until then, there is no server for the code to lead to.

The page you open from HexOS Imager waits for that moment. It says **Waiting for your server** and **This page is waiting for the code** with your code. It checks again every few seconds and carries on by itself.

<details>
<summary> Waiting for your server </summary>

![Waiting for your server page that shows the installer code it is waiting for](/installer-code/waiting-for-your-server.png){.medium .framed}
</details>

While the page waits:

1. Check that the code on the page is the code HexOS Imager shows.
2. Plug the USB drive into your server.
3. Check that the server's ethernet cable is connected to your router or network switch.
4. Turn the server on and wait a few minutes.

The page stops after 30 minutes and says **We stopped waiting for your server**. Click **Try again** to wait again, or **Find my server** to look for the server on your network.

<details>
<summary> We stopped waiting for your server </summary>

![We stopped waiting for your server page with the Try again and Find my server buttons](/installer-code/stopped-waiting.png){.medium .framed}
</details>

If you type the code before the server has started, the **Enter a code** dialog says **No server has started with this code yet. Check the code against HexOS Imager. Check that your server has started from the installer.** Wait a minute and click **Connect** again.

If the server never starts from the USB drive, see [If your server does not start from the USB drive](/getting-started/installation/InstallGuide#if-your-server-does-not-start-from-the-usb-drive).

## Keep the code private

Treat the code like a key to the server. Anyone who has the code and a HexOS account can set up a server that is started from your USB drive. They can do it from any network. Setting up a server includes choosing a drive to erase.

- Share the code only with HexOS support. HexOS support may ask for the code to find your install.
- Never share the code in a public channel, such as Discord or a forum. This includes a photo or screenshot that shows it.
- Do not leave the code on a note beside the USB drive.

The code stops being useful early:

- The code only works while a server is running the installer from that USB drive.
- Once someone has shown that the server is theirs, in any way, the code stops working for everyone else. It works again the next time a server is started from that USB drive.
- Once the install has started, the code does nothing more on that server. It does nothing on a server that runs HexOS.

### If the server's screen names an account that is not yours

A server with a monitor shows who is setting it up. Once someone has shown that the server is theirs, the server's screen names that HexOS account. The account is partly hidden, as in `j***@e***.com`, and the line ends with **is setting up this server from HexOS.** The next line says **If that is not you, restart this server.**

<details>
<summary> The server's screen names the account that is setting it up </summary>

![Server screen with a partly hidden account that is setting up this server from HexOS, and the line If that is not you, restart this server](/installer-code/server-screen-owner.png){.medium .framed}
</details>

If the account is yours, nothing is wrong. If it is not yours, someone else has used your installer code:

1. Restart the server. With a keyboard, choose **Restart** on the server's screen. Without one, press the power button once to turn the server off, then press it again to turn it on. The restart ends the other person's connection to your server.
2. When the screen says **This server is ready for HexOS.** again, show that the server is yours before anyone else does. Use **Check my network** or the code on the server's screen, not the installer code.
3. Make a new installer before you use the USB drive again. Write the USB drive again with HexOS Imager, because the old code is known to someone else.

If the other account appears again before you can do step 2, turn the server off, write the USB drive again and start the server from the new installer.

Without a monitor you cannot see this line. If you think someone else knows your code, turn the server off, write the USB drive again and start the server from the new installer.

## If you lose the code

A lost code is not a problem. Nothing on your server or your account depends on it. Use one of these instead:

- **Check my network.** Put your phone or computer on the same network as the server, then click **Check my network** on the **Install HexOS** screen. Most owners never need the code.
- **A phone on your server's network.** If your computer is on another network, click **Use a phone on your server's network** on the **Install HexOS** screen.
- **The code on your server's screen.** Connect a monitor to the server. The screen shows a code of 8 characters. Type it in the **Enter a code** dialog.
- **A new code.** Write the USB drive again with HexOS Imager. It makes a new code, and the old code stops working because it is no longer on the USB drive.

The first three are described in [Show that the server is yours](/getting-started/installation/InstallGuide#show-that-the-server-is-yours).

## Before you give an installer to someone else

Write the USB drive again with HexOS Imager before you hand it over. This gives it a new code. If you skip this, you still know a code that works on any server the other person starts from that USB drive.

The other person needs the new code only if their phone or computer cannot be on the same network as their server. It is simplest when they write the USB drive themselves, because then only they see the code.

## One USB drive and more than one server

You can use the same USB drive for several servers, one after another. Install HexOS on the first server, remove the USB drive, then start the next server from it. The same code works for each server in turn.

The code does not work while two servers that carry it are both waiting to be installed. HexOS refuses the code for both servers and says **More than one server has started with this code. Use Check my network, or the code on your server's screen.**

HexOS will not guess which server is yours. An install erases a drive, so a wrong guess could erase a drive in the wrong server.

This usually has one of two causes:

- The same USB drive started two servers, and both are still on and waiting.
- The USB drive was copied, so two USB drives carry the same code.

Use a way that points at one server instead:

- Put your phone or computer on the same network as the server. Click **Install HexOS** on that server's row, then click **Check my network**.
- Connect a monitor to that server and type the code on its screen in the **Enter a code** dialog.

Both are described in [Show that the server is yours](/getting-started/installation/InstallGuide#show-that-the-server-is-yours).

## Questions and answers

### I closed HexOS Imager before I wrote the code down. Do I have to start again?

No. Start your server from the USB drive and use **Check my network** from a phone or computer on the same network. If you need a code, write the USB drive again to get a new one.

### Does the code expire?

No. It works for as long as that installer is on the USB drive.

### Do I need the code after HexOS is installed?

No. You can throw the note away. Erase the USB drive or write it again before you give it to someone else.

### Is this the code on my server's screen?

No. The code on your server's screen has 8 characters and changes every 10 minutes. The last one still works for a short while. The installer code has 12 characters and does not change. You can type either one in the **Enter a code** dialog.

### I used Balena Etcher. Where is my code?

There is none. Only HexOS Imager writes an installer code. Use **Check my network**, a phone on your server's network, or the code on your server's screen.

### HexOS says "No server has started with this code yet."

Your server has not connected to HexOS yet, or one character of the code is wrong. Compare the code with the one HexOS Imager showed. Check that the server is on, that it started from the USB drive and that its ethernet cable is connected.

### HexOS says "A code has 8 or 12 characters."

A character is missing, or there is one too many. Check the code and type it again.

### HexOS says "More than one server has started with this code."

Two servers that are waiting to be installed carry the same installer code, so HexOS refuses the code for both. Use **Check my network**, or the code on that server's screen. See [One USB drive and more than one server](#one-usb-drive-and-more-than-one-server).

### HexOS says "Too many codes were tried."

HexOS says this after several wrong codes. Wait 10 minutes, check the code, then try again.

### Can someone who finds my code get into my server?

Not after HexOS is installed. The code does not open a server that already runs HexOS, and it does not open your account. While a server is still running the installer from that USB drive, a person with the code could install on it and erase a drive. This is why the code should stay private until your install has started.

### Can I use one USB drive for two servers?

Yes, one after another. See [One USB drive and more than one server](#one-usb-drive-and-more-than-one-server).

> **Help:** Still stuck? See [Installation issues](/troubleshooting/installation) or ask in the [HexOS Discord Community](https://discord.gg/fCW2htvYdz). Do not post your installer code there.
{.is-troubleshooting}
