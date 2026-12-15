---
title: Read a Hardware Advisor build
description: Check the parts, prices and storage capacity in a build prepared by HexOS staff.
published: true
date: 2026-12-07T00:00:00.000Z
tags: hardware, storage, hardware advisor
editor: markdown
dateCreated: 2026-12-07T00:00:00.000Z
---

# Read a Hardware Advisor build

HexOS staff can prepare a parts list for the server you want to build. Tell staff where you will buy the parts, how much you want to spend and how much storage you need. Mention apps, Virtual Machines or media transcoding if you plan to use them. You can also ask for refurbished parts, quiet operation or a particular store.

## Open your private build link

Open the link that HexOS staff sent you. You can read the parts list without signing in. Anyone you forward the link to can also read it. The link expires after 30 days. Staff can end access sooner or send you a new link. A new link replaces the old one, so the old link stops working. If you see **This link is unavailable**, ask the person who shared it for a new link.

The shared page shows the saved parts and quantities. Each available price has a date. **Check live price** means the amount is missing or has expired. When some amounts are missing, **Estimated subtotal** adds up only the parts that have a price. If every amount is missing, the page shows **Estimated subtotal unavailable**. The page also says when some delivery costs are unknown.

<details>
<summary> Shared parts list with missing prices </summary>

![Shared build with the quantities, price status and store links for each sample part.](/features/hardware-advisor-builds/images/shared-build.png){.large .framed}
</details>

Click a store name to open its listing. **Check price on Amazon** and **Check price on eBay** search for the part in the build’s country. US and Canadian builds also offer **Check price on Newegg**. A search opens in a new tab. Check the exact model, condition, quantity, delivery costs and price before you buy.

If you see **Build needs review**, ask staff to check the parts again before you buy.

<details>
<summary> A build that needs another check </summary>

![The review message shown in place of the parts and purchase links.](/features/hardware-advisor-builds/images/build-needs-review.png){.large .framed}
</details>

## Check the parts list

The sheet shows the quantity and model for each part. For a replacement or a different store listing, ask staff to check the exact model, hardware revision and software again. Two products with similar names can have different network chips, firmware or memory requirements.

<details>
<summary> Sample parts list with an estimated total </summary>

![Sample build sheet showing the number of drives and the dated price for each part.](/features/hardware-advisor-builds/images/sample-build-sheet.png){.large .framed}
</details>

The storage figure allows for the drives used for protection. It is a starting capacity before filesystem overhead. The boot SSD is separate from your data drives. Staff can show cheaper and faster options when their parts library contains another suitable combination.

**Estimated total** includes the listed parts and known shipping. The sheet identifies missing shipping costs. An **Estimated subtotal** means one or more prices are missing or have expired. Check the store price, tax, delivery costs, stock and condition before you buy. **Check price on Amazon** opens a search for the model. It adds no price to the estimate.

## Understand the hardware evidence

A part can be suitable even when few owners have reported it. A count of servers that reported a part shows how often it was seen. A clean result applies to a particular warning on the listed hardware and software. It requires at least 25 different sharing servers with enough measured time. It cannot predict the life of the unit you buy.

A refurbished drive can have many hours of earlier use. Check its power-on hours and warranty with the seller. The model's annual failure rate covers drives HexOS observed entering service new.

A part with a matching data-risk or missing-driver warning is left out. Staff can include a part with another warning only after verifying that the exact configuration starts with the fix active. A fix that you must apply yourself does not qualify.

Staff can reopen a saved build to check prices and warnings before you order. Your server's existing sharing choice stays in effect. Reading a build requires no new hardware report.

See the [hardware requirements](/getting-started/overview) and [hardware sharing choices](/features/health-and-capabilities).
