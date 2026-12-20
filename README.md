<p align="center"><img src="https://raw.githubusercontent.com/ormastes/simple/release/1.0.0/assets/brand/simple-iceman.svg" width="72" alt="Simple"></p>

# simple-baremetal

Minimal bare-metal "hello world" programs, linker scripts and RISC-V test programs for running Simple-oriented firmware experiments under QEMU.

Part of the [Simple](https://github.com/ormastes/simple) ecosystem; see also [simply](https://github.com/ormastes/simply).

## Status

Example collection. Several architectures ship only assembly sources and linker scripts; you need a matching cross toolchain to produce ELF files. Prebuilt ELFs are checked in for x86, x86_64 and several RV32 variants.

## Requirements

- QEMU (`qemu-system-i386`, `qemu-system-x86_64`, `qemu-system-arm`, `qemu-system-aarch64`, `qemu-system-riscv32`, `qemu-system-riscv64`)
- Cross assembler/linker for the target (for RISC-V: `riscv64-linux-gnu-as/ld` or `riscv64-unknown-elf-as/ld`)

## Quick start

```sh
cd baremetal
sh build.shs      # builds the RISC-V test ELFs (requires a RISC-V binutils)
qemu-system-x86_64 -kernel hello_x86_64.elf -nographic
qemu-system-riscv32 -M virt -kernel hello_riscv32.elf -nographic
```

See `baremetal/README.md` for the per-architecture QEMU commands.

## Layout

```
baremetal/
  hello_<arch>.s       # hello-world sources (x86, x86_64, arm, arm64, riscv32, riscv64)
  *.ld                 # linker scripts per architecture
  build*.spl, build.shs# build helpers
  riscv32_test/        # C startup + semihosting test programs
  *.spl                # Simple bare-metal samples (blinky_stm32f4, timer_riscv32, ...)
```

## License

No LICENSE file is present in this repository yet.
