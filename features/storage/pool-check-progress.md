---
title: Pool check progress
description: Find the estimated time remaining for a pool check and understand why it can change
published: true
date: 2026-11-07T00:00:00.000Z
tags: storage, pool, scrub
editor: markdown
dateCreated: 2026-11-07T00:00:00.000Z
---

# Pool check progress

A pool check, also called a scrub, reads stored data to check its integrity. HexOS sets each pool to be checked about once a week, on Sunday at midnight, unless you changed its schedule in TrueNAS. You can keep using the pool while the check runs. HexOS shows its progress and, when available, TrueNAS's estimate of the time left.

<details>
<summary> Checking stored files </summary>

![A home storage server with a clock and a magnifying glass.](/pool-check-progress/checking-files.jpeg){.medium}
</details>

## Find the time remaining

1. In **Command Deck**, click your server and open **Storage**. Click the pool being checked.

<details>
<summary> Pool card on the Storage screen </summary>

![Storage pool card.](/pool-check-progress/select-pool.png){.medium .framed}
</details>

2. In the pool's panel, find **Checking pool**. The percentage shows progress. A line such as **About 1h 12m remaining** shows the estimated time left.

<details>
<summary> Checking pool with an estimated time remaining </summary>

![Pool check progress and time estimate.](/pool-check-progress/checking-pool.png){.medium .framed}
</details>

You do not need to start another check to see the estimate. The panel refreshes while the current check runs. Click the time estimate to open this guide in a new tab.

## Why the estimate changes

TrueNAS estimates the time using the work left and the check's processing rate. Other activity on the server can change that rate, so the estimate can go up or down. It is not a promised finish time.

The percentage and the time estimate answer different questions. The percentage shows how much of the estimated work the check has done. The estimate describes how long the remaining work might take at the measured rate.

A running check never shows 100%. It shows at most 99%. The same is true for a drive rebuild and a pool expansion.

## When the check takes longer than expected

A check can read more data than TrueNAS first expected. This is common on pools with shared or copied data, and on RAIDZ pools. When a running check passes its first estimate, HexOS hides the percentage, the progress bar and the time remaining. The pool's panel shows **Still checking** and the amount checked so far, for example **Still checking · 49 TB checked so far**. The pool card has less room, so it shows the shorter **Still checking · 49 TB**. The amount keeps going up while the check runs.

> **Warning:** This is normal and safe. The check can take much longer than the first estimate. Do not stop the check or restart the server. Leave it running until it finishes.
{.is-warning}

A check that takes several days is often slow for one of these reasons:

- **Other disk use.** The check gives way to other work on the same drives, such as apps, backups or drive tests.
- **A restart.** A restart or an update stops the check while the server is off. The check carries on from where it was once the pool is back, so the time the server was off adds to the total.

The check mark appears only when that same check finishes. A check that finishes with errors gets no check mark. Check the pool's status and any notices for errors.

## Other messages

- **Still checking · 49 TB checked so far** means the check passed its first estimate and is still running. The amount shows how much data it has checked so far.
- **Still rebuilding · 49 TB checked so far** means the same for a drive rebuild. A rebuild copies data onto a new or returning drive.
- **Still checking · 49 TB** or **Still rebuilding · 49 TB** on the pool card is the short form of the same message.
- **Still checking** or **Still rebuilding** on its own means the same, without the amount. You see this when the HexOS app on your server is an older version that does not send the amount, or when HexOS cannot refresh the pool.
- **Still expanding** in the pool's panel means a pool expansion passed its first estimate and is still running. The pool card shows **Expanding...** without a percentage. An expansion makes a pool bigger after you add a drive.
- **Check paused** means TrueNAS reports the check as paused. HexOS does not show a running time estimate while it is paused.
- **Time estimate unavailable** means HexOS does not have enough information to show an estimate. This can happen before progress is measurable, when TrueNAS has no usable estimate, or when an older HexOS server version does not report whether the check is paused. This message alone does not mean the check failed.
- If HexOS loses its connection or cannot refresh the pool, it hides the time estimate rather than showing an old value as current.

The time estimate disappears when the check stops running. Its disappearance alone does not prove the check succeeded. Check the pool's status and any notices for errors. For help with reported errors, see [Files that can't be read on a pool](/troubleshooting/pool-data-errors).

> **Info:** Time remaining is shown for **Checking pool** only. A drive rebuild or a pool expansion shows its percentage, or one of the **Still** messages above.
{.is-info}

## Sources

- [TrueNAS 25.10 pool query fields](https://api.truenas.com/v25.10.0/api_methods_pool.query.html)
- [TrueNAS 25.10.7 scan time calculation](https://github.com/truenas/py-libzfs/blob/eb1d2d7ab73e8de88723d937ff8ff2917ec6b87b/libzfs.pyx#L2737-L2747)
