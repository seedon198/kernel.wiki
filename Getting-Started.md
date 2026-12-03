# Getting Started

Development works on **macOS (Apple Silicon & Intel)**, **Linux**, and
**Windows via WSL2** — you do not need an x86 machine. Full detail:
[`docs/development-environment.md`](https://github.com/seedon198/magnetite/blob/main/docs/development-environment.md).

## Prerequisites

```sh
rustup target add x86_64-unknown-none   # stable Rust, no nightly
# macOS:
brew install qemu xorriso
# Debian/Ubuntu:
sudo apt install qemu-system-x86 xorriso
```

## Build and run

```sh
git clone https://github.com/seedon198/magnetite.git && cd kernel
cargo xtask build        # cross-compile the kernel to x86_64-unknown-none
cargo xtask iso          # build a hybrid BIOS+UEFI bootable ISO
cargo xtask run          # build + boot in QEMU (serial on your terminal)
cargo xtask run --bios   # boot via SeaBIOS instead of UEFI/OVMF
cargo xtask debug        # boot paused with a GDB stub on :1234
```

On macOS the reliable local path is **UEFI (OVMF)**; set `OVMF=/path/to/edk2-x86_64-code.fd`
if auto-discovery misses it.

## Tests and checks (what CI runs)

```sh
cargo test                       # host unit tests (pure libs)
cargo fmt --all --check
cargo clippy --all-targets -- -D warnings
cargo clippy -p kernel -p hal --target x86_64-unknown-none -- -D warnings
./scripts/check-unsafe.sh        # unsafe confined to hal/ and kernel/src/boot/
./scripts/boot-test.sh           # boot in QEMU, assert the serial marker
```

## Contributing

One branch + PR per issue. See
[`CONTRIBUTING.md`](https://github.com/seedon198/magnetite/blob/main/CONTRIBUTING.md)
and the [Code of Conduct](https://github.com/seedon198/magnetite/blob/main/CODE_OF_CONDUCT.md).
