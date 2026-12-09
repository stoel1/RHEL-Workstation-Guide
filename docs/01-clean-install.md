# 1. Clean RHEL installation and preparation

This chapter starts with a blank system and prepares it for a custom kernel build. Do not install NVIDIA drivers yet.

## 1.1 Install RHEL 10 Workstation

1. Download the current RHEL 10.x Workstation ISO from the Red Hat Customer Portal.
2. Boot the installer in UEFI mode.
3. Select Workstation as the software environment.
4. Configure the target disk. The installer's default XFS layout is suitable.
5. Create your administrator account and enable administrator privileges.
6. Complete installation and boot into the new system.

Do not reuse old custom-kernel RPMs, old NVIDIA repositories, or configuration files from a previous installation.

### Disk layout

No custom partition scheme is required. Use UEFI, retain the EFI System Partition and /boot created by the installer, and keep the Red Hat kernel packages installed. Check the actual free space before building: a debug-enabled RHEL configuration can produce large module trees and RPM build artifacts, while each installed kernel also needs a kernel image and initramfs in `/boot`.

As a practical starting point, allocate **at least 2 GiB to `/boot`** and keep **30 GiB or more free** on the filesystem used for the kernel source and RPM build. These are planning recommendations, not hard kernel requirements; debug options, enabled modules, parallel builds and retained RPMs can increase usage. Check both the filesystem size and free space:

If using LVM, verify the actual volume group and logical-volume names before running storage commands. Never copy an lvextend command from another machine without checking its VG/LV names.

```bash
df -hT / /boot "$HOME"
lsblk -o NAME,SIZE,FSTYPE,MOUNTPOINTS
```

## 1.2 Secure Boot decision

A self-built upstream kernel and locally built NVIDIA DKMS modules are not automatically signed by Red Hat's Secure Boot signing keys.

For this guide, **Secure Boot signing is explicitly out of scope**. The tested build procedure does not provide a complete, validated chain for signing the custom x86_64 kernel and every NVIDIA DKMS module. Therefore, for the documented procedure, disable Secure Boot in UEFI before installing the custom kernel. This reduces boot-time protection. Do not assume that enrolling `/var/lib/dkms/mok.pub` alone is sufficient: the custom kernel image and all loaded modules must be trusted. Red Hat documents the separate kernel and module signing process in its [RHEL 10 Secure Boot signing guide](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html/managing_monitoring_and_updating_the_kernel/signing-a-kernel-and-modules-for-secure-boot). If you need Secure Boot enabled, stop here and implement that complete procedure separately before continuing.

Check the current state:

```bash
mokutil --sb-state
```

## 1.3 Register and update RHEL

Confirm registration:

```bash
sudo subscription-manager status
```

If needed, register using your Red Hat account or activation key.

Update the clean installation before compiling:

```bash
sudo dnf clean all
sudo dnf upgrade --refresh -y
sudo reboot
```

After reboot:

```bash
cat /etc/redhat-release
uname -r
```

The exact RHEL kernel NVR changes with errata. Do not hard-code an old kernel NVR.

## 1.4 Enable required repositories

For subscribed RHEL 10 x86_64, enable BaseOS, AppStream and CodeReady Builder:

```bash
sudo subscription-manager repos \
  --enable=rhel-10-for-x86_64-baseos-rpms \
  --enable=rhel-10-for-x86_64-appstream-rpms \
  --enable=codeready-builder-for-rhel-10-x86_64-rpms
```

Verify repository IDs:

```bash
sudo dnf repolist --enabled
```

Do not guess the CodeReady Builder ID. RHEL 10 x86_64 uses codeready-builder-for-rhel-10-x86_64-rpms.

## 1.5 Install kernel build dependencies

```bash
sudo dnf group install "Development Tools" -y
sudo dnf install -y \
  bc bison dwarves elfutils-libelf-devel flex git \
  ncurses-devel openssl-devel perl perl-generators \
  python3 rpm-build rsync tar wget xz zstd
```

Check the key tools:

```bash
gcc --version
make --version
rpmbuild --version
pahole --version
```

If DNF cannot find a dependency, resolve repository access before starting the build. Do not add unrelated third-party repositories as a workaround.

## 1.6 Record a recovery baseline

Record installed RHEL kernels and the current GRUB default:

```bash
rpm -q kernel kernel-core kernel-modules kernel-devel
sudo grubby --default-kernel
sudo grubby --info=ALL
```

Keep at least one known-good Red Hat kernel installed throughout this procedure.

**Checkpoint:** RHEL is updated, the required official repositories are enabled, build dependencies are installed, and the stock RHEL kernel boots. Continue to [chapter 2](02-upstream-kernel.md). If you plan to use an optional kernel patch or build configuration, review the [optional build customizations in chapter 2](02-upstream-kernel.md#optional-build-customizations) before configuring the kernel.
