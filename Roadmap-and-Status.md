# Roadmap and Status

Full roadmap with hardening goals:
[`docs/roadmap.md`](https://github.com/seedon198/magnetite/blob/main/docs/roadmap.md).
Live tracking: [milestones](https://github.com/seedon198/magnetite/milestones).

| Milestone | Goal | Status |
|---|---|---|
| **M0** Foundation | Rust bare-metal build, Limine boot, serial, `xtask run`, CI | ✅ done (v0.0.1) |
| **M1** Kernel core | GDT/IDT/exceptions, panic+backtrace, logging, memory map, framebuffer | ✅ done (v0.1.0) |
| **M2** Memory & isolation | frame allocator, paging, W^X/NX, SMEP/SMAP, guards, heap, #PF diagnostics, KASLR | ✅ done (v0.2.0) |
| **M3** Capabilities & IPC | capability model: rights, cap space, Untyped/retype, invocation | ✅ done (v0.3.0) |
| **M4** Scheduling & userspace | threads, scheduler, ring 3, blocking IPC, syscall entry | ✅ done (v0.4.0) |
| **M5** User servers | first user-space server + device manager over IPC | ✅ done (v0.5.0) |
| **M6** Devices & network | virtio + NIC drivers (as servers), the network stack | 🚧 in progress |
| **M7** Security runtime | embedded scripting runtime + first native security tools | planned |

## M6 so far

- An Intel IOMMU blocks all DMA by default
- Interrupt remapping blocks every device interrupt
- A task can claim a PCI device and reach its registers
- A claimed device can DMA to the frames its driver maps, and nowhere else
- A virtio disk driver runs as a server and reads and writes sectors
- A virtio network driver sends and receives Ethernet frames
- Next: real NIC drivers, other hardware drivers and the network stack

## M5 detail

- Capability revoke through a derivation tree
- Notification wait, Untyped splitting, user-built CNodes, address spaces and threads
- The root task loads and starts a program
- The server runtime library
- The device manager, listing PCI devices
- A serial driver on COM2, running as a server
- A root server that keeps the device manager and serial driver running
- Released as v0.5.0; M6 is next

## M2 detail

| Issue | Item | Status |
|---|---|---|
| #38 | Physical frame allocator (bitmap) | ✅ |
| #39 | Page tables & per-address-space isolation | ✅ |
| #40 | W^X + NX (kernel image + HHDM) | ✅ |
| #41 | SMEP/SMAP, guard pages, kernel heap | ✅ |
| #42 | Page-fault diagnostics | ✅ |
| #47 | KASLR (PIE kernel + relocations) | ✅ |
| #43 | docs: memory-management + threat-model | ✅ |

*Status reflects merged/landed work; see the milestones page for the live view.*
