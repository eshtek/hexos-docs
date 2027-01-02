---
title: Why you should avoid USB attached drives for data pool disks
description: 
published: true
date: 2026-08-20T19:30:00.000Z
tags: 
editor: markdown
dateCreated: 2026-06-08T15:43:33.887Z
---

# Why you should avoid USB attached drives for data pool disks

> **Warning:** HexOS and TrueNAS do not recommend USB-connected drives in a storage pool. A USB connection can drop without warning, which can take the pool offline and put its data at risk.
{.is-warning}

This subject has been coming up quite often since about 2022. Perhaps because TrueNAS SCALE has brought forth some attention to TrueNAS in general and ZFS in particular.

Please note that this is about USB attached storage for ZFS data pools. On occasion, people use USB drives, (flash, USB->SATA, USB->NVMe, etc…), for booting. In general, these do work acceptably, (when not using the cheapest USB flash drives). Though, it is always recommended to back up your configuration in case of boot drive failure.

We do not recommend booting HexOS from a USB-connected SSD, such as a SATA SSD on a USB adapter. If you do, it should work just as well as it does on TrueNAS.

Some of the points also apply to Thunderbolt enclosures. But, Thunderbolt might even be worse because the drivers would be even less tested than USB on TrueNAS Core or SCALE.

Here is my take on why USB attached storage would make a poor selection for ZFS data pool device. Not all of them will apply in all circumstances.

## Connection and hardware issues

- The connector is not latched, which may lead to inadvertent disconnects.
- Multi-drive USB enclosures funnel all traffic through a single USB port, which may limit drive speed as they share bandwidth. This becomes especially problematic during scrubs or disk replacements. Worse, if there is inadequate cooling.
- USB attached SATA disks may use the same serial number, confusing software that attempts to detect multipathed disks.
- Some multi-drive USB enclosures use a very lightweight RAID controller chip, which sometimes can be set to JBOD. This is NOT the same as direct pass-through from an HBA.

## Performance and compatibility issues

- Using USB 2.0 is too slow for many NAS functions.
- Using USB without UASP feature, (on BOTH sides), wastes CPU time and reduces performance.
- Some USB enclosures are not intended for continuous or extended use. Which ZFS will do in a scrub or resilver, potentially causing the drive to get so hot, it / they may fail.
- USB device chips tend to be as cheap as possible, potentially having unknown bugs, either firmware or logic, that high throughput systems like TrueNAS with ZFS can expose.

## System integration issues

- Some USB controllers are funneled using hubs on the system board. This hub may have other functions attached to it, like your keyboard or mouse USB port. Unless you know which ports do this, you may inadvertently use the "wrong" USB port.
- Many USB to SATA adapters do not pass through SMART data, so monitoring a USB attached SATA drive for preemptive failure is problematic.
- A host side powered USB port can hit 500mA on a standard 2.0 type A plug and it simply turns off. So if you use a hub, and mix powered and unpowered devices, it's possible for the hub to exceed 500mA and your disks get disconnected despite having their own power source.

## Power supply issues

Power for external USB devices, that can't be powered from host:

- External power bricks usually have press fit power connections, not latched. Thus, they can come loose, or be accidentally pulled.
- External power bricks may have long cables that get in the way, so they may get unplugged.
- USB disk chassis that need external power, likely don't support redundant power. But, an actual server computer may.
- If using a UPS on the server side, it would be necessary to include any USB power bricks onto the UPS, for any USB pool member disks.
- When using multiple external USB disks that require their own power supplies, you increase the potential for failure with each power supply.

## When USB storage is acceptable

All that said, USB attached storage does have a place with TrueNAS:

- Occasionally USB has to be used as the boot device connection method, (or better yet, boot mirror).
- Importing data to a NAS via USB storage may be faster than network copies.
- Backup disks attached via USB for temporary connection can be used successfully.

For the last, a failed backup can often be repeated without data loss. Coupled with planning and best practices, ZFS snapshots can preserve the previous backup, limiting the loss if it can't be repeated.

## Copy files from a USB or external drive to your pool

You can copy files from a USB or external drive into a HexOS folder from the TrueNAS shell. The drive is only connected for the copy and is not added to the pool.

1. Plug the drive into your server.
2. Open the TrueNAS web interface: in the [HexOS Deck](https://deck.hexos.com), open **Settings**, click the **TrueNAS** button, then click the **TrueNAS** launch button.
3. Click **System** > **Shell**.
4. Run `lsblk -o NAME,SIZE,FSTYPE,LABEL,MODEL` to find the drive. Find your USB drive by its size and model, then use the partition listed under it, such as `sdb1`. Do not pick a partition whose **FSTYPE** is `zfs_member`, because that drive is part of a pool.
5. Create a temporary folder to mount the drive on: `sudo mkdir -p /mnt/temp_import`
6. Mount the drive read-only: `sudo mount -o ro /dev/sdb1 /mnt/temp_import`. Replace `sdb1` with your drive's partition name. If the shell says the filesystem type is unknown, TrueNAS cannot read that drive's format.
7. Copy the files into a new subfolder: `sudo rsync -rltvP /mnt/temp_import/ /mnt/your_pool/your_folder/usb_import/`. Replace `your_pool` with your pool's name and `your_folder` with the HexOS folder you are copying into. Run `ls /mnt/your_pool/your_folder` first and if `usb_import` is already there, use a different new name, so the copy cannot replace any of your existing files.
8. When the copy finishes, unmount the drive: `sudo umount /mnt/temp_import`
9. Disconnect the drive.
10. From another computer, open the folder and check that you can open and change the copied files. The copies are owned by `root`, and some can keep restrictive permissions from the drive. If you can't open them, see [Repair access to a folder](/features/folders/repair-access).

> **Warning:** Unmount the drive before you unplug it. Check the drive name carefully before you mount it.
{.is-warning}
