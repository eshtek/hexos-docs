---
title: One virtual CPU per VM
description: Understand why a server may limit each virtual machine to one virtual CPU and which VMs can run within that limit.
published: true
isPublished: true
date: 2026-12-04T00:00:00.000Z
tags: vm, vms, processor, cpu, virtualization
editor: markdown
dateCreated: 2026-12-04T00:00:00.000Z
---

# One virtual CPU per VM

A virtual CPU is a processor core that your server gives to a virtual machine. Some processors cannot provide the virtualization features TrueNAS needs to give more than one virtual CPU to a VM.

When TrueNAS reports this limit, Hardware Advisor explains it. HexOS also checks the limit before it starts a VM installation. It does not guess from the processor model.

## What you can do

Choose a VM that needs one virtual CPU or less. HexOS can use one virtual CPU for a custom VM when that VM's minimum requirement allows it. For a catalog VM, HexOS checks the minimum before starting the install.

A catalog VM that needs more than one virtual CPU cannot run on this server. The [VM guide](/features/vms) explains custom VM requirements and setup.

This is a hardware capability limit. Updating HexOS or changing a BIOS setting cannot add a processor feature the CPU does not provide. Your existing VMs are not changed.

For an overview of VM requirements and setup, see [VMs](/features/vms).
