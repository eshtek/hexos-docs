---
title: Storage and drive issues
description: Drives not recognized, pool creation problems
published: true
date: 2026-08-20T19:30:00.000Z
tags: 
editor: markdown
dateCreated: 2026-08-20T18:00:00.000Z
---

# Storage and drive issues

## Drive not recognized

If your drives aren't showing up:

1. **Physical connections**
   - Ensure all SATA/power cables are properly connected
   - Try different SATA ports or cables
   - Check that drives spin up during boot

2. **Drive compatibility**
   - Verify drives are supported by your hardware
   - Check for any drive-specific firmware requirements

3. **Power supply**
   - Ensure adequate power supply capacity for all drives
   - Check that all power connectors are secure

### Drive shows its name and serial number but 0B size

Sometimes a drive shows its vendor, model and serial number but reports a size of 0B, and the system logs a `Device not ready` error. This means the drive's controller answers basic identification requests but does not accept the commands it needs to read or write data. The drive is effectively dead. Try a different cable and port to rule out a connection problem. If the drive still shows 0B, it likely needs a warranty replacement.

### Drive is detected but cannot be read

A drive can be detected and identify itself on the bus but still be broken inside. Suspect an internal failure if all of these are true:

- The drive cannot read its first block (logical block 0) or its partition table.
- Every read fails with a `Not Ready` error that says a power cycle is required.
- The errors continue after a full power cycle.

This points to a fault inside the drive, such as the heads, the preamp, the servo or corrupted system-area data. It cannot be fixed in place, and it is not a cable problem. The drive needs a warranty replacement.

If the failed drive was a new drive you were only adding, your existing pool and its data are not affected.

### Adding a drive fails with "Logical unit not ready, power cycle required"

Sometimes adding a drive to a pool fails shortly after a success message, and the system log shows `Logical unit not ready, power cycle required`. This means the drive's firmware has hung. The drive refuses all reads and writes until it loses power. A restart does not fix it, because the drive stays powered during a restart.

1. Shut down the server completely and wait about 30 seconds. You can also unplug the whole machine.
2. Turn the server on and try adding the drive again.

## Pool creation issues

Problems creating storage pools:

1. **Drive preparation**
   - Drives must be unpartitioned for ZFS pool creation
   - Use the HexOS interface to wipe drives if needed

2. **Insufficient drives**
   - Mirror pools require at least 2 drives
   - RAIDZ1 requires at least 3 drives
   - RAIDZ2 requires at least 4 drives

### Drive fails to form a pool because of its block size

A drive that fails to form a pool may need to be reformatted to match its native block size.

1. Open TrueNAS in your browser and sign in. Click **System** > **Shell**.
2. Run `sudo sg_readcap -l /dev/sdX` to see the drive's logical block size. Replace `sdX` with your drive's device name.
3. If the drive has a 4096-byte native block size, reformat it with `sudo sg_format --format --size=4096 --fmtpinfo=0 --pfu=0 /dev/sdX`. Use `--size=4096` instead of `--size=512`.

> **Danger:** Formatting a drive erases everything on it. Check the device name carefully and copy anything you need first.
{.is-danger}

> **Tip:** To reformat several drives at the same time, a shell loop that runs `sg_format` in the background for each drive should work. Use each drive's real device name, with letters, such as `sda`, `sdb` and `sdc`, not numbers.
{.is-tip}

### Used SAS drive fails because of DIF formatting

A used SAS drive can fail to provision because it is formatted with DIF (data integrity field, also called protection information). To fix it, do a full low-level reformat in TrueNAS. This can take up to half a day, depending on the drive size.

1. Open TrueNAS in your browser and sign in. Click **System** > **Advanced**.
2. Under **Access**, click **Configure**. Set **Session Timeout** to `86400`, then click **Save**. This keeps your session from expiring while the format runs.
3. Click **System** > **Shell**.
4. Run `sudo sg_format --format --size=512 --fmtpinfo=0 --pfu=0 /dev/sdX`. Replace `sdX` with your drive's device name.

> **Danger:** This reformat erases everything on the drive. Check the device name carefully before you run the command.
{.is-danger}

**Related:** [Drive failure](/troubleshooting/drive-failure) — replace a failed or failing drive without losing data
