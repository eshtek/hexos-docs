---
title: Health & Capabilities
description: Choose whether your server shares hardware data with HexOS, see what it sends, and run diagnostics on your server.
published: true
date: 2026-10-09T00:00:00.000Z
tags: settings, hardware, diagnostics, privacy
editor: markdown
dateCreated: 2026-10-07T00:00:00.000Z
---

# Health & Capabilities

**Health & Capabilities** is a page in **Settings**. It holds two things for the server you have open:

- **Hardware data sharing:** your choice to send HexOS a daily report about your server's hardware. Nothing is sent until you choose to share.
- **Diagnostics:** a check of your server's storage, memory, network, apps and hardware. You run it whenever you like.

> **Info:** The setup screen named **Health and capabilities** is a different screen. It checks your hardware while you set up a server. See [Complete server setup](/getting-started/setup/CompleteSetup#health-and-capabilities).
{.is-info}

## Open Health & Capabilities

Click **Settings**. In the **System** group, click the **Health & Capabilities** tile.

<details>
<summary> Health & Capabilities tile in Settings </summary>

![settings-tile.png](/features/health-and-capabilities/images/settings-tile.png){.medium .framed}
</details>

The page starts with a notice: **We are still collecting data before we can enable further hardware analysis on your system.** Below the notice are the **Share hardware data** switch and **Diagnostics**.

<details>
<summary> Health & Capabilities page before you choose </summary>

![health-and-capabilities-not-chosen.png](/features/health-and-capabilities/images/health-and-capabilities-not-chosen.png){.medium .framed}
</details>

## Hardware data sharing

The **Share hardware data** switch decides whether this server sends HexOS a daily report about its hardware. [What we collect](#what-we-collect) lists everything in the report.

- Nothing is sent until you choose to share, in the **Meet the Hardware Advisor** window or with the switch.
- The choice is for one server. If you own several servers, each one has its own switch.
- Only the server's owner can change it.

What sharing gives you:

- **Hardware advisories** in your diagnostics report. These are known problems with parts like yours, with what to do about them. With sharing off, this server gets no hardware advisories.
- Your reports help HexOS learn which hardware causes trouble with TrueNAS. HexOS runs on top of TrueNAS.

A report can include information you can leave alone. For example, a drive model can have more reported failures than other models while your own drive is working normally. You can keep using it. If your drive needs a check, HexOS tells you which test to run.

Diagnostics works with sharing on or off. Only the **Hardware advisories** part of the report needs sharing.

### When HexOS asks

HexOS asks once for each server, in a window named **Meet the Hardware Advisor**. The window opens when you open the server in the Command Deck, after the First Flight guide is closed. It has two choices, and **Let HexOS monitor my hardware** is selected when the window opens.

<details>
<summary> Meet the Hardware Advisor window </summary>

![hardware-advisor-intro.png](/features/health-and-capabilities/images/hardware-advisor-intro.png){.medium .framed}
</details>

To share, click **Continue**. HexOS saves that you chose to share, and the window does not open again for this server.

To keep sharing off, click **I don't want hardware monitoring**, then click **Continue**. HexOS saves that you chose not to share, and the window does not open again for this server.

<details>
<summary> Meet the Hardware Advisor window, no monitoring </summary>

![hardware-advisor-intro-off.png](/features/health-and-capabilities/images/hardware-advisor-intro-off.png){.medium .framed}
</details>

If you close the window without clicking **Continue**, nothing is saved. The window opens again the next time you open HexOS in a new browser tab.

> **Info:** The window says that HexOS warns you about hardware known to cause trouble with TrueNAS. For now, those warnings appear only in your diagnostics report. The dashboard does not show them.
{.is-info}

You can change your choice at any time in **Settings** > **Health & Capabilities**.

### Turn sharing on or off

Open **Settings** > **Health & Capabilities** and click the **Share hardware data** switch. The change saves at once. There is no button to click.

<details>
<summary> Sharing on </summary>

![sharing-on.png](/features/health-and-capabilities/images/sharing-on.png){.medium .framed}
</details>

With the switch off, the page shows **With sharing off, this server gets no hardware advisories.**

<details>
<summary> Sharing off </summary>

![sharing-off.png](/features/health-and-capabilities/images/sharing-off.png){.medium .framed}
</details>

If you have never made a choice for this server, the switch is off and the page shows **You haven't chosen yet, so nothing is shared and hardware advisories are off.**

> **Tip:** **Share drive statistics** in **Settings** > **Preferences** > **Advanced settings** is a separate switch with its own data. Turning one switch on or off does not change the other. See [Drive Certification](/features/storage/drive-certification#drive-statistics).
{.is-tip}

### Share hardware warning outcomes

If you own the server and see **Share hardware warning outcomes** under **Settings** > **Health & Capabilities**, you can help HexOS staff check whether a warning matches what happens on similar parts. Turn on **Share hardware data**, read the description, then click **Share hardware warning outcomes**. The second switch starts off.

<details>
<summary> Share hardware warning outcomes </summary>

![The separate warning outcome switch and its explanation](/features/health-and-capabilities/images/warning-outcome-sharing.png){.medium .framed}
</details>

From that point, your server can report which listed problems it saw and the day in UTC. It can also report the order in which you changed your response and whether a problem returned after you marked a fix. It also reports whether the check ran and observed the part in use. HexOS uses the reported TrueNAS and part versions to compare listed problems before and after a reviewed fix. The report is linked to your server. Exact event times and log messages stay on your server.

Click **Share hardware warning outcomes** again to stop and remove your outcome reports. You can keep ordinary hardware sharing on. Turning off **Share hardware data** also removes your outcome reports. If you turn hardware sharing on again, choose separately whether to share new outcomes.

### Weekly results on a hardware warning

During the tester rollout, the description under **Share hardware warning outcomes** says that other owners may see rounded weekly counts. Turning on the switch after reading that description allows HexOS to use new reports in those counts. If you already share warning outcomes under the earlier description, your choice still covers staff use only. To include future reports, turn the switch off, read the new description and turn it on again. Turning it off deletes the outcome reports linked to your server. Counts that HexOS already published can stay visible.

<details>
<summary> Weekly results sharing is off </summary>

![Health & Capabilities shows the weekly count explanation before the switch is turned on](/features/health-and-capabilities/images/weekly-outcome-consent.png){.medium .framed}
</details>

When a hardware warning appears in **Activity**, click **See details**. If HexOS has enough measurements for your exact hardware and firmware on the same TrueNAS train, counted separately for physical servers and virtual machines, the warning shows a week and two approximate counts. The first is how many sharing servers reported a listed problem. The second is how many had enough measured use to be counted. You can read these results while your own **Share hardware warning outcomes** switch is off.

A second line can tell you how many servers reached a reviewed version and reported no repeat over the stated number of measured days. For a warning about how a drive is used, the line can instead count servers where the same drive moved to a different role and the problem did not return during that period. Clicking **I fixed it** alone cannot contribute to that line. When there are too few reports, or a change could reveal a small group, you may see an earlier week's figures or just the usual warning.

<details>
<summary> Example warning with weekly measurements </summary>

![Known hardware issues shows measured counts for a firmware change and a change in drive role on a test server](/features/health-and-capabilities/images/weekly-outcome-notice.png){.medium .framed}
</details>

To see which storage controller a warning means, read its **Device:** line, explained in [Hardware advisories](#hardware-advisories).

## What we collect

The **What we collect** link next to the switch opens this page. A report is sent only while sharing is on for that server, and it counts only what happened after you last turned sharing on. It contains:

- **The parts in your server:** the motherboard's maker and model, its BIOS version, the processor model, each network card and its driver name, storage and graphics controllers and their driver names, and any USB dock or enclosure that holds a drive. Each part comes with the hardware ID numbers that tell its make and model apart.
- **CPU and memory:** the CPU maker, model, family, stepping (hardware revision), microcode version, socket, cores, threads and reported base and maximum speeds. The report includes total memory, whether the server reports error-correcting memory (ECC), and each reported memory slot. For each module it includes the maker, part number, capacity, memory type, form factor, and rated and configured speeds.
- **Motherboard, BIOS, case and power supplies:** the board maker, model and revision, BIOS maker, version and date, boot mode, case maker, type and version, and each reported power supply's maker, model and power rating. Your server may leave some of these details unknown.
- **Drives and pools:** each drive's model, capacity, connection and bay number when available. Staff see how the drives are grouped and which pools hold apps, system data or other data. Your pool names stay private. HexOS reports a drive's firmware version only when it already has a reading for that drive. It does not wake a drive to get one. When a drive reports a sector problem, HexOS can record the model and what the drive found, such as a sector it already repaired or one it still has trouble reading. HexOS keeps the first and most recent reports of each finding, even if the sector count later clears. A failed built-in drive test is recorded separately. A sector observation by itself does not count as a drive failure.
- **Network and connected devices:** the network speed when available, PCI and USB model IDs, driver names and versions, and which controller or USB bridge a device connects to. Some hardware also reports its graphics memory or management controller firmware.
- **How those parts behave:** counts of trouble signs, such as a network connection dropping, network errors, drive read or write errors, drive timeouts, a drive that disappears, or a restart that HexOS did not start. The report also says how many hours it covers.
- **Known issues that match your parts:** which known hardware issues match this server, and whether you marked one as fixed.
- **Your TrueNAS version** and how long the server has been running since it last started.

Drives and network ports are identified by private codes that your server makes, never by a drive's serial number or a network port's name.

Staff can see when a part appeared, disappeared or changed. HexOS keeps up to 500 changes per sharing server for up to 12 months. A missing reading does not count as a removed part.

Your server can also contribute to [weekly results on a hardware warning](#weekly-results-on-a-hardware-warning) if you turn on separate sharing for warning outcomes. Only observations made after you accept that notice count toward those results.

Reports are not anonymous. Each report is linked to your server, so HexOS knows which server sent it.

### How staff use the inventory

HexOS staff with Hardware Advisor access can see how many sharing servers report each hardware model. They can open a model to see its versions, known issues and the servers that reported it. A server with four drives of the same model counts as one server and four drives. A server that last reported more than seven days ago is shown as stale.

An engineer who signs in again can look for servers with a combination of parts, such as a particular processor and network card. The search uses reports from the last seven days. A tool checking the impact of a software change can receive a count. Only staff can open the list of matching servers.

When staff ask a question in their own words, a language model can turn the question into search conditions. HexOS runs the search itself. The model never receives your report or the search results.

HexOS can also ask a research model to look into repeated problems with a type of hardware. The model receives the standard numbers that identify the type of part. It also receives the number of servers that reported the part and the number that showed repeated trouble. A group needs at least 25 reporting servers, including at least 10 with repeated trouble. An engineer reviews any proposed warning.

HexOS also keeps daily totals for up to 13 months. A daily total needs at least 25 servers. Smaller groups can be combined into a larger group for the same model. These totals contain server and part counts without server IDs.

### What appears on hexos.com

Rounded group results, never your server, appear on hexos.com. The hardware guide on hexos.com uses reports from sharing servers to rate parts and suggest builds. A part is shown only when at least 25 sharing servers report it. The guide shows the number of servers as a range, such as 25 to 49, not an exact count. Drive failure figures are rounded and are shown only for a drive model with at least 50 drives in the group. The guide never shows a server ID, a serial number, a host name or anything else that points to one server.

### How staff check a new warning

When hardware sharing is on, an updated server can silently check whether a proposed warning matches a part and whether it saw one of the listed trouble signs. A match alone does not mean a part failed. During a pilot, enrolled owners can see the warning. Older servers continue to receive released warnings. Turning sharing off removes the server from the trial counts.

### How staff review a warning

HexOS staff can propose a stronger warning, limit a warning to a smaller hardware group, or stop showing it. An engineer reviews the proposal before it changes the warning on your server.

If you told HexOS you understood a warning, an updated server remembers how serious the warning was. If staff approve a stronger warning, you can see it again and read what changed. If the new warning says your data is at risk, it stays visible while your hardware matches, even if you marked the earlier warning fixed. Your sharing choices stay the same.

To read the warning, open **Settings** > **Health & Capabilities**, click **Run diagnostics** or **Run again**, then click **Hardware advisories**. The entry names the affected part. The example below shows a warning about a part on this TrueNAS version.

<details>
<summary> A stronger warning in the diagnostics report </summary>

![A hardware warning and the affected device in the diagnostics report](/features/health-and-capabilities/images/reviewed-hardware-warning.png){.medium .framed}
</details>

An older server can keep showing a broader warning until its software is updated.

### What is never sent

- Your files, or anything in them
- The names of your folders, shares, apps or users
- Passwords or keys
- Part serial numbers, system UUIDs and asset tags
- Network port names and hardware (MAC) addresses
- The motherboard's serial number or system ID
- Lines from your server's system log

### When reports are sent

- Once a day, at night. The report starts at 3:37 a.m. US Central time, and each server waits a different time of up to two hours, so the reports do not all arrive together.
- After you turn sharing on, the next nightly check can send the CPU, memory and platform details. If the details stay the same, the server usually sends a short confirmation. It sends the full details again at least every seven days when checks succeed. The first check also takes a starting reading for trouble signs. The first trouble-sign report goes out on the night after that and counts only what happened since the starting reading. On a server that logs a lot, this can take a few nights.
- Each later report covers the time since the server's last report, up to the last 7 days.
- The server needs its connection to HexOS. If a night is missed, the next report covers the missed time, up to 7 days.
- HexOS support can ask your server to send its report early. This works only while sharing is on. The same starting reading is needed before an early trouble-sign report.
- A server already sharing begins sending the added details when its software and the HexOS service support them. Your current choice stays in effect.

### If you turn sharing off

- The server stops sending reports. If you turn sharing back on, reports never include anything from while it was off. Your server keeps its own record for diagnostics.
- Turning sharing off removes the saved parts list and its change history. Your server also leaves the current fleet inventory. Earlier daily totals stay until they expire. Earlier advisory observations stay with HexOS. To ask HexOS to delete those observations, email support@hexos.com and name the server.
- When a server is unclaimed or reset, its choice goes back to not chosen. The next owner is asked again, and nothing is sent until they turn sharing on. Reports never include anything from before the new owner turned sharing on.

## Run diagnostics

Diagnostics checks your server's storage, memory, network, apps and hardware, and points out anything that needs your attention. It runs on the server itself and usually takes about a minute. If your server is busy or has a problem, it can take 15 minutes or more. Let it finish. You can leave the page while it runs.

1. Open **Settings** > **Health & Capabilities**.
2. Click **Run diagnostics**. The button reads **Running...** and shows when the run started.

<details>
<summary> Diagnostics running </summary>

![diagnostics-running.png](/features/health-and-capabilities/images/diagnostics-running.png){.medium .framed}
</details>

You can leave the page while diagnostics runs. The server keeps the last report, and the page shows it when you come back.

After a run, the button reads **Run again**. Only one run happens at a time, and you can run it again 2 minutes after the last run. Until then, the page shows how many seconds are left.

<details>
<summary> Wait before the next run </summary>

![diagnostics-cooldown.png](/features/health-and-capabilities/images/diagnostics-cooldown.png){.medium .framed}
</details>

The report is kept on your server. When you open it in the Command Deck through HexOS, it passes through HexOS on its way to your browser. HexOS records a note that diagnostics ran, who ran it, how long it took, how many findings it had, and whether hardware advisories were on. To check your connection to HexOS, the server also asks HexOS for its side of that check.

## Read the report

The top of the report says **Nothing needs your attention** or how many things need your attention, then when it ran and how long it took.

<details>
<summary> A finished report </summary>

![diagnostics-report.png](/features/health-and-capabilities/images/diagnostics-report.png){.medium .framed}
</details>

### Hardware advisories

This part lists known problems with parts like the ones in your server. It shows one of these:

- **One entry for each known issue that matches.** Each entry says what the problem is and, when there is one, the recommended fix. It names the part after **Device:**. For a drive, that is its system name and model, such as `sda WDC_WD40EFRX-68N32N0`. A report kept from before this update shows **Drive**. For a network part, it also says what this server has seen. Click **Learn more** to open a page about the issue.
- **Known issue, not seen on this server:** a network part has a known issue, but this server has not logged that trouble. Most of these entries do not count as things that need your attention.
- **Protection active:** a part has a known fault, and your server shows that the fix for it is turned on. This entry does not count as a thing that needs your attention. One example is a JMicron JMB582 or JMB585 SATA controller. These controllers can silently corrupt data, and current TrueNAS turns on a Linux fix for them. The entry asks you to keep TrueNAS updated and keep scrubs turned on. If your server cannot show that the fix is on, the entry is a warning instead, and it asks you to update TrueNAS. The warning is about a controller on the motherboard, or on an expansion or M.2 card. It is not about a USB adapter. During setup this entry is also called **Protection active**. In **Activity**, the line next to **See details** can instead say **Protection against this controller fault is active**.
- **No known issues with this server's hardware.**
- **Hardware advisories are off because this server doesn't share hardware data. Turn sharing on above to see them.** The page keeps showing this until a new run. After you turn sharing on, click **Run again**.
- **This server hasn't compared its hardware with the known issues yet. Try again in a few minutes.** This can show shortly after the server starts, or when the server has not reached HexOS since it started. Run diagnostics again a few minutes later.

For a storage controller, **Device:** shows its address in your server, such as `0000:03:00.0`. Two controllers with the same problem each have their own entry with their own address. The same warning in **Known hardware issues** and in the hardware check during setup also shows the hardware ID when your server knows it, such as `0000:03:00.0 197b:0585`. An older report can leave out this line.

When HexOS can read the exact release that fixes a warning, **Protection active** shows the version your server is running. The fix can be in TrueNAS, a driver, the board's BIOS or a drive's firmware. If the server cannot read the version, an update alone will not clear the warning. Older HexOS servers can keep showing the original warning. A permanent data risk stays visible on hardware that still matches it.

<details>
<summary> The version that fixed a hardware warning </summary>

![The Hardware advisories tab shows Protection active and the TrueNAS release that includes the fix](/features/health-and-capabilities/images/reviewed-fixed-version.png){.medium .framed}
</details>


<details>
<summary> A hardware advisory </summary>

![diagnostics-hardware-advisory.png](/features/health-and-capabilities/images/diagnostics-hardware-advisory.png){.medium .framed}
</details>

<details>
<summary> A hardware advisory with protection active </summary>

![diagnostics-advisory-protection-active.png](/features/health-and-capabilities/images/diagnostics-advisory-protection-active.png){.medium .framed}
</details>

<details>
<summary> Hardware advisories with sharing off </summary>

![diagnostics-sharing-off.png](/features/health-and-capabilities/images/diagnostics-sharing-off.png){.medium .framed}
</details>

### Checks

Each check has a result: **OK**, **Needs attention**, **Note**, **Couldn't check** or **Skipped**. Click a check to see **Technical details**, which shows what the check found.

<details>
<summary> A check that needs attention </summary>

![diagnostics-attention.png](/features/health-and-capabilities/images/diagnostics-attention.png){.medium .framed}
</details>

The checks are: **Storage pools**, **Boot drive**, **Drive health (SMART)**, **Drive errors**, **Storage errors in the system log**, **Drive temperatures**, **Health check schedule**, **System drive space**, **Memory**, **Out-of-memory events**, **Memory test**, **TrueNAS alerts**, **Failed TrueNAS jobs**, **Apps service**, **App install and update errors**, **App download connection**, **Docker Hub download limit**, **Network ports**, **Router DNS protection**, **System clock**, **TrueNAS version**, **Buddy backup** and **Connection to HexOS**.

If your server has lost its connection to HexOS, **Connection to HexOS** says so. Checks that need HexOS, such as **Buddy backup**, show **Skipped**. The other checks still run. See [Connection troubleshooting](/troubleshooting/connection).

### HexOS internals

Under the checks, click **HexOS internals** to see checks of the parts of HexOS that run on your server. They are mostly useful to HexOS support.

<details>
<summary> HexOS internals </summary>

![diagnostics-internals.png](/features/health-and-capabilities/images/diagnostics-internals.png){.medium .framed}
</details>

### Copy the report for support

Click **Copy report**. The whole report, HexOS internals included, is copied as text, and HexOS shows **Report copied. Paste it into your message to HexOS support.** Paste it into an email to support@hexos.com.

> **Warning:** The copied report includes details about your server, such as your server's ID, pool names and IP addresses. TrueNAS alerts in it can also include drive serial numbers. Send it only to HexOS support by email. Do not paste it in a public place such as Discord.
{.is-warning}

<details>
<summary> Report copied </summary>

![copy-report-toast.png](/features/health-and-capabilities/images/copy-report-toast.png){.medium .framed}
</details>

## If something goes wrong

**Couldn't load your hardware data sharing choice:** the page could not read your choice. Click **Try again**.

<details>
<summary> Sharing choice did not load </summary>

![sharing-load-error.png](/features/health-and-capabilities/images/sharing-load-error.png){.medium .framed}
</details>

**Couldn't update hardware statistics sharing:** your change to the **Share hardware data** switch was not saved. The message refers to the same switch. Wait a moment and click the switch again. In the **Meet the Hardware Advisor** window, the window stays open so you can click **Continue** again.

**Couldn't load diagnostics:** click **Try again**.

<details>
<summary> Diagnostics did not load </summary>

![diagnostics-load-error.png](/features/health-and-capabilities/images/diagnostics-load-error.png){.medium .framed}
</details>

**Couldn't start diagnostics:** the run did not start. Wait a moment and click **Run diagnostics** again.

If the page says **This server needs a HexOS update before it can run diagnostics. It updates itself, so check back soon.**, there is nothing for you to do. Come back later and run diagnostics.

<details>
<summary> Server needs an update </summary>

![diagnostics-needs-update.png](/features/health-and-capabilities/images/diagnostics-needs-update.png){.medium .framed}
</details>

> **Help:** Still stuck? Click **Copy report** and email it to support@hexos.com. You can also describe the problem in the [HexOS Discord Community](https://discord.gg/fCW2htvYdz), without pasting the report.
{.is-troubleshooting}

## Known issues

These are problems we know about. Each one says what to do for now.

- **The Meet the Hardware Advisor window keeps coming back.** It opens again in each new browser tab until you click **Continue**, and it asks once for each server you own. What to do: pick one of the two choices and click **Continue**. Your choice is saved and the window stops opening for that server.
- **Hardware warnings show only in diagnostics.** The window talks about HexOS warning you about hardware, but the dashboard does not show these warnings yet. What to do: run diagnostics and read **Hardware advisories**.
- **You cannot mark a hardware advisory as fixed.** When HexOS can detect a fix, the entry changes to **Protection active** by itself. When HexOS cannot detect a fix on its own, the warning stays in the report after you apply the fix and still counts as a thing that needs your attention. One example is the BIOS setting for [Ryzen idle freezes](/troubleshooting/ryzen-idle-freeze). What to do: if you have applied the fix that the **Learn more** page describes, you can ignore that entry.

## Frequently asked questions

**Do I have to share hardware data to use HexOS?**
No. Sharing is your choice, and nothing is sent until you make it. To say no in the **Meet the Hardware Advisor** window, click **I don't want hardware monitoring** before you click **Continue**. Diagnostics works without sharing. Only **Hardware advisories** in the diagnostics report need sharing.

**Is the data anonymous?**
No. Each report is linked to the server that sent it. Drives and network ports are identified by private codes, not by serial numbers or names, and no files, passwords or system log lines are sent. See [What we collect](#what-we-collect).

**Can I see what my server sent?**
No. HexOS does not show the reports in the app. [What we collect](#what-we-collect) lists everything a report contains.

**How do I delete what was already sent?**
Turn off **Share hardware data** to remove the saved parts list, its change history and shared drive-sector and firmware-failure records. To ask HexOS to delete earlier advisory observations, email support@hexos.com and name the server.

**I own several servers. Do I choose once?**
No. The choice is for one server. HexOS asks once for each server, and each server has its own switch in **Settings** > **Health & Capabilities**.

**I sold or gave away my server. Does my choice go with it?**
No. When the server is unclaimed or reset, its choice goes back to not chosen. The next owner is asked again.

**Does diagnostics fix problems?**
No. Diagnostics points out what needs your attention. Each finding and each **Learn more** page says what to do.
