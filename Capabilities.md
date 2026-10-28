# Capabilities (M3)

The microkernel's security core. Authority is exactly the set of unforgeable
**capabilities** a task holds — no ambient authority, no "root" — and rights can
only be **attenuated** when derived, never widened. Full detail:
[`docs/architecture/capabilities.md`](https://github.com/seedon198/kernel/blob/main/docs/architecture/capabilities.md)
and [security-model.md](https://github.com/seedon198/kernel/blob/main/docs/architecture/security-model.md).

As elsewhere, the pure algebra is a `forbid(unsafe)`, host-tested crate
(`capability`); the parts touching physical memory live in `hal`.

## Rights & capabilities (#53)
`Rights` is a set of bit flags; `Capability<Obj>` is an object handle + rights +
an optional badge. `derive(want)`/`mint(want, badge)` only ever weaken rights.
The kernel uses `Capability<ObjectRef>`, where `ObjectRef { kind, phys }` is a
tagged physical reference — object state lives in retyped memory (via the HHDM),
so capability copies share one object.

## Capability space (#54, #56)
A task's capabilities live in a flat slot table (`CapId` = index, O(1)) with
copy/mint/move/delete; copy/mint enforce attenuation. A **CNode** is the object
form — retyped storage holding a `Slot` array — and a growable two-level space
is composed from CNode capabilities.

## Untyped memory & retype (#55)
Objects are created by **retyping Untyped memory**; the kernel never
heap-allocates objects, so a task spends its own budget and can't exhaust kernel
memory. `Untyped` is a bump allocator over a physical region; `retype` carves
naturally-aligned, zeroed storage. Reclamation is whole-region (revoke).

## Object kinds (#56)
`Untyped`, `CNode`, `Frame`, `Endpoint`, `Notification`, `AddressSpace` (and
`Thread` in M4). Each has a storage layout; Endpoint/Notification/AddressSpace
have storage now, with their behavior arriving in M4.

## Invocation (#57)
Everything a task does is **invoke a capability** with a typed `Method`:
`invoke(cspace, cap, method) -> Result<InvokeOk, InvokeError>`. The kernel
authorizes (kind + required rights) then performs the effect — CNode cap
management, `FrameIdentify`, `UntypedRetype`, `NotificationSignal`. M4's ring-3
`syscall` decodes raw registers into a `Method` and calls this same path.

## Deferred to M4 (need threads)
Blocking synchronous IPC (`Endpoint` send/receive/call), the `syscall` boundary,
`Thread` objects and user `AddressSpace` mapping, and Untyped splitting/revoke.
