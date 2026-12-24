---
title: Open Source Licenses
description: Where to get the source code for open source software that HexOS ships in modified form.
published: true
date: 2026-11-26T00:00:00.000Z
tags:
editor: markdown
dateCreated: 2026-11-26T00:00:00.000Z
---

# Open Source Licenses

HexOS includes open source software. When we ship a modified copy of a program licensed under the GNU General Public License (GPL), we publish the exact source code it was built from.

## Memtest86+

The memory test in HexOS runs [Memtest86+](https://memtest.org), licensed under the GPL version 2. HexOS ships a modified build. It adds a way to save the test result where HexOS can read it after the server restarts, and a way to stop after a set number of passes.

| | |
| --- | --- |
| Version | 9.00-hexos.7 |
| Source code | [memtest86plus-9.00-hexos.7-source.tar.gz](https://downloads.hexos.com/memtest/memtest86plus-9.00-hexos.7-source.tar.gz) |
| SHA-256 | `dae39f375bee263e53708085a4a840a2c829085bdba6242f73939a8ccb9b4926` |
| Repository | [github.com/eshtek/memtest86plus](https://github.com/eshtek/memtest86plus), tag `v9.00-hexos.7` |

The version shown in the memory test report can be higher than the latest upstream release. HexOS uses its own fork based on the in-development 9.00 line, not the released 8.10. The released 8.10 does not have the following:

- Support for the maximum number of passes and for ECC, which HexOS needs to return to HexOS automatically after the test.
- Fixes for hangs on some servers when starting the processors (x2APIC and MADT).
- The test suite for DDR5-era memory.

The report names the build in the form "Memtest86+ HexOS build 4 (based on the in-development 9.00)".

The archive is the output of `git archive v9.00-hexos.7` from that repository. The original, unmodified Memtest86+ is available from [memtest.org](https://memtest.org).
