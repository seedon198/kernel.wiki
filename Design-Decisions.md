# Design Decisions (ADRs)

Every significant choice is recorded as an Architecture Decision Record with the
alternatives considered. Canonical source:
[`docs/adr/`](https://github.com/seedon198/kernel/tree/main/docs/adr). Decisions
are made **with the maintainer**, not unilaterally.

| ADR | Decision |
|---|---|
| [0001](https://github.com/seedon198/kernel/blob/main/docs/adr/0001-implementation-language.md) | Rust as the implementation language |
| [0002](https://github.com/seedon198/kernel/blob/main/docs/adr/0002-toolchain.md) | Rust + LLVM toolchain, QEMU |
| [0003](https://github.com/seedon198/kernel/blob/main/docs/adr/0003-bootloader.md) | Limine boot protocol |
| [0004](https://github.com/seedon198/kernel/blob/main/docs/adr/0004-kernel-architecture.md) | Microkernel architecture |
| [0005](https://github.com/seedon198/kernel/blob/main/docs/adr/0005-build-system.md) | Cargo workspace + `xtask` |
| [0006](https://github.com/seedon198/kernel/blob/main/docs/adr/0006-security-model.md) | Capability-based security model |
| [0007](https://github.com/seedon198/kernel/blob/main/docs/adr/0007-unsafe-policy.md) | `forbid(unsafe)` except an audited `hal` |
| [0008](https://github.com/seedon198/kernel/blob/main/docs/adr/0008-native-tooling.md) | Native security tooling + scripting runtime |
| [0009](https://github.com/seedon198/kernel/blob/main/docs/adr/0009-hand-rolled-cpu-tables.md) | Hand-roll the x86 CPU tables (no `x86_64` crate) |
| [0010](https://github.com/seedon198/kernel/blob/main/docs/adr/0010-bitmap-frame-allocator.md) | Bitmap physical frame allocator |
| [0011](https://github.com/seedon198/kernel/blob/main/docs/adr/0011-page-tables.md) | Own page tables, inherit the higher half, HHDM walker |
| [0012](https://github.com/seedon198/kernel/blob/main/docs/adr/0012-wx-nx-enforcement.md) | Enforce W^X + NX (kernel image + HHDM) |
| [0013](https://github.com/seedon198/kernel/blob/main/docs/adr/0013-kernel-heap.md) | Hand-rolled growable free-list kernel heap |
| [0014](https://github.com/seedon198/kernel/blob/main/docs/adr/0014-page-fault-diagnostics.md) | Page-fault diagnostics + recoverable probes |
| [0015](https://github.com/seedon198/kernel/blob/main/docs/adr/0015-kaslr.md) | Kernel KASLR via a position-independent image |
| [0016](https://github.com/seedon198/kernel/blob/main/docs/adr/0016-capability-implementation.md) | Capability implementation (flat cap space, Untyped retype) |
