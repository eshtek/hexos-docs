---
title: Drive Certification
description: Test a drive, understand its report, and choose whether a deeper test is right for it.
published: true
date: 2026-10-07T00:00:00.000Z
tags: storage, drives
editor: markdown
dateCreated: 2026-10-07T00:00:00.000Z
---

# Drive Certification

Drive Certification checks an individual drive and gives you a report in plain language. Use it before trusting a new or used drive with files, or when you want more information about a drive's health.

![A drive being checked](/drive-certification/drive-check.webp){.medium}

*Concept illustration. The screenshots below use example drive data.*

A test describes what the drive reported during that run. Passing does not guarantee that a drive will never fail, and testing does not replace backups.

## Start a quick check

Click **Storage**, then click the drive's tile. For a drive already in a pool, open the pool first, then click the drive. Check its **Serial number** so you know which physical drive you are testing.

<details>
<summary> Drive details and test button </summary>

![Drive details with the Test drive button](/drive-certification/drive-details.png){.medium .framed}
</details>

Click **Test drive** to start a **Quick check**. This reads the drive's health information and, for supported non-NVMe drives, starts its short built-in self-test. An NVMe quick check reads its health information without starting a self-test. The quick check does not erase your files.

<details>
<summary> Quick check in progress </summary>

![A quick check running on a drive](/drive-certification/test-running.png){.medium .framed}
</details>

Click the Activity Center icon beside the server name to see running drive tests alongside other server activity.

<details>
<summary> A running test in the Activity Center </summary>

![Drive test progress in the Activity Center](/drive-certification/activity-center.png){.medium .framed}
</details>

The **Tested** row shows progress. You can close the page while a test runs. Opening the drive again reads its current progress from the server.

## Read the report

When the test finishes, click the result beside **Tested** to open the **Drive test report**. The report shows the test, date, drive details, and any findings.

<details>
<summary> Completed quick check </summary>

![Drive test report after a quick check](/drive-certification/quick-report.png){.medium .framed}
</details>

| Result | What it means |
|---|---|
| **This drive passed** | The available checks found no problem that changes the result. |
| **This drive passed, with a few things to know** | Read the findings before deciding how to use the drive. |
| **Don't use this drive** | The test found evidence of a drive problem. Keep your backups and plan a replacement. |
| **This looks like a cable problem** | The evidence points to the connection. Check the cable, power, and drive connection before testing again. |
| **We couldn't finish testing this drive** | The run did not produce a conclusive result. This alone does not mean the drive failed. |

**Health** describes current health information. **Tested** records a completed test. If a retest is stopped, an earlier conclusive result can remain beside **Tested**; the newest report explains the interrupted run.

Use the action in the report to decide what to do next.

| What HexOS found | What to do |
| --- | --- |
| Older errors, many hours of use, or an SSD that has reached its estimated write life | Keep using the drive if the rest of the report is healthy. HexOS keeps these readings for comparison. |
| New connection errors | Check the cable, port and power, then retest the drive. |
| A full test or burn-in could not write and read back the same data | Check the connections. Choose another drive for the pool, or repeat the surface test on the unused drive. **A full test or burn-in erases the drive.** Copy any files you need first. A passing Quick check cannot clear this result. |
| A temperature warning | Check the fans and airflow around the drive. |
| A failed drive self-test or an SSD that has switched itself to read-only | Back up important files. For a pool drive, leave it connected and follow [Drive failure](/troubleshooting/drive-failure) to identify and replace it. |
| A test that could not finish | Read the reason in the report. Retry a read-only test when the drive is available. |

<details>
<summary> Failed built-in test </summary>

![Drive report for a failed built-in test](/drive-certification/confirmed-drive-failure.png){.medium .framed}
</details>

<details>
<summary> Interrupted test </summary>

![Drive report offering a retry after an interruption](/drive-certification/interrupted-test.png){.medium .framed}
</details>

A drive can replace a damaged sector with a spare and keep working. A past remap stays in the report. If the count holds steady, that finding alone does not call for a replacement.

A pending sector is a spot the drive had trouble reading. If a quick check finds one, click **Run thorough test** before adding the drive to a pool. This checks the surface without erasing files. If the drive fails its own test, read the result before using it.

<details>
<summary> Pending sector found during a quick check </summary>

![Drive test report offering a read-only Thorough test](/drive-certification/pending-sectors-read-only.png){.medium .framed}
</details>

For the drive's reported measurements, click **Technical details** in the report. **Before** and **After** show the values the drive supplied. Some drives provide fewer measurements than others.

<details>
<summary> Technical details </summary>

![Before and after drive measurements](/drive-certification/technical-details.png){.medium .framed}
</details>

## Choose a deeper test

A passing quick check can offer **Run thorough test**. Click it to run the drive's extended built-in self-test without erasing files. The estimate is a guide, not a deadline; large drives and slower hardware can take longer. If the drive cannot complete a self-test, read the report's explanation rather than assuming the whole surface was checked.

<details>
<summary> Thorough test recommendation </summary>

![Quick check report offering a thorough test](/drive-certification/quick-report.png){.medium .framed}
</details>

For an unused hard drive with more recorded use, a passing report may offer **Run full test** instead. A full test attempts an extended self-test, then writes zeros across the drive and reads them back. After an unused hard drive passes a thorough or full test, **Run burn-in** is an optional deeper check. It writes and verifies four patterns, ending with zeros. These tests can take hours or days.

<details>
<summary> Full test and burn-in options </summary>

![A report offering full test and burn-in](/drive-certification/deeper-tests.png){.medium .framed}
</details>

> **Danger:** Full test and burn-in erase everything on the selected drive. Use them only on an unused hard drive whose contents you can lose. Canceling does not restore anything already overwritten.
{.is-danger}

![Backups kept separate from the drive being tested](/drive-certification/separate-backups.webp){.medium}

*Concept illustration: keep other copies separate from the drive you test.*

HexOS refuses these destructive tests on flash drives, boot drives, drives in use by a pool, and members of an exported pool. A full test checks writing as well as reading; it is not a repair for files in an existing pool. For that, see [Pool data errors](/troubleshooting/pool-data-errors).

If you decide to erase an eligible drive, click **Run full test** or **Run burn-in**. Read the confirmation. If HexOS detects existing data, type the drive's serial number. Click **Erase and test** only when you are ready to lose its contents. Click the **X** to leave without starting it.

<details>
<summary> Full test erase confirmation </summary>

![Confirmation requiring the drive serial before erasing](/drive-certification/erase-confirmation.png){.medium .framed}
</details>

<details>
<summary> Burn-in erase confirmation </summary>

![Burn-in erase confirmation](/drive-certification/burn-in-confirmation.png){.medium .framed}
</details>

## Tests for a drive already in a pool

Quick and Thorough tests do not erase data. Full and Burn-in tests do, so HexOS does not offer them for a drive in a pool, a spare, a boot drive, or a drive holding an exported pool. It also hides them when it cannot confirm that the hard drive is available.

A passing Quick check can still offer **Run thorough test** for a pool drive. After a Thorough test passes, the report keeps its result and findings. Use **Close** when you have finished reading it. You do not need to remove the drive from its pool or repeat the test to clear the message about unavailable tests.

<details>
<summary> Completed Thorough test on a pool drive </summary>

![A pool drive report with its findings and no destructive test offer](/drive-certification/pool-drive-report.png){.medium .framed}
</details>

## Common questions

### Why is my drive flagged when its built-in test or SMART check passed?

The built-in test and the drive's own SMART pass or fail result are only two checks. The report also reads the drive's error counts and other health readings. A line that says **The drive ran its own built-in test and passed.** does not cancel the other findings. Read all of them.

### Why is a drive unhealthy when TrueNAS shows no errors?

The **Read**, **Write** and **Checksum** numbers in TrueNAS count errors that ZFS saw. HexOS also looks at the drive's own self-test results and its last Drive Certification result. A failed self-test or a **Don't use this drive** result can mark a drive unhealthy while the ZFS counts are zero. A pool scrub does not replace these results. A failed long self-test stays until a later long test passes.

Open the report beside **Tested** to see what was found. Do not run a test only to clear the warning. Back up your files first.

### How do I check a used hot spare before I rely on it?

A spare that shows as available has not necessarily been tested. Open its pool, click the spare, then click **Test drive**. If the **Quick check** passes and offers **Run thorough test**, run it. Neither test erases the drive. Read the report before you rely on the spare. HexOS does not offer a full test or burn-in for a spare.

## Stop a test

Click **Cancel** beside the running test, then click **Stop the test**. The **X** closes the confirmation and leaves the run going. A stopped run does not count as a completed result. Stopping an erase test cannot undo the writes it has already made.

<details>
<summary> Stop confirmation </summary>

![Confirmation before stopping a drive test](/drive-certification/stop-test.png){.medium .framed}
</details>

## Drive statistics

**Settings** > **Preferences** > **Advanced settings** includes **Share drive statistics**. Click the switch to change the saved preference for the selected server. It is off unless enabled. Changing it needs the server owner’s HexOS sign-in and a connection to HexOS.

<details>
<summary> Drive statistics preference </summary>

![Share drive statistics switch](/drive-certification/statistics-sharing.png){.medium .framed}
</details>

The separate **Share hardware data** switch lets Hardware Advisor record drive models and findings from routine health readings. See [what hardware sharing collects](/features/health-and-capabilities#what-we-collect).

Fleet comparisons are not populated in this release. This switch records your preference for future comparisons; it does not add a comparison section to today's reports.

Separately, if a full test or burn-in detects a sharp sustained write-speed drop, HexOS can send the drive model, capacity, and speed measurements to its hardware catalog while connected to HexOS. That catalog update is independent of this switch. It does not include the drive's serial number or your files; the service records the reporting server to distinguish independent observations.

## If a test cannot start or finish

Read the error or report first. A drive may not support the requested self-test, may be disconnected, or may already be in use. Destructive tests can also be refused while three other full tests or burn-ins are running, or while a memory-test reboot is active. Do not remove a pool or erase a drive just to clear a refusal.

A lost browser or cloud connection does not itself stop a running test on the server. Power loss or a server restart can interrupt the drive's own self-test. Reopen the drive when the server returns and read the result. Some enterprise drives need a format before a destructive test; that preparation needs a connection to HexOS.

For pool-wide checking, use [Deep check](/features/storage/deep-check). For help interpreting a storage warning, see [Drive errors](/features/storage/drive-errors).
