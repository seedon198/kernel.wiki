# Design Decisions (ADRs)

Every significant choice is recorded as an Architecture Decision Record with the
alternatives considered. Canonical source:
[`docs/adr/`](https://github.com/seedon198/magnetite/tree/main/docs/adr). Decisions
are made **with the maintainer**, not unilaterally.

| ADR | Decision |
|---|---|
| [0001](https://github.com/seedon198/magnetite/blob/main/docs/adr/0001-implementation-language.md) | Rust as the implementation language |
| [0002](https://github.com/seedon198/magnetite/blob/main/docs/adr/0002-toolchain.md) | Rust + LLVM toolchain, QEMU |
| [0003](https://github.com/seedon198/magnetite/blob/main/docs/adr/0003-bootloader.md) | Limine boot protocol |
| [0004](https://github.com/seedon198/magnetite/blob/main/docs/adr/0004-kernel-architecture.md) | Microkernel architecture |
| [0005](https://github.com/seedon198/magnetite/blob/main/docs/adr/0005-build-system.md) | Cargo workspace + `xtask` |
| [0006](https://github.com/seedon198/magnetite/blob/main/docs/adr/0006-security-model.md) | Capability-based security model |
| [0007](https://github.com/seedon198/magnetite/blob/main/docs/adr/0007-unsafe-policy.md) | `forbid(unsafe)` except an audited `hal` |
| [0008](https://github.com/seedon198/magnetite/blob/main/docs/adr/0008-native-tooling.md) | Native security tooling + scripting runtime |
| [0009](https://github.com/seedon198/magnetite/blob/main/docs/adr/0009-hand-rolled-cpu-tables.md) | Hand-roll the x86 CPU tables (no `x86_64` crate) |
| [0010](https://github.com/seedon198/magnetite/blob/main/docs/adr/0010-bitmap-frame-allocator.md) | Bitmap physical frame allocator |
| [0011](https://github.com/seedon198/magnetite/blob/main/docs/adr/0011-page-tables.md) | Own page tables, inherit the higher half, HHDM walker |
| [0012](https://github.com/seedon198/magnetite/blob/main/docs/adr/0012-wx-nx-enforcement.md) | Enforce W^X + NX (kernel image + HHDM) |
| [0013](https://github.com/seedon198/magnetite/blob/main/docs/adr/0013-kernel-heap.md) | Hand-rolled growable free-list kernel heap |
| [0014](https://github.com/seedon198/magnetite/blob/main/docs/adr/0014-page-fault-diagnostics.md) | Page-fault diagnostics + recoverable probes |
| [0015](https://github.com/seedon198/magnetite/blob/main/docs/adr/0015-kaslr.md) | Kernel KASLR via a position-independent image |
| [0016](https://github.com/seedon198/magnetite/blob/main/docs/adr/0016-capability-implementation.md) | Capability implementation (flat cap space, Untyped retype) |
| [0017](https://github.com/seedon198/magnetite/blob/main/docs/adr/0017-threads-and-scheduling.md) | Threads, context switch, and scheduling |
| [0018](https://github.com/seedon198/magnetite/blob/main/docs/adr/0018-synchronous-ipc.md) | Synchronous IPC over Endpoints |
| [0019](https://github.com/seedon198/magnetite/blob/main/docs/adr/0019-first-user-task.md) | The first user task: loading, confinement and the syscall ABI |
| [0020](https://github.com/seedon198/magnetite/blob/main/docs/adr/0020-capability-derivation-and-revoke.md) | Capability derivation tree and revoke |
| [0021](https://github.com/seedon198/magnetite/blob/main/docs/adr/0021-fpu-sse-state.md) | FPU and SSE state: enabled for every thread, saved eagerly with fxsave |
| [0022](https://github.com/seedon198/magnetite/blob/main/docs/adr/0022-notification-wait.md) | Notification wait: `Recv` on a Notification capability |
| [0023](https://github.com/seedon198/magnetite/blob/main/docs/adr/0023-user-threads-and-address-spaces.md) | User-created threads and address spaces |
| [0024](https://github.com/seedon198/magnetite/blob/main/docs/adr/0024-user-space-loader.md) | The root task loads programs |
| [0025](https://github.com/seedon198/magnetite/blob/main/docs/adr/0025-pci-configuration-access.md) | Read-only PCI configuration space for a device manager |
| [0026](https://github.com/seedon198/magnetite/blob/main/docs/adr/0026-io-port-capability.md) | An I/O port capability, and a serial driver in user space |
| [0027](https://github.com/seedon198/magnetite/blob/main/docs/adr/0027-root-server.md) | A root server that keeps the servers running, with boot checks in a separate task |
| [0028](https://github.com/seedon198/magnetite/blob/main/docs/adr/0028-iommu-default-deny.md) | An Intel IOMMU that blocks all DMA by default |
| [0029](https://github.com/seedon198/magnetite/blob/main/docs/adr/0029-interrupt-remapping.md) | Interrupt remapping that blocks every device interrupt |
| [0030](https://github.com/seedon198/magnetite/blob/main/docs/adr/0030-pci-device-capability.md) | A capability for one PCI function |
