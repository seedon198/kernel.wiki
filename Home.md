# Magnetite project wiki

A from-scratch, security-focused **x86-64 microkernel** in Rust: hardened and
capability-based, the foundation of a security/pentesting OS. For **authorized**
security research and testing only.

> This wiki is a navigable overview. The canonical, versioned docs live in the
> repository under [`docs/`](https://github.com/seedon198/magnetite/tree/main/docs)
> and the [ADRs](https://github.com/seedon198/magnetite/tree/main/docs/adr); this
> wiki summarizes them and links out.

## What exists today

The kernel boots on x86-64 (UEFI + BIOS) in QEMU and owns the machine's core:
its own GDT/IDT, exception handling with diagnostics and backtraces, CPU-feature
detection, a physical frame allocator, its own page tables, W^X/NX enforcement,
SMEP/SMAP, stack guard pages, a growable kernel heap, page-fault diagnostics,
capabilities, threads, ring 3 and synchronous IPC. Latest release: **v0.5.0**
(milestone M5). In M5, the root task loads a program, runs it as a
server, calls it and stops it; a device manager lists the PCI devices, a serial driver runs as a server, and a root server keeps both running. M6, devices and network, is in progress: an Intel IOMMU now blocks all DMA and device interrupts by default.

## Start here

- **[[Getting Started]]** — build and run it (macOS / Linux / WSL2; no x86 box needed).
- **[[Architecture]]** — microkernel design, capabilities, the `hal`/`unsafe` boundary.
- **[[Memory Management]]** — the M2 virtual-memory and hardening subsystem.
- **[[Capabilities]]** — the M3 capability model (the security core).
- **[[Roadmap and Status]]** — milestones M0–M7 and where we are.
- **[[Design Decisions]]** — the ADR index (why each choice was made).

## Links

- Repository: https://github.com/seedon198/magnetite
- Releases: https://github.com/seedon198/magnetite/releases
- Milestones: https://github.com/seedon198/magnetite/milestones
