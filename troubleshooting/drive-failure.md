---
title: Drive failure
description: Find a failed drive and replace it in HexOS without losing data.
published: true
date: 2026-11-09T18:00:00.000Z
tags: replace, drive
editor: markdown
dateCreated: 2026-06-16T02:28:08.916Z
---

# Drive failure

This page shows how to find a drive that has failed and replace it with a new one. You do everything in HexOS. You do not need to follow any steps in TrueNAS.

When you replace a drive, HexOS copies your data onto the new drive from the other drives in the pool. This copy is called a rebuild (ZFS calls it a resilver). Your files stay available while it runs.

> **Warning:** Replace one drive at a time. Let the rebuild finish before you remove or replace another drive. Removing a second drive during a rebuild can lose the pool.
{.is-warning}

## Before you start

> **Requirement:** The new drive must be the same size as the failed drive or bigger. It must be empty or hold nothing you want to keep. For help choosing one, read [Selecting drives](/articles/selectingDrives).
{.is-success}

Check how much protection your pool has left:

1. Click **Storage** in the menu.
2. Click the pool that shows **Unhealthy** or **Drive errors**. Its info panel opens.
3. Read the protection card. It says how many more drives can fail without data loss.

<details>
<summary> Pool info panel with the protection card </summary>

![pool-info-panel.png](/drive-failure/pool-info-panel.png){.medium .framed}
</details>

> **Danger:** If the card says **No more drives can fail right now without data loss** or **This pool is not protected from drive failure**, one more failure during the rebuild would lose the data on this pool. Copy anything you cannot replace to another device first, if you can.
{.is-danger}

## Step 1: Find the failed drive

On the **Storage** screen, the pool with the failed drive shows **Unhealthy** or **Drive errors**.

<details>
<summary> Unhealthy pool on the Storage screen </summary>

![unhealthy-pool.png](/drive-failure/unhealthy-pool.png){.medium .framed}
</details>

Click the pool, then click **View drives** in its info panel.

Click the drive that shows a problem. A drive that does not work at all shows as **Missing**, with a **Faulty** badge. Its info panel says **This drive is missing and needs to be replaced.**

<details>
<summary> Missing drive and its info panel </summary>

![missing-drive.png](/drive-failure/missing-drive.png){.medium .framed}
</details>

Write down the **Serial number** from the failed drive's info panel. The same number is printed on the drive's label, so you can find the right drive inside the server. If no serial number shows, write down the serial numbers of the drives that still work instead. The drive that is not on your list is the failed one.

<details>
<summary> Drive info panel with the serial number </summary>

![healthy-drive-serial.png](/drive-failure/healthy-drive-serial.png){.medium .framed}
</details>

## Step 2: Choose how to connect the new drive

There are two ways to do this. Pick the one that fits your server.

**If your server has a free drive connection** (a free SATA port and power cable, or an empty drive bay): connect the new drive. If the failed drive's **Status** in its info panel is **Online** or **Degraded**, leave it connected for now: ZFS can still read from it during the rebuild, which is safer. If its **Status** is **Faulted** or **Removed**, ZFS no longer reads from it, so keeping it connected does not help. You can remove it when you connect the new drive. If your server cannot swap drives while it is running, shut it down first (see below), connect the new drive, then turn it back on. Go to Step 3.

**If every drive connection is in use:** you must remove the failed drive first.

1. Click the **Power** button at the top of the screen, then click **Shut down server**. Click **Yes, shutdown now**.
2. When the server is off, unplug it from power.
3. Remove the drive with the serial number of the failed drive.
4. Put the new drive in its place.
5. Check that the power and SATA cables on every drive are firmly connected.
6. Plug the server back in and turn it on.

After the server starts, the old drive shows as **Missing** in the pool. This is expected.

## Step 3: Replace the drive in HexOS

### Check the new drive first

Do this before you open the **Replace Drive** dialog.

1. Find the **Serial number** on the new drive's label.
2. On the **Storage** screen, click the drives under **Available drives** until you find the one with that serial number. If you are not sure which drive is the new one, stop here.
3. Write down its size and its **Device** name, such as `sdh`, so you can recognize it in the list later.
4. If there is a result beside **Tested**, click it to open the newest report. Before you use this drive for the rebuild, check that its newest report shows a **Thorough** test that passed.

- **The newest test failed.** Use a different drive, whichever test failed.
- **A test is still running.** Wait for it to finish, then read the report.
- **There is no report.** Click **Test drive** to start a read-only **Quick check**.
- **The Quick check passed.** If the report offers **Run thorough test**, click it and wait for the result.
- **We couldn't finish testing this drive.** Read the reason in the report. An interruption or another inconclusive result does not mean the drive failed. When the drive is available, retry a read-only test and check the new report.

If you can't read the newest report or can't get a passing **Thorough** result, stop here. This includes a report that only offers **Run full test**. Use a different drive or ask [HexOS support](https://discord.gg/fCW2htvYdz) before you continue. Do not start a **Full** test or **Burn-in** instead. Both erase the drive. See [Drive Certification](/features/storage/drive-certification).

> **Warning:** Do not rely on an older pass. When a newer test is interrupted, the drive can still show the older result beside **Tested**. Only the newest report counts.
{.is-warning}

### Start the replacement

Click the pool, then click **View drives**. Click the failed or missing drive, then click **Replace** in its info panel.

The **Replace Drive** dialog opens. Read any message it shows:

- A red or amber message means the pool has little or no protection left, or another drive is also failing. The rebuild reads every drive for hours, so copy anything you cannot replace off the pool first, if you can.
- If the pool has no protection left, the dialog also shows a box that says **I understand that this pool has no protection during the rebuild**. Click it to continue.
- If the failed drive is still connected, the dialog says to leave it connected until the rebuild finishes.

<details>
<summary> Replace Drive dialog </summary>

![replace-dialog.png](/drive-failure/replace-dialog.png){.medium .framed}
</details>

> **Danger:** The rebuild erases the drive you pick. Pick only the drive whose serial number you checked.
{.is-danger}

> **Danger:** A drive that shows as **Missing** in the pool can also be in this list, if the server can see it again. It can still hold files you need, even if it passed its test. Do not pick it as the replacement.
{.is-danger}

Click the **Select Replacement Drive** list and pick your new drive.

<details>
<summary> Select Replacement Drive list </summary>

![replacement-drive-list.png](/drive-failure/replacement-drive-list.png){.medium .framed}
</details>

Read any message that appears under the list. It tells you what HexOS knows about the drive you picked:

- **Failed its most recent drive test**: pick a different drive. This drive may not be able to hold your files safely.
- **Reported unreadable sectors**: pick a different drive, or close the dialog and run a new read-only **Thorough** test now. If HexOS doesn't offer that test, pick a different drive. Continue only if the new test passes. A pass from before this message does not count.
- **Has never been tested**: close the dialog and follow [Check the new drive first](#check-the-new-drive-first).
- **A drive test is still running**: wait until it finishes and read its report. If you continue, HexOS cancels that test.
- **HexOS couldn't check the newest test result**: what HexOS shows about this drive may be out of date. Click **Try again**. If HexOS still can't read the result, stop here until you can read the newest report and it says the drive passed.

HexOS lets you continue even with a warning. It may also be waiting for the results, so a blank space is no proof that the drive passed. Continue only when the newest report shows a **Thorough** test that passed.

<details>
<summary> Warning about a drive that failed its test </summary>

![failed-test-warning.png](/drive-failure/failed-test-warning.png){.medium .framed}
</details>

Click **Replace Drive**.

> **Tip:** If the dialog says **You need to have a suitable unused drive candidate available to replace a drive**, HexOS did not find a drive it can use. Check that the new drive is connected, is the same size as the failed drive or bigger, and is not part of another pool. On the **Storage** screen, the new drive should show under **Available drives**.
{.is-tip}

## Step 4: Wait for the rebuild to finish

The rebuild starts right away. Depending on the size of your drives and your hardware, it can take minutes, hours or even days. The pool shows a problem until the rebuild is done.

> **Warning:** Avoid restarting the server or moving drives until the rebuild finishes. A restart can lose progress and start the rebuild over.
{.is-warning}

When the rebuild is done, the pool shows as healthy again. If you left the failed drive connected, you can now shut down the server and remove it.

> **Help:** If the rebuild does not start, or the pool still shows a problem after it finishes, ask for help on our [Discord](https://discord.gg/fCW2htvYdz) and include a screenshot of the pool's info panel.
{.is-troubleshooting}
