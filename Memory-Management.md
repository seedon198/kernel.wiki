# Memory Management (M2)

The M2 milestone builds the kernel's virtual-memory subsystem and its hardware
hardening. Design rationale lives in ADRs 0010–0014 (see [[Design Decisions]]).

## Physical frame allocator (#38)
A **bitmap** allocator (one bit per 4 KiB frame) built from the Limine memory
map. Policy lives in the pure, host-tested `frame-alloc` crate; `hal::frame`
backs the bitmap with real RAM through the HHDM and **zeroes every frame on
allocation** (no stale-data leaks). Frame 0 and the bitmap's own storage are
reserved; double-free / free-of-untracked are caught as bugs. Single-frame for
now; large-page/DMA-contiguous allocation deferred. (ADR 0010)

## Page tables & address spaces (#39)
The kernel runs on page tables it owns. `page-table` (pure, host-tested)
encodes entries/flags and the virtual-address split; `hal::paging` provides an
`AddressSpace` with `map`/`unmap`/`translate`, walking tables via the HHDM and
allocating intermediate tables from the frame allocator. `new_kernel` inherits
the bootloader's higher-half mappings (kernel + HHDM) and switches `CR3`; the
lower half is managed at 4 KiB granularity. (ADR 0011)

## W^X + NX (#40)
The kernel sets and **verifies** its own permissions: `.text` R-X, `.rodata`
R+NX, `.data`/`.bss` RW+NX (from linker symbols), `EFER.NXE` enabled, and the
**HHDM made non-executable** (NX at the PML4 level — closes the
execute-from-physmap primitive). No mapping is both writable and executable.
(ADR 0012)

## SMEP/SMAP, guard pages, kernel heap (#41)
- **SMEP/SMAP** enabled in `CR4` where supported — the kernel can't execute or
  read user-accessible pages.
- **Stack guard pages** below each HAL-owned stack (IST #DF/NMI/#MC + `rsp0`),
  unmapped so an overflow faults instead of corrupting a neighbor.
- **Kernel heap** — a hand-rolled, growable first-fit free-list allocator with
  coalescing (`hal::heap`), wired to `GlobalAlloc`, so `Box`/`Vec`/`String`
  work; it maps more frames on demand. (ADR 0013)

## Page-fault diagnostics (#42)
The #PF handler decodes the error code into a plain-language cause and names the
region `CR2` landed in (kernel sections, HHDM, heap, stack guard — narrowest
match wins). A recoverable `probe_read` (a one-entry exception table) lets code
touch a possibly-unmapped address without crashing — the seed of the
fault-tolerant accessors user-memory access will need in M4. (ADR 0014)

## KASLR (#47)
The kernel is built as a position-independent executable (PIE); Limine slides it
to a random base each boot and applies its RELATIVE relocations. `kmain` logs the
slide so backtraces stay symbolizable. (ADR 0015) HHDM-base randomization is
configured but pending a newer Limine protocol revision.

## M2 complete
All M2 work is merged and released as **v0.2.0**. Full detail:
[`docs/architecture/memory-management.md`](https://github.com/seedon198/kernel/blob/main/docs/architecture/memory-management.md).
Next milestone: **M3 — Capabilities & IPC**.
