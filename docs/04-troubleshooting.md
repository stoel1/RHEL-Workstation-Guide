# 4. Troubleshooting and recovery

This chapter covers failure modes relevant to a clean RHEL 10 installation, an upstream kernel build, and NVIDIA DKMS.

## 4.1 The custom kernel does not boot

1. Reboot and open the GRUB menu.
2. Select the retained Red Hat kernel.
3. Inspect installed kernels and GRUB entries:

    rpm -q kernel kernel-core kernel-modules
    sudo grubby --info=ALL
    sudo grubby --default-kernel

Do not remove the last known-good RHEL kernel.

If the custom kernel image exists but its initramfs is missing, rebuild it using the exact release string:

    sudo dracut --force /boot/initramfs-<kernel-release>.img <kernel-release>

## 4.2 Kernel build fails because a tool or library is missing

Check official repository access and identify which package provides the missing file:

    sudo dnf repolist --enabled
    sudo dnf provides '*/<missing-file>'

Common build dependencies include bc, bison, flex, dwarves, elfutils-libelf-devel, ncurses-devel, openssl-devel, perl, python3, rpm-build, rsync and zstd.

Do not install random Fedora packages or enable unrelated repositories to satisfy a RHEL build dependency.

## 4.3 RPM conflicts involving kernel-devel-matched

RHEL's kernel-devel-matched tracks Red Hat's own kernel. A custom upstream kernel has its own versioned kernel-devel tree.

    rpm -qa | sort | grep -E 'kernel.*(devel|headers)'
    find /usr/src/kernels -mindepth 1 -maxdepth 1 -type d -printf '%f\n'

Do not erase RHEL kernel packages to force a custom kernel RPM transaction. Do not replace the RHEL userspace kernel-headers package with an upstream one.


### Confirmed custom kernel-devel installation behavior

The custom upstream RPM retained the package name `kernel-devel`. A normal DNF install conflicted with `kernel-devel-matched`, because the latter requires the exact RHEL `kernel-devel` version. The user successfully installed `kernel-devel-7.2.11_custom-1.el10` with:

    sudo rpm -ivh --nodeps kernel-devel-7.2.11_custom-1.el10.x86_64.rpm

A later RHEL 10.3 package inventory showed `kernel-devel-7.3.1_custom-2.el10` installed alongside the matching RHEL `kernel-devel` and `kernel-devel-matched` packages. This is why chapter 2 separates the runtime kernel DNF transaction from the custom `kernel-devel` RPM installation.

## 4.4 NVIDIA module is missing for the custom kernel

Verify that the running kernel and development tree match:

    uname -r
    ls -ld "/usr/src/kernels/$(uname -r)"
    sudo dkms status

Inspect DKMS logs:

    sudo find /var/lib/dkms -type f \( -name make.log -o -name '*.log' \) -print

A module built for the RHEL kernel does not prove that a module exists for the upstream kernel. DKMS must build the open NVIDIA module for the exact custom kernel release. If the custom kernel was built with an optional patch or configuration variant, compare against the exact release selected in [chapter 2](02-upstream-kernel.md#optional-build-customizations).

Do not mix the NVIDIA .run installer with RPM/DNF-managed NVIDIA packages. Use one installation method only.

## 4.5 NVIDIA works on RHEL kernel but not custom kernel

This usually means the custom-kernel module build failed, matching development files are missing, or the module was not rebuilt after a kernel/driver update.

Boot the custom kernel and check:

    uname -r
    sudo dkms status
    modinfo nvidia
    sudo journalctl -b -k | grep -iE 'nvidia|nouveau|dkms|module'

If necessary, boot the RHEL kernel to recover a working desktop while repairing DKMS. Keep the RHEL kernel installed.

## 4.6 Nouveau is loaded

Check:

    lsmod | grep nouveau
    lspci -k -d 10de:

Do not blindly add multiple blacklist files. Follow the NVIDIA package's documented module-conflict procedure for the installed driver version, rebuild initramfs, and reboot. Verify that NVIDIA—not Nouveau—owns the GPU afterward.

**Historical limitation:** an earlier RHEL 10.2 test encountered this exact problem: `modprobe nvidia` returned `No such device` while Nouveau owned the RTX 5070. The previous conversations do not contain a confirmed successful blacklist-and-rebuild command sequence. Treat this as a stop condition and use the documentation for the exact installed NVIDIA package; this guide does not claim an unverified Nouveau fix as tested.

## 4.7 Secure Boot blocks the kernel or NVIDIA module

A locally built kernel and third-party DKMS module may not be trusted by Secure Boot.

    mokutil --sb-state
    sudo dmesg | grep -iE 'secure boot|lockdown|verification|key'

If Secure Boot is enabled, sign the kernel and NVIDIA modules with a key enrolled in the firmware/MOK trust chain. Signing only one of them is insufficient. For the simplest initial setup, this guide recommends disabling Secure Boot before starting; if it must remain enabled, implement and test the complete signing process first.

## 4.8 Collect useful diagnostics

Include these outputs when asking for help:

    cat /etc/redhat-release
    uname -a
    rpm -qa | sort | grep -E '^(kernel|nvidia|dkms)'
    sudo grubby --default-kernel
    sudo grubby --info=ALL
    sudo dkms status
    nvidia-smi
    sudo journalctl -b -k --no-pager | tail -n 250

Redact serial numbers, usernames, hostnames or other private details before posting logs publicly.


## 4.9 DNF reports that kernel packages were filtered by the NVIDIA plugin

A message similar to this can appear when the precompiled NVIDIA kernel-module workflow is active:

    NVIDIA driver: some kernel packages have been filtered due to missing precompiled modules.
    Please run "dnf nvidia-plugin" as a command to see a report on the filter being applied.

Inspect the plugin report:

    sudo dnf nvidia-plugin

When you are booted into the **official RHEL kernel** and need its matching RHEL development packages, the previously used workaround was to disable the NVIDIA plugin for that one DNF transaction:

    sudo dnf --disableplugin=nvidia install kernel-devel-$(uname -r) kernel-devel-matched kernel-headers

Do not use this command to install the custom upstream `kernel-devel` RPM. That separate package has the `kernel-devel-matched` dependency conflict described in chapter 2 and must be handled using the procedure there.

This warning is associated with the precompiled kmod workflow. This guide targets the DKMS open-module package for the custom upstream kernel. Verify which NVIDIA kernel-module packages are installed and review the DNF transaction. Do not force-install a precompiled module that was not built for the running kernel.

## 4.10 DKMS reports an incomplete CXL type (`struct cxl_dev_state`)

A separate error was observed with NVIDIA 615.71.10 during DKMS autoinstall for the RHEL 10.3 kernel `6.12.0-264.9.1.el10_3.x86_64`:

    nv-linux.h:1270:34: field 'cxlds' has incomplete type
    struct cxl_dev_state

This was distinct from the Linux 7.3 `dmem_cgroup_register_region()` API issue described in chapter 3. In the same troubleshooting session, `nvidia-smi` worked while booted into `7.3.1-custom`, even though DKMS reported a failed autoinstall for the RHEL kernel and a “Differences between built and installed modules” status.

Do not apply the DMEM patch to try to fix this CXL error; they are unrelated interfaces. The conversation history does not establish a confirmed fix for the CXL error. Check which kernel DKMS was building for, inspect that kernel's matching development headers and the full `make.log`, then test the custom-kernel target independently:

    uname -r
    sudo dkms status
    sudo find /var/lib/dkms -name make.log -print

Only consider the NVIDIA setup successful for this guide when the custom-kernel module is installed and `nvidia-smi` works while booted into that exact custom kernel.
