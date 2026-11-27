# QuantiumV SDK

> **Work in progress.** The SDK is in early development and not yet usable. Progress is tracked in the [milestones](https://github.com/quantiumv/sdk/milestones).

The software development kit for [QuantiumV](https://github.com/quantiumv/core), a 64-bit RISC-V core (RV64GC, M/S/U privilege modes, Sv39 virtual memory): everything needed to write software for QuantiumV and run it, from the first instruction after reset up to Linux.

## Scope

- **Bare metal**: build rules, startup code and linker script, drivers for the UART, CLINT timer and PLIC, trap handling, and a small C library with `printf`.
- **FreeRTOS**: FreeRTOS's RISC-V port adapted to QuantiumV, with drivers that work under it.
- **Linux**: a device tree, OpenSBI built for QuantiumV, a kernel and initramfs built with Buildroot, and a bootable memory image.
- **Tools**: running programs on the core in simulation, automated tests, and a release bundle for each of the three flavours.

## Requirements

- Linux, or Windows with WSL 2 (Ubuntu 24.04). On WSL, keep the work in the Linux file system rather than under `/mnt/c/`: the simulator is much slower across the Windows boundary.
- The RISC-V GNU toolchain (`riscv64-unknown-elf-gcc`), GNU Make, `dtc` and `qemu-system-riscv64`.
- Icarus Verilog 13, built from source (the Ubuntu package is too old for the core).
- A clone of [`core`](https://github.com/quantiumv/core), with `CORE_REPO_PATH` pointing at it.

## Contributing

Discuss anything larger than a fix on [Discord](https://discord.gg/sQjhBvWXjF) first. Use one branch per change and keep commits small. New features come with an example and its expected output, and pull requests include the commands that were run and their output.

## Maintainer

[@samrahm](https://github.com/samrahm)
