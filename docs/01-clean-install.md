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

No custom partition scheme is required. Use UEFI, retain the EFI System Partition and /boot created by the installer, and leave enough free space in /boot for several kernels and initramfs files. Keep the Red Hat kernel packages installed.

If using LVM, verify the actual volume group and logical-volume names before running storage commands. Never copy an lvextend command from another machine without checking its VG/LV names.

## 1.2 Secure Boot decision

A self-built upstream kernel and locally built NVIDIA DKMS modules are not automatically signed by Red Hat's Secure Boot signing keys.

For the simplest first installation, disable Secure Boot in UEFI before installing the custom kernel. This reduces one layer of boot-time protection. If Secure Boot must remain enabled, stop and implement kernel and NVIDIA module signing with an enrolled Machine Owner Key (MOK) before continuing. Signing only the kernel is not sufficient; the NVIDIA modules must also be trusted.

Check the current state:

    mokutil --sb-state

## 1.3 Register and update RHEL

Confirm registration:

    sudo subscription-manager status

If needed, register using your Red Hat account or activation key.

Update the clean installation before compiling:

    sudo dnf clean all
    sudo dnf upgrade --refresh -y
    sudo reboot

After reboot:

    cat /etc/redhat-release
    uname -r

The exact RHEL kernel NVR changes with errata. Do not hard-code an old kernel NVR.

## 1.4 Enable required repositories

For subscribed RHEL 10 x86_64, enable BaseOS, AppStream and CodeReady Builder:

    sudo subscription-manager repos \
      --enable=rhel-10-for-x86_64-baseos-rpms \
      --enable=rhel-10-for-x86_64-appstream-rpms \
      --enable=codeready-builder-for-rhel-10-x86_64-rpms

Verify repository IDs:

    sudo dnf repolist --enabled

Do not guess the CodeReady Builder ID. RHEL 10 x86_64 uses codeready-builder-for-rhel-10-x86_64-rpms.

## 1.5 Install kernel build dependencies

    sudo dnf group install "Development Tools" -y
    sudo dnf install -y \
      bc bison dwarves elfutils-libelf-devel flex git \
      ncurses-devel openssl-devel perl perl-generators \
      python3 rpm-build rsync tar wget xz zstd

Check the key tools:

    gcc --version
    make --version
    rpmbuild --version
    pahole --version

If DNF cannot find a dependency, resolve repository access before starting the build. Do not add unrelated third-party repositories as a workaround.

## 1.6 Record a recovery baseline

Record installed RHEL kernels and the current GRUB default:

    rpm -q kernel kernel-core kernel-modules kernel-devel
    sudo grubby --default-kernel
    sudo grubby --info=ALL

Keep at least one known-good Red Hat kernel installed throughout this procedure.

**Checkpoint:** RHEL is updated, the required official repositories are enabled, build dependencies are installed, and the stock RHEL kernel boots. Continue to [chapter 2](02-upstream-kernel.md). If you plan to use an optional kernel patch or build configuration, review the [optional build customizations in section 2.2](02-upstream-kernel.md#optional-build-customizations) before configuring the kernel.
