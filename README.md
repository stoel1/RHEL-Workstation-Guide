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

Follow the chapters in order. On a clean setup, first boot and verify the custom kernel before installing NVIDIA. If NVIDIA packages are already installed for another kernel, installing a new kernel can trigger an automatic DKMS build for it; handle that build for the exact kernel release before rebooting.

1. [Clean RHEL installation and preparation](docs/01-clean-install.md)
2. [Build, package, install and boot an upstream kernel (validated: Linux 7.3.8-bore)](docs/02-upstream-kernel.md) — see its [optional BORE patch and kernel-configuration steps](docs/02-upstream-kernel.md#optional-build-customizations)
3. [Install and verify the NVIDIA open driver](docs/03-nvidia-driver.md)
4. [Troubleshooting and recovery](docs/04-troubleshooting.md)

## Important design decisions

- **Validated test kernel:** the current workstation has successfully booted upstream Linux **7.3.8-bore** (BORE 7.0.0) with NVIDIA open DKMS **620.70.10** and an RTX 5070. Linux **7.3.7-custom** and the RHEL kernel remain installed as fallback entries. This is a recorded test result, not a general compatibility guarantee.
- **RHEL kernel remains installed:** the Red Hat kernel is retained as a bootable fallback.
- **Build RPMs:** the kernel runtime RPM is installed with RPM; because of RHEL/custom-package file conflicts, the matching upstream kernel-devel tree is extracted from its RPM payload rather than registered as a package. RHEL's userspace `kernel-headers` package is retained.
- **Optional BORE build:** chapter 2 documents the Firelzrd BORE 7.0.0 patch tested against the Linux 7.3.8 source. BORE is opt-in; the exact patch must pass `git apply --check` against the source tree before it is applied.
- **NVIDIA comes last:** the NVIDIA driver is installed only after the custom kernel has booted and its matching development files are present.
- **Open kernel modules:** Blackwell GPUs require NVIDIA's open kernel modules. The guide uses the DKMS package path for the custom kernel, not RHEL's precompiled kmods.
- **No unrelated tweaks:** the scope ends at a working NVIDIA driver.

## Read before starting

This procedure replaces neither Red Hat support policy nor NVIDIA's compatibility guarantees. An upstream kernel is outside the normal RHEL kernel support matrix. Keep the official RHEL kernel installed and know how to select it in GRUB.

A custom kernel and third-party NVIDIA kernel modules also require special attention to UEFI Secure Boot. Read the Secure Boot section in [chapter 1](docs/01-clean-install.md) before proceeding.

## Current reference versions

**Current validated combination (9 December 2026):** Linux **7.3.8-bore**, Firelzrd BORE **7.0.0**, NVIDIA open DKMS **620.70.10**, and an NVIDIA GeForce RTX 5070. The machine booted successfully into `7.3.8-bore`; `nvidia-smi` reported KMD 620.70.10 and the RTX 5070 with display active; `cat /proc/sys/kernel/sched_bore` returned `1`. GNOME Shell and Xwayland were using the NVIDIA GPU. This confirms this exact workstation/kernel/driver combination only; it is not a general compatibility guarantee.

Linux **7.3.7-custom** also remains installed and previously booted successfully with NVIDIA 620.70.10. The RHEL 10.3 kernel remains installed as a recovery option. The earlier 7.3.8 Nouveau/GSP display-init failure was observed before the successful BORE/NVIDIA configuration; do not assume that result applies to the final `7.3.8-bore` setup. See the [compatibility/test matrix in chapter 3](docs/03-nvidia-driver.md#31-confirm-the-custom-kernel-development-tree).

RHEL 10.3 shipped with the 6.12 kernel family. The RHEL kernel remains the recovery option even after the upstream kernel becomes the default.

## Contributions and corrections

If a command changes in a future RHEL 10 or NVIDIA release, please open an issue or pull request with the relevant version and output. Prefer official Red Hat, kernel.org and NVIDIA documentation as references.

## Primary references

- [Red Hat Enterprise Linux release dates and shipped kernel versions](https://access.redhat.com/articles/red-hat-enterprise-linux-release-dates)
- [Kernel.org active kernel releases](https://www.kernel.org/releases.html)
- [NVIDIA Driver Installation Guide for RHEL](https://docs.nvidia.com/datacenter/tesla/driver-installation-guide/latest/red-hat-enterprise-linux.html)
- [NVIDIA open GPU kernel modules](https://github.com/NVIDIA/open-gpu-kernel-modules)
