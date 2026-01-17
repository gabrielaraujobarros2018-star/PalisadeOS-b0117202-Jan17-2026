# PalisadeOS — b01172026

PalisadeOS is a firmware-to-kernel operating system designed to run on both **desktop-class PCs** and **Android-class mobile devices**. This repository represents **build b01172026**, a foundation snapshot focused on structure, boot correctness, and reproducibility rather than end-user features.

---

## Build Identification

- **Build ID:** b01172026  
- **Date:** 2026-01-17  
- **Status:** Foundation / Pre-bootable  
- **Targets:**  
  - x86_64 (UEFI desktops and laptops)  
  - ARM64 (Android A/B devices)

---

## Project Goals

- Direct firmware → kernel boot path
- Minimal intermediaries (no GRUB, no systemd-boot)
- Real hardware bring-up, not emulation-first
- Deterministic, reproducible builds
- Unified OS architecture for phones and desktops
- Small, inspectable, auditable codebase

---

## Boot Model

### x86_64 (UEFI)
- UEFI firmware loads an EFI-stub-enabled Linux kernel (`BOOTX64.EFI`)
- Kernel is entered directly with firmware-provided memory maps and ACPI
- No secondary bootloader is used

### ARM64 (Android)
- Vendor boot ROM and bootloader select A/B slot
- `boot.img` contains kernel + initramfs
- Control transfers directly to the kernel entry point
- Verified Boot is currently bypassed

---

## Kernel Status

- Upstream Linux kernel used as base
- Patch queue is minimal, linear, and PalisadeOS-specific
- Kernel is **not yet fully implemented or compiled** in this build
- No kernel binaries are shipped in b01172026

This build establishes *how* the kernel will be built and integrated, not a finished kernel.

---

## Toolchain and Builds

- Cross-compilation for x86_64 and ARM64
- LLVM/Clang as primary compiler
- Pinned toolchain versions
- Deterministic timestamps (`SOURCE_DATE_EPOCH`)
- Date-based build stamping (`b01172026`)
- Designed to run on Linux hosts and Android (Termux)

CI enforces reproducibility and fails on binary drift.

---

## Images and Deployment

Defined but dependent on kernel completion:

- **UEFI ESP image** for x86_64
- **Android fastboot `boot.img`** for ARM64
- Consistent artifact naming:
  - `palisadeos-uefi-x86_64-b01172026.img`
  - `palisadeos-android-arm64-b01172026.boot.img`

Images are not produced in this build due to missing kernel binaries.

---

## Scope of This Build

Included:
- Complete repository structure
- Defined boot flow for all targets
- Toolchain and CI infrastructure
- Image formats and deployment paths
- Documentation and release framing

Excluded / Non-goals:
- End-user usability
- Security hardening
- Feature completeness
- Polished UI or applications

---

## Intended Audience

- OS developers
- Low-level systems engineers
- Firmware, kernel, and boot-flow enthusiasts

This is **not** a consumer OS build.

---

## Forward Direction

Next builds will focus on:
- Completing and compiling the kernel
- First successful boots on real hardware
- Hardware driver bring-up
- Init and userland execution
- Early UI and interaction layers

---

## License

License information will be finalized in a future build.

---

**PalisadeOS b01172026** exists to lock the foundation in place. Everything that follows builds on this.
