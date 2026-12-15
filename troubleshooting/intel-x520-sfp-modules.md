---
title: Intel X520 cards and SFP+ modules
description: Why an Intel X520 10 gigabit port stays down with some SFP+ modules, and the setting that lets it use them
published: true
date: 2026-12-13T00:00:00.000Z
tags: troubleshoot, network, hardware
editor: markdown
dateCreated: 2026-12-13T00:00:00.000Z
---

# Intel X520 cards and SFP+ modules

The Intel X520 is a popular 10 gigabit card for home servers, and many used ones are sold cheaply. It is built on the Intel 82599 chip. The SFP+ models (such as the X520-DA1, DA2, SR1 and SR2) take SFP+ modules: a fiber transceiver, a copper RJ45 module or a direct-attach cable.

The card's driver checks each module when it starts. Unless the module is one Intel approved, the driver refuses it and the port stays down. A fiber or RJ45 module from another brand can work perfectly well, but the card won't use it until you change one setting.

> **Info:** Direct-attach cables from any brand always work, and so do Intel-coded modules. Some X520 cards are also set at the factory to accept any module. If your port is up and working, there is nothing to do.
{.is-info}

> **Requirement:** The steps below need the TrueNAS web interface. If the X520 is the only network connection in the server, connect another network port or a USB network adapter for now, or attach a monitor and keyboard to the server and choose the Linux shell from the TrueNAS console menu, then run the same commands there.
{.is-success}

## Check whether you are affected

1. Open the TrueNAS web interface: in the [HexOS Deck](https://deck.hexos.com), open **Settings**, click the **TrueNAS** button, then click the **TrueNAS** launch button.
2. Click **System** in the left sidebar, then **Shell**.
3. Run this command. Enter your TrueNAS password if it asks for one:

   ```
   sudo journalctl -k -b | grep -i "unsupported SFP"
   ```

   A line like `ixgbe 0000:03:00.0: failed to load because an unsupported SFP+ or QSFP module type was detected.` means the card refused your module since the last restart. No output means it did not.

## The fix

You will tell the driver to accept modules that Intel did not approve. TrueNAS saves this setting and keeps it across updates.

1. In the same **Shell**, check whether your server already has extra startup settings:

   ```
   sudo midclt call system.advanced.config | jq -r .kernel_extra_options
   ```

2. If the result is empty, run:

   ```
   sudo midclt call system.advanced.update '{"kernel_extra_options": "ixgbe.allow_unsupported_sfp=1"}'
   ```

   If the result was not empty, keep what is there and add the new setting after it, with a space between them. For example, if it showed `iommu=pt`, use `"iommu=pt ixgbe.allow_unsupported_sfp=1"`.

3. Restart the server from the HexOS power menu.
4. After the restart, check that the setting took effect: `cat /sys/module/ixgbe/parameters/allow_unsupported_sfp` should print `Y`, and the port should come up.

> **Warning:** Intel only tests its cards with its own modules, and the driver logs a warning that untested modules are not supported and may cause unstable operation or damage the module or the card. Use a module made for 10 gigabit SFP+ ports from a seller who lists it as compatible with Intel cards. If a module still won't link, or the connection drops, try a different module or a direct-attach cable.
{.is-warning}

## Common questions

**Does this apply to every port on the card?**
Yes. The setting applies to every X520 port in the server.

**Which module should I buy?**
An Intel-coded module, or a direct-attach cable from any brand, works without any setting. For a short run inside a rack or to a nearby switch, a direct-attach cable is the simplest choice.

**How do I undo the fix?**
Run the command from step 2 of [The fix](#the-fix) with the value you had before (use `""` if it was empty), then restart.

> **Help:** Port still down after the fix? Ask in the [HexOS Discord Community](https://discord.gg/fCW2htvYdz) with your card model, your module model and the output of the check above.
{.is-troubleshooting}

> **Contribute:** to help to improve HexOS documentation [join the #Docs channel on Discord](https://discord.com/invite/DjEp3WRHKz) today! Send feedback, suggestions or contribute a guide.
{.is-contribute}
