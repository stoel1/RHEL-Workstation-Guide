# RHEL Workstation Guide

A practical, chronological guide for building a clean **RHEL 10.3 Workstation** with an upstream stable Linux kernel and NVIDIA's open kernel modules.

The guide deliberately ends when the NVIDIA driver is installed and verified. It does **not** cover Steam, gaming, GNOME customization, monitoring, or post-driver workstation applications.

## Target system

The primary reference hardware is an x86_64 desktop with:

- Intel Core i9-13900K
- NVIDIA GeForce RTX 5070 (Blackwell)
- UEFI motherboard
- RHEL 10 Workstation subscription
- GNOME desktop

The instructions are written to be reusable on similar RHEL 10 x86_64 systems. Hardware-specific details are called out where necessary.

## Required order

Follow the chapters in order. Do not install NVIDIA drivers before the custom kernel has booted successfully.

1. [Clean RHEL installation and preparation](docs/01-clean-install.md)
2. [Build, package, install and boot Linux 7.3.7](docs/02-upstream-kernel.md) — see its [optional patch and kernel-configuration steps](docs/02-upstream-kernel.md#optional-build-customizations)
3. [Install and verify the NVIDIA open driver](docs/03-nvidia-driver.md)
4. [Troubleshooting and recovery](docs/04-troubleshooting.md)

## Important design decisions

- **Pinned test kernel:** this revision of the guide targets upstream Linux **7.3.7**. It is pinned to compare behavior against the RTX 5070/Nouveau boot problem observed with 7.3.8. Release candidates are not used.
- **RHEL kernel remains installed:** the Red Hat kernel is retained as a bootable fallback.
- **Build RPMs:** the custom kernel is packaged and installed through DNF rather than copied into the system manually.
- **Optional BORE build:** chapter 2 includes an optional CachyOS BORE scheduler patch for Linux 7.3.x. The default guide remains an unmodified upstream EEVDF kernel; BORE is opt-in and must pass a patch dry-run against the exact kernel source.
- **NVIDIA comes last:** the NVIDIA driver is installed only after the custom kernel has booted and its matching development files are present.
- **Open kernel modules:** Blackwell GPUs require NVIDIA's open kernel modules. The guide uses the DKMS package path for the custom kernel, not RHEL's precompiled kmods.
- **No unrelated tweaks:** the scope ends at a working NVIDIA driver.

## Read before starting

This procedure replaces neither Red Hat support policy nor NVIDIA's compatibility guarantees. An upstream kernel is outside the normal RHEL kernel support matrix. Keep the official RHEL kernel installed and know how to select it in GRUB.

A custom kernel and third-party NVIDIA kernel modules also require special attention to UEFI Secure Boot. Read the Secure Boot section in [chapter 1](docs/01-clean-install.md) before proceeding.

## Current reference versions

**Current test target: Linux 7.3.7.** This is a deliberate temporary pin, not a claim that 7.3.7 is the latest stable release. Linux **7.3.8** was built successfully but did not boot reliably on the RTX 5070 without `nomodeset`; the retained boot log showed Nouveau/GSP display initialization errors and repeated notifier/window timeouts. The 7.3.7 build is being tested to determine whether the behavior differs.

**NVIDIA test-status distinction:** historical validation records show Linux **7.3.0-custom** with NVIDIA **615.71.10** and an RTX 5070 working end-to-end; **7.3.1-custom** also had a successful `nvidia-smi` result. The exact test dates were not retained. Neither 7.3.7 nor 7.3.8 has been validated with that NVIDIA driver. Treat every new kernel/driver pair as unverified until DKMS builds for that exact kernel and `nvidia-smi` succeeds after reboot. See the [compatibility/test matrix in chapter 3](docs/03-nvidia-driver.md#31-confirm-the-custom-kernel-development-tree).

RHEL 10.3 shipped with the 6.12 kernel family. The RHEL kernel remains the recovery option even after the upstream kernel becomes the default.

## Contributions and corrections

If a command changes in a future RHEL 10 or NVIDIA release, please open an issue or pull request with the relevant version and output. Prefer official Red Hat, kernel.org and NVIDIA documentation as references.

## Primary references

- [Red Hat Enterprise Linux release dates and shipped kernel versions](https://access.redhat.com/articles/red-hat-enterprise-linux-release-dates)
- [Kernel.org active kernel releases](https://www.kernel.org/releases.html)
- [NVIDIA Driver Installation Guide for RHEL](https://docs.nvidia.com/datacenter/tesla/driver-installation-guide/latest/red-hat-enterprise-linux.html)
- [NVIDIA open GPU kernel modules](https://github.com/NVIDIA/open-gpu-kernel-modules)
