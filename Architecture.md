# Architecture

Full docs: [`docs/architecture/`](https://github.com/seedon198/magnetite/tree/main/docs/architecture).

## Two goals

1. **Hardened by construction** — a microkernel in Rust: a tiny, memory-safe
   privileged core with no `unsafe` outside a small audited hardware layer.
   Drivers, the network stack, and filesystems are designed to run as isolated,
   least-privilege user-space servers, so a parser bug can't compromise the kernel.
2. **A native security platform (the goal)** — the system is being built to *do*
   security work (raw packet access, sniffing, scanning, fuzzing) via native
   tools driven by an embedded scripting runtime. This layer is future work (M7).

## Layers & the `unsafe` boundary

| Crate | Role | `unsafe` |
|---|---|---|
| `kernel` | the microkernel binary (logic, policy) | `#![forbid(unsafe_code)]`* |
| `hal` | x86-64 hardware access (CPU tables, MMIO, paging, asm) | the audited home of `unsafe` |
| `libs/boot-info` | architecture-neutral boot data | `forbid(unsafe)`, host-tested |
| `libs/frame-alloc` | bitmap physical-frame allocator policy | `forbid(unsafe)`, host-tested |
| `libs/page-table` | page-table entry/flag/address math + #PF decode | `forbid(unsafe)`, host-tested |
| `libs/capability`, `libs/sched`, `libs/ipc` | capability, scheduling and IPC logic | `forbid(unsafe)`, host-tested |
| `libs/elf`, `libs/loader`, `libs/server`, `libs/acpi`, `libs/pci`, `libs/uart`, `libs/vtd` | image validation, program loading, server runtime, PCI discovery, serial driver logic, IOMMU encodings | `forbid(unsafe)`, host-tested |
| `libs/sys` | the user side of the system calls | audited `unsafe` in `arch.rs` |

*The kernel's only `unsafe` exception is `kernel/src/boot/` (bootloader/linker
glue), under one `#![allow(unsafe_code)]`. A CI check
([`scripts/check-unsafe.sh`](https://github.com/seedon198/magnetite/blob/main/scripts/check-unsafe.sh))
enforces that `unsafe` appears only in `hal/`, `kernel/src/boot/` and
`libs/sys/src/arch.rs`.

The recurring pattern: **pure, host-tested policy in a `libs/` crate; the
`unsafe` hardware binding in `hal`.** The frame allocator, page tables, and
page-fault decoding all follow it.

## Security model

Capability-based (seL4-style): no ambient authority; every resource is an
unforgeable handle. See
[`docs/architecture/security-model.md`](https://github.com/seedon198/magnetite/blob/main/docs/architecture/security-model.md)
and the [threat model](https://github.com/seedon198/magnetite/blob/main/docs/architecture/threat-model.md).

## Boot

Limine boot protocol → long mode, higher-half kernel at `0xffffffff80000000`,
HHDM (direct map of physical RAM), memory map on entry. See
[`docs/architecture/boot.md`](https://github.com/seedon198/magnetite/blob/main/docs/architecture/boot.md).
