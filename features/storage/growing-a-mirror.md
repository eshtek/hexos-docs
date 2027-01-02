---
title: Grow a mirror and reclaim space
description: Choose how to grow a two-drive mirror, manage the kept copy, and reclaim space after expansion.
published: true
date: 2026-12-18T08:00:00.000Z
tags: storage, pools, drives
editor: markdown
dateCreated: 2026-10-23T14:33:48.821Z
---

# Grow a mirror and reclaim space

Growing a mirror needs TrueNAS 25.10 or later, and Reclaim space needs TrueNAS 26 or later. If a control is missing, your pool may not qualify. HexOS tells you why when it can't grow a pool.

The screenshots show example pools. Their sizes and time estimates are examples; read the estimates for your own pool.

## What growing changes

A two-drive mirror stores the same data on both drives. HexOS can grow it into a three-drive RAIDZ1 by adding a suitable third drive. After it finishes, the pool can still keep working if one drive fails, with more room for files.

Keep a separate backup of files you cannot replace before starting. Growing changes the pool's layout and erases drives as part of the method you confirm.

HexOS offers this on a healthy two-drive mirror with a suitable unused drive, on TrueNAS 25.10 or later. Other work on the pool, a drive problem or insufficient room can prevent it from starting. The dialog explains what needs attention.

For **Grow in place**, choose an unused drive of the same kind, such as another hard drive for a hard-drive mirror. It must be at least as large as the smaller mirror drive. For example, an 18 TB hard drive meets the size requirement for a mirror with 16 TB and 18 TB hard drives. HexOS bases its space estimate on the 16 TB drive. The extra space on the larger drives adds no usable capacity to this three-drive layout.

## Choose a method

Open **Storage**, click the mirror's pool card, then click **Add drive**. When both methods are available, the first step lets you choose between them.

<details>
<summary> The method step with Copy out and rebuild selected and the holding pool named </summary>

![The method step with Copy out and rebuild selected and the holding pool named](/growing-a-mirror/choose-method.png){.large .framed}
</details>

| What to compare | Grow in place | Copy out and rebuild |
|---|---|---|
| How it works | Uses one mirror drive and the new drive to build the RAIDZ1 beside your pool, copies the data, switches to it, then adds the other mirror drive. | Copies the pool to another pool, rebuilds the original pool using all three drives, then copies the data back. |
| Drive protection during the work | There is a period when your data depends on one drive. A failure then can lose data. | The holding pool keeps a protected copy while the original pool is rebuilt. |
| Apps, shares and VMs on this pool | Stop briefly for the switch. The copy and final expansion can take much longer. | Stop while the original pool is rebuilt and the data is copied back. This can take much longer than the initial copy. |
| Space after growing | Existing data keeps its earlier layout until it is rewritten. | The rebuilt pool uses the three-drive layout immediately. |
| Another pool needed | No. | Yes: a healthy pool that can withstand a drive failure and has enough room for the copy. The mirror being grown must use SSDs or NVMe drives. |
| Copy kept afterward | No separate holding copy. | The holding copy stays until you explicitly delete it. |

**Copy out and rebuild** is selected first when it is available. Check which pool will hold the copy. If several qualify, choose the one you want to use. If the method step is absent, follow the method HexOS offers and read its review.

<details>
<summary> Grow in place selected, with its time on one drive explained </summary>

![Grow in place selected, with its time on one drive explained](/growing-a-mirror/grow-in-place.png){.large .framed}
</details>

With **Grow in place**, read the time on one drive carefully. Your apps may be available during the copy, but the pool has reduced drive protection during that part of the work.

## Review and start

1. Choose the unused third drive. Check its name, model and size.
2. Click **Continue** and read the review. Scroll through every card: the pool, drive, expected space, time, downtime and any folders that will need unlocking afterward.
3. For **Copy out and rebuild**, check the holding pool and the explanation that the mirror drives will be erased after the copy matches. For **Grow in place**, check the time when the data depends on one drive.
4. Read and check the confirmation checkbox, then click **Grow pool**.

<details>
<summary> The rebuild review identifies the pool, third drive, holding pool and expected downtime </summary>

![The rebuild review identifies the pool, third drive, holding pool and expected downtime](/growing-a-mirror/review-rebuild.png){.large .framed}
</details>

<details>
<summary> The growth confirmation checkbox records agreement to the selected rebuild and holding pool </summary>

![The growth confirmation checkbox records agreement to the selected rebuild and holding pool](/growing-a-mirror/review-confirmation.png){.large .framed}
</details>

Nothing starts just because you open the dialog or choose a method. If the pool or holding-pool choice changes while you are reviewing it, read the updated review and confirm it again.

## Follow the progress

The pool card and info panel show the current step. You can leave the page and return to follow it. Times are estimates and depend on the amount of data, the drives and other work on the server.

Apps, shares and VMs on the pool are unavailable during the switch. With **Copy out and rebuild**, that downtime includes copying the data back from the holding pool. Plan a time when you can leave the server powered on and let the work finish.

Folders that use a passphrase may stay locked afterward. Unlock them with their passphrase when HexOS asks. Check that your folders and apps work after growing finishes.

### If you change your mind

Use the action offered by the pool's progress card:

- **Grow in place** can offer **Put the mirror back** before the switch. Read its confirmation; rebuilding the mirror can take time.
- **Copy out and rebuild** can offer **Stop growing** before the original pool is erased. Its confirmation says that the temporary copy will be deleted and the mirror will remain as it was.

<details>
<summary> Stop growing explains that the partial copy is deleted and the mirror is unchanged </summary>

![Stop growing explains that the partial copy is deleted and the mirror is unchanged](/growing-a-mirror/stop-before-rebuild.png){.large .framed}
</details>

These actions are available only while HexOS can take that way back. During a later step, wait for the work to finish or follow the stopped-run guidance.

### If growing stops

Read the message and current step in the pool's info panel. **Try again**, when offered, continues from the stopped step. If the server may have restarted, the first click can show a message about that instead, and nothing starts.

**Try again** is unavailable while HexOS waits for an update or for the latest status:

1. Follow the message beside the button. If it asks you to wait for an update, wait until the update finishes. If it asks you to reload the page, reload it after the update.
2. Click **Refresh conversion status**, if it is shown.
3. Read the current message before you click **Try again**. It can be different from the one you saw before.

You can still use **Stop growing** or **Put the mirror back** during this time if the pool's progress card shows it.

If **Put the mirror back** stops and says the surviving partition is too large for the original mirror drive, leave all three drives connected and contact HexOS support. Include the message and the name of the pool.

If a drive from the original mirror comes back and HexOS can't verify what is on it, leave the surviving pool as it is. Restoring the mirror in TrueNAS can overwrite everything on the returned drive. Before you restore it, inspect the drive, save any files you need to a separate place, such as another pool or computer, and open them there to check them. If you are unsure, contact support first.

After the mirror is restored, both original drives are online and the resilver has finished, click **Verify mirror** if the progress card shows it. A confirmation opens. Click **Verify mirror** there to start the check. HexOS then checks both drives and closes the stopped run only if the mirror is healthy. It doesn't restore the mirror, format or attach a drive, or continue growing the pool.

If **Copy out and rebuild** returns to the original mirror, the mirror holds any changes you make after your apps and shares come back. Keep both pools connected. The next attempt copies those changes before HexOS rebuilds the mirror. If HexOS asks you to check file sharing, open a shared folder on the mirror from a connected computer, once for each kind of sharing the mirror uses, such as SMB or NFS. When they open, click **Try again** once the pool's info panel offers it. If a folder does not open, or the same message returns after **Try again**, leave both pools connected and contact support. Include the step shown in the pool's info panel. Click the bell, open the **Notifications** tab, select the mirror growth message, and include its text.

If the message says the server may have restarted, the original pool is in use. HexOS does not try again by itself. If you know why it restarted, such as a power outage or a restart you did yourself, click **Try again** when you are ready. If the message appeared after you clicked **Try again**, click it once more, but only if you know why the server restarted and are ready. If you do not know whether or why the server restarted, keep the drives connected and contact support before you click **Try again**. Another try could restart the server again.

If the message says your data is kept on the holding pool, leave that pool and the conversion's drives in place. The original pool may be temporarily absent. Open the holding pool's info panel to find the stopped run, and contact support if you are unsure how to continue. Do not delete the holding copy or repurpose its drives to try to clear the error.

## The copy kept after a rebuild

After **Copy out and rebuild** finishes, **Copy from growing a pool** appears in the info panel of the grown pool and the pool holding its copy.

<details>
<summary> The grown pool shows the copy kept on the holding pool and its Delete copy button </summary>

![The grown pool shows the copy kept on the holding pool and its Delete copy button](/growing-a-mirror/kept-copy.png){.large .framed}
</details>

This copy reflects the data copied during the conversion. Later changes to your files are not added to it. It continues to use space on the holding pool until you delete it.

Check your files and apps and keep the backups you need before deciding to remove it. Click **Delete copy**, read the pool names in the confirmation, check the checkbox and confirm. Deletion is permanent; it removes the held copy and leaves the grown pool in place.

<details>
<summary> Deleting a kept copy requires a separate confirmation and checkbox </summary>

![Deleting a kept copy requires a separate confirmation and checkbox](/growing-a-mirror/delete-kept-copy.png){.large .framed}
</details>

## Reclaim space after expansion

When a RAIDZ pool expands, data already on it can keep taking more space than data written afterward. **Reclaim space** rewrites eligible data using the pool's current layout.

It is offered for an expanded RAIDZ pool on TrueNAS 26 or later when the pool supports the required rewrite feature and is ready for the work.

If a pool created on an earlier TrueNAS release is otherwise ready and shows **This pool needs newer ZFS features before it can reclaim space.**, HexOS offers **Upgrade pool** in the pool's info panel:

1. Click **Upgrade pool** and read the warning. Upgrading enables all pool features supported by your current TrueNAS release, not only the feature **Reclaim space** needs.
2. The upgrade is permanent and cannot be undone. Rolling back a boot environment does not roll back the pool, and older TrueNAS releases may be unable to import the pool or access its data.
3. If you do not need to roll back to an older TrueNAS release, check the acknowledgment box and click **Upgrade pool**. Upgrading does not start **Reclaim space**; review and start it separately afterward.

<details>
<summary> Upgrade pool warns that enabling all current ZFS features is permanent before offering Reclaim space </summary>

![Upgrade pool warns that enabling all current ZFS features is permanent before offering Reclaim space](/growing-a-mirror/upgrade-pool.png){.large .framed}
</details>

To start **Reclaim space**:

1. Open the pool's info panel and click **Reclaim space**.
2. Read the confirmation. The amount shown is the most data the run can rewrite, rather than a promise of how much space it will free.
3. Read the list of skipped volumes and locked or unmounted folders, then confirm with **Reclaim space**.

<details>
<summary> Reclaim space explains the upper bound, shared-data caveat and skipped paths before starting </summary>

![Reclaim space explains the upper bound, shared-data caveat and skipped paths before starting](/growing-a-mirror/reclaim-confirm.png){.large .framed}
</details>

Data shared with restore points or clones is skipped. Those copies may keep most of the old blocks in place, so a run can free little or no space. You can keep your restore points; starting Reclaim space does not delete them.

Your apps keep running. The info panel shows progress through the folders, then waits for the space measurement to settle. **Stop** asks the run to stop; wait until the status confirms it has stopped. Work already finished stays finished.

The result reports the measured net space freed. If the measurement is unavailable, HexOS keeps it unknown. If total pool usage increased during the run, it reports zero net space freed. That result does not mean that no blocks were rewritten.

<details>
<summary> A completed run reports zero net freed because pool usage increased during it </summary>

![A completed run reports zero net freed because pool usage increased during it](/growing-a-mirror/reclaim-result.png){.large .framed}
</details>

## Related

- [Storage](/features/storage)

> **Contribute:** To help improve HexOS documentation, [join the Docs channel on Discord](https://discord.com/invite/DjEp3WRHKz). Send feedback, suggestions or contribute a guide.
{.is-contribute}
