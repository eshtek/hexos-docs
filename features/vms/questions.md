---
title: Virtual Machines questions and answers
description: Answers to common questions about connecting to a VM, USB devices, graphics cards, networking and the Plex VM.
published: true
isPublished: true
date: 2026-12-11T00:00:00.000Z
tags: vm, vms, questions, troubleshooting, usb, plex
editor: markdown
dateCreated: 2026-12-11T00:00:00.000Z
---

# Virtual Machines questions and answers

This page answers questions people often ask about Virtual Machines (VMs) on HexOS. A VM is a complete computer that runs inside your server. The answers are short. They give the steps or link to the guide that has them.

> **Info:** Virtual Machines is in beta. Screens may change. [What beta means](/features/vms#what-beta-means)
{.is-info}

## Connecting to a VM

### Why can I see the preview but not connect to my VM?

The **Preview** picture and **Connect** work in different ways. The picture is sent to you through HexOS. **Connect** opens the VM's screen straight from your server. For Home Assistant OS and Plex Media Server from the catalog, it normally opens the VM's own web page, straight from the VM. Either way, your browser must be able to reach your server on your home network.

When your browser cannot reach your server, a note above the buttons says **This VM's screen runs on your server, so opening it needs a connection from your own network. Your server isn't reachable from here right now.** The VM's screen cannot be opened while the note shows, and **Connect** is usually gray. On a Windows VM that is running, **Connect** can still download a **Remote Desktop** file. The note is about your browser's connection. It does not mean anything is wrong with your VM, and you do not need to reinstall it.

<details>
<summary> Connect is gray and the note explains why </summary>

![connect-not-reachable.png](/vm-questions/connect-not-reachable.png){.medium .framed}
</details>

Work through these checks in order. Stop when **Connect** works.

1. Check that the VM is on. Hold your mouse pointer over **Connect**. If it says **Power on this VM to connect.**, click **Power on** and wait until **Status** reads **Running**.

<details>
<summary> Connect on a VM that is turned off </summary>

![connect-power-on.png](/vm-questions/connect-power-on.png){.medium .framed}
</details>

2. Use a computer, phone or tablet that is on the same home network as your server. Away from home, your browser needs a route to your home network that you set up yourself, such as a VPN or a reverse proxy. See [VM console and remote access](/features/vms/remote-access).

3. Click your server's name at the top of the Command Deck. If the line under the name ends with **Through HexOS Cloud**, your browser is not talking to your server directly. Click **Open local deck**. HexOS tries to open your server's own Command Deck. Sign in if it asks you to.

<details>
<summary> Open local deck under the server's name </summary>

![open-local-deck.png](/vm-questions/open-local-deck.png){.medium .framed}
</details>

4. In the local deck, click **VMs**, then **Installed VMs**. Click your VM and check **Connect** again.

If **Open local deck** does not open your server, your browser may be blocking websites from reaching devices on your home network. Follow [Let the Command Deck use local access for you](/troubleshooting/local-access#let-the-command-deck-use-local-access-for-you), then [If the address cannot be reached](/troubleshooting/local-access#if-the-address-cannot-be-reached).

While HexOS is still setting up a new VM, a gray **Setting up** button shows, and the VM's screen and power controls are locked. They unlock when setup is done. For Windows they unlock sooner, once setup reaches **Installing Windows updates**. If HexOS shows **Action needed**, do not wait. Follow what it asks. See [While it is being set up](/features/vms#while-it-is-being-set-up).

### How do I open Home Assistant or Plex in my browser?

Home Assistant OS and Plex Media Server have their own web page. For these VMs, **Connect** normally opens that web page. HexOS calls it the **Web UI**.

1. Go to **VMs** > **Installed VMs** and click the VM.
2. Check that **Status** reads **Running**, then click **Connect**. The VM's web page opens in another browser tab. If the VM's screen opens instead, click the arrow beside **Connect** and click **Web UI** if it is listed.

<details>
<summary> Connect on a Home Assistant VM </summary>

![appliance-connect.png](/vm-questions/appliance-connect.png){.medium .framed}
</details>

The page comes from the VM itself, at the VM's own address. HexOS shows the VM's address beside **IP Address**. To open the same page on another device, wait until the VM's own web page is showing, then copy the full address from your browser's address bar. Keep everything in it, including any number after a colon, such as `:8123`.

That address works only from a device that can reach your home network. If the page opens on one device but not on another, the VM's web page is working. Check the second device. It must be able to reach your home network. A VPN, firewall or security app on that device can also block the page. HexOS does not control those.

If **Connect** is gray, see [Why can I see the preview but not connect to my VM?](#why-can-i-see-the-preview-but-not-connect-to-my-vm) above.

### Why won't Home Assistant open after I restore a backup?

A backup can move Home Assistant to a different port. The port is the number after the colon in the web address. **Connect** may still open the old address.

Open Home Assistant directly as soon as the restore finishes. If Home Assistant asks you to confirm the new network settings, you have five minutes before it switches back to the previous port.

1. Go to **VMs** > **Installed VMs** in HexOS. Click your Home Assistant VM. Find **IP Address** in the VM details, as shown in the picture above.
2. In a new browser tab, type `http://` followed by the VM's IP address. Add `:30103` for the TrueNAS app or `:8123` for the HexOS app. If your old app used a different port, use that number instead. For example, for port 8200, open `http://192.168.1.62:8200` with your VM's IP address. For port 80, leave off the colon and number.
3. Sign in to Home Assistant as an administrator. Confirm the new network settings if asked. If the five minutes have passed and the page does not open, try the VM's previous address. On a new VM, that is usually `http://` followed by the IP address alone.

<details>
<summary> Sign in to Home Assistant after the restore </summary>

![Home Assistant sign-in page](/vm-questions/home-assistant-sign-in.png){.medium .framed}
</details>

**Connect** checks only ports 80, 8123 and 30103. If you use a different port, bookmark the working address and use it instead of **Connect**.

For one of the three supported ports, keep the VM's page open in the Command Deck for about ten minutes. Click **Connect**. It should open Home Assistant.

If the working address uses a supported port but **Connect** still opens the old one, wait until the restore is complete and save any open work in the VM. Click **Power** > **Reboot** in HexOS and confirm. This interrupts Home Assistant. Keep the VM's page open for another ten minutes after it starts, then try **Connect** again.

<details>
<summary> Reboot in a running VM's Power menu </summary>

![Power menu with Reboot](/vms-power-menu.png){.medium .framed}
</details>

## Networking

### Why can my VM reach the internet but not my server's shared folders?

On a server without a network bridge, a VM cannot reach the server it runs on at the server's usual address. The VM can still have internet access. HexOS gives the server a second address for its VMs to use. Once the server has that address, a VM's details show it as **Address inside this VM**. Use that address from inside the VM. All the VMs on the server share it.

[Open shared folders from a Virtual Machine](/features/vms/network-shares) shows where to find the address and how to connect from Windows, Linux Mint and Ubuntu, with a picture for each step.

### Why does my router list a device named hexos-vm-gateway?

It is part of HexOS, not an unknown device. When your server has VMs and no network bridge, HexOS adds a small network connection on the server so its VMs can reach it. It is called the VM gateway. It gives your router the name `hexos-vm-gateway-` followed by six characters. To check that an entry is the VM gateway, or if your router shows a different name, compare the entry's address with the one HexOS shows as **Address inside this VM**.

People also ask:

- **Can I give it a fixed address?** The VM gateway asks your router for its address, the same way your phone or laptop does. It always identifies itself to your router in the same way, so a router can keep giving it the same address. To make sure of that, reserve the address in your router. Routers usually call this a DHCP reservation. Your router's manual has the steps. HexOS has no setting for typing in an address yourself.
- **Can I remove it?** Leave it in place while you have VMs. Your VMs use it to reach your server's shared folders. HexOS checks for it regularly. If it is removed on the server, HexOS adds it again, usually within an hour. You do not need to remove it from your router's device list. Removing it there does not remove it from your server.
- **When does it go away?** HexOS removes the VM gateway from the server when the server has no VMs left, or when its VMs use a network bridge.
- **Can other devices use that address?** No. It is for the server's own VMs. On every other device, use your server's usual address.

For more detail, see [Choose the right address](/features/vms/network-shares#choose-the-right-address) and [Reaching a VM through a VPN](/features/vms/remote-access#reaching-a-vm-through-a-vpn).

## USB devices and graphics cards

### Can I give a VM a USB hub and everything plugged into it?

Not as one item. HexOS has no way to pick a hub and everything plugged into it in one step. There are two other ways.

**Hand over each device by itself.** This is the simpler and safer way. While you set up a VM, the **Hardware** step lists your USB devices under **USB devices (optional)**. Check each device you want the VM to have, including each device that is plugged into the hub. You can pick up to 4 USB devices this way.

<details>
<summary> USB devices on the Hardware step </summary>

![usb-devices.png](/vm-questions/usb-devices.png){.medium .framed}
</details>

If a device you gave to a VM is unplugged later, the VM may not start until you remove it from the VM. See [Start a VM after disconnecting a USB device](/features/vms/disconnected-usb).

**Hand over a whole USB controller.** A USB controller is the part of your motherboard, or an add-in card, that a group of USB ports is wired to. A VM that has the controller gets every port on it, and every hub and device plugged into those ports. When you set up a custom VM, HexOS offers this on the path that also gives the VM a graphics card of its own:

1. Start a custom VM. On **How will you access this VM?**, click **Passthrough**, then click **Continue**.

<details>
<summary> Choosing Passthrough </summary>

![access-passthrough.png](/vm-questions/access-passthrough.png){.medium .framed}
</details>

2. On the **Device passthrough** step, choose the graphics card under **Graphics**, then choose the controller under **USB controller (for keyboard and mouse)**. The picture in the next answer shows this step.

Read this before you hand over a USB controller:

- **Your server loses every port on that controller while the VM runs.** That can include the port your server's own keyboard is plugged into.
- **You cannot tell from the outside which ports share a controller.** The shape of a port, such as USB-C, and its speed, such as USB 3.2, do not tell you. A USB-C port or a fast port is not necessarily on its own controller, and one controller can provide separate USB 2 and USB 3 ports. The manual for your motherboard or add-in card may tell you. If you cannot tell, hand over each device by itself.
- **HexOS leaves out a controller that your server needs,** such as one with a USB drive from one of your pools, or a USB network adapter that your server uses, plugged into it. HexOS cannot know about everything else you rely on. Before you hand over a controller that HexOS offers, check what is plugged into its ports.

> **Warning:** On some servers, handing a USB controller to a VM makes the whole server restart or freeze when the VM starts or stops. Everything running on the server stops with it. This can happen even when HexOS offers the controller. If your server restarts or freezes when the VM starts or stops, leave that VM off. Before you start it again, ask for help in the [HexOS Discord Community](https://discord.gg/fCW2htvYdz) or [contact HexOS support](mailto:support@hexos.com).
{.is-warning}

HexOS marks a device **May crash server** when that kind of hardware has taken servers down, or when your server went down unexpectedly while a VM had the device. It asks before it lets you pick a marked device. Click the **X** to go back without picking the device. A device without that mark is not guaranteed to be safe. HexOS only knows about problems that have already happened. A graphics card can carry a different mark, **Only graphics card** or **Server's own screen**, when your server itself relies on that card.

<details>
<summary> The question HexOS asks about hardware that may crash your server </summary>

![crash-question.png](/vm-questions/crash-question.png){.medium .framed}
</details>

For everything a VM needs before it can use a graphics card and a USB controller, see [Passthrough requirements for VMs](/features/vms/passthrough-requirements).

### How do I find which USB controller a device is on?

You can match a USB device to its controller from the TrueNAS shell.

1. Stop the VM. Leave the device plugged into the port you want to check.
2. Open TrueNAS in your browser and sign in. Click **System** > **Shell**.
3. Run these commands one at a time:
   - `lsusb`
   - `lsusb -t`
   - `readlink -f /sys/bus/usb/devices/usb*`
   - `lspci -nn | grep -i usb`

Together, the results let you match the device's USB bus to the PCI controller it is attached to. Use that to choose the controller you hand to the VM.

### Where do I pick my graphics card's own USB controller?

Usually you do not need to pick it. Some graphics cards have a USB-C port. The controller for that port is part of the card, like the card's sound. When HexOS finds such a controller on the card, the VM has to take it together with the card.

When you choose such a card, HexOS adds the card's own parts for you:

- On the **Device passthrough** step, the card's USB controller appears under **USB controller (for keyboard and mouse)** with the words **Needed by card**. You cannot remove it there, because the card cannot go to the VM without it.
- If you give the VM a card on the **Hardware** step instead, the card is one row under **PCI devices (optional)**. Checking that row takes the card's own parts with it.
- A USB device plugged into that controller goes to the VM with the card. HexOS marks it **On card** in the USB list, and it cannot be picked by itself.

If you do not see **Needed by card**, HexOS did not find a USB controller on the card. Do not count on the card's USB-C port going to the VM.

<details>
<summary> A graphics card's USB controller marked Needed by card </summary>

![usb-controller-needed-by-card.png](/vm-questions/usb-controller-needed-by-card.png){.medium .framed}
</details>

Before the Command Deck update of November 27, 2026, HexOS could leave a card's USB controller behind, and the VM could not start. If you set up a VM before that date and it will not start with its graphics card, ask for help in the [HexOS Discord Community](https://discord.gg/fCW2htvYdz) or [contact HexOS support](mailto:support@hexos.com).

### Can my apps keep one graphics card while a VM uses another?

Yes. For example, the Plex app can keep using the graphics built into your processor while a VM has a separate graphics card. You do not need to stop Plex or move it into a VM. You choose this for each card in **Settings**.

1. Go to **Settings** and click **Graphics cards**. Each card that a VM could use has its own section. The **Graphics cards** tile shows only when your server has such a card.

<details>
<summary> Graphics cards in Settings </summary>

![graphics-cards-settings.png](/vm-questions/graphics-cards-settings.png){.medium .framed}
</details>

2. Find the card you want your VM to have. Click the list beside **How it's shared** and click **Reserve for VMs**. You cannot reserve your server's last graphics card for VMs, so **Reserve for VMs** is gray for that card.

<details>
<summary> The three ways to share a card </summary>

![graphics-cards-mode.png](/vm-questions/graphics-cards-mode.png){.medium .framed}
</details>

3. Find the card you want your apps to keep. If its list reads **Reserve for VMs** or **Share automatically**, click the list and click **Keep for apps**. When you set up your VM, pick only the card you reserved for VMs.

The three choices mean:

- **Keep for apps**: your apps always have this card. After you choose this, the card cannot be picked for a VM. A card with no saved choice also reads **Keep for apps**, and it can still be picked for a VM. That is why step 3 says to pick only the card you reserved.
- **Reserve for VMs**: only VMs use this card, so starting a VM with it never interrupts your apps. When you switch a card to this choice, the apps restart once.
- **Share automatically**: your apps use this card until a VM starts with it. The apps that can use the card restart when the VM starts and when it stops. With Intel and AMD graphics, that can include an app that uses your other card. While the VM runs, the apps use your other graphics. If this is your server's only graphics card, they have no graphics card while the VM runs.

> **Info:** These choices decide which card your apps may use. They do not change what an app can do with a card. Whether Plex can use a card to convert video depends on Plex and on the card. If **Graphics cards** says a card comes back to your apps when the server restarts, your apps cannot use that card until you restart the server.
{.is-info}

## Plex VM

### How does Plex get updates in a VM, and why does Plex say "An update is available. Please install manually."?

HexOS does not currently update Plex inside the Plex VM. On first boot, the VM installs one fixed version of Plex (1.43.4.10903). It does not add Plex's update repository, so nothing downloads newer versions of Plex.

Plex shows the **An update is available. Please install manually.** banner on every Linux install, because Plex cannot update itself there. The banner does not mean something is wrong with your VM.

For everything else about this VM, see [Plex Media Server VM](/features/vms/plex-media-server).

### Can a Plex VM read media folders on more than one pool?

Yes, when **Shared folders** is available for your server. A Plex VM reads six of your HexOS folders from the start. With **Shared folders** on the VM's **Disks** tab, you can connect more folders, including folders on other pools. Your files stay where they are, and one Plex library can include folders from several pools.

Follow [Add folders to a Plex VM](/features/vms/shared-folders). It has a picture for each step.

## Setting up a VM

### Why does HexOS say my server supports one virtual CPU per VM?

Some processors can give a VM only one virtual CPU. A virtual CPU is a processor core that your server lends to a VM. HexOS asks your server about this limit before it downloads the installer for a VM. If the VM needs more than one virtual CPU and your server reports the limit, HexOS stops and tells you then. It does not guess from the processor's model name.

A system that can run with one virtual CPU can still be installed with one. A system that needs more cannot run on that server. See [One virtual CPU per VM](/features/vms/one-cpu-limit).

## If your question is not here

Start with the [VMs guide](/features/vms). Its [Known issues](/features/vms#known-issues) list says what we are still working on.

> **Help:** Ask in the [HexOS Discord Community](https://discord.gg/fCW2htvYdz) or [contact HexOS support](mailto:support@hexos.com). Say which VM you are using, what you clicked, and the exact message you saw. Do not send passwords.
{.is-troubleshooting}
