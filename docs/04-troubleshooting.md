# 4. Troubleshooting and recovery

This chapter covers failure modes relevant to a clean RHEL 10 installation, an upstream kernel build, and NVIDIA DKMS.

## 4.1 The custom kernel does not boot

1. Reboot and open the GRUB menu.
2. Select the retained Red Hat kernel.
3. Inspect installed kernels and GRUB entries:

```bash
rpm -q kernel kernel-core kernel-modules
sudo grubby --info=ALL
sudo grubby --default-kernel
```

Do not remove the last known-good RHEL kernel.

If the custom kernel image exists but its initramfs is missing, rebuild it using the exact release string:

```bash
sudo dracut --force /boot/initramfs-<kernel-release>.img <kernel-release>
```

## 4.2 Kernel build fails because a tool or library is missing

Check official repository access and identify which package provides the missing file:

```bash
sudo dnf repolist --enabled
sudo dnf provides '*/<missing-file>'
```

Common build dependencies include bc, bison, flex, dwarves, elfutils-libelf-devel, ncurses-devel, openssl-devel, perl, python3, rpm-build, rsync and zstd.

Do not install random Fedora packages or enable unrelated repositories to satisfy a RHEL build dependency.

## 4.3 RPM conflicts involving kernel-devel-matched

For the tested RHEL 10.3 procedure, use [chapter 2, section 2.5](02-upstream-kernel.md#25-install-the-custom-kernel-rpms). The upstream `kernel-devel` RPM collided with shared `/usr/lib/.build-id` files from the installed custom kernel-devel package; direct installation and `--nodeps` were not the tested solution. The upstream `kernel-headers` RPM also marked the RHEL headers obsolete. The working workaround was to extract the kernel-devel RPM payload into a temporary directory and copy only `/usr/src/kernels/$KREL` into place, then create the matching `/lib/modules/$KREL/build` symlink. Do not remove the RHEL development packages or use `--replacefiles`.

RHEL's kernel-devel-matched tracks Red Hat's own kernel. A custom upstream kernel has its own versioned kernel-devel tree.

```bash
rpm -qa | sort | grep -E 'kernel.*(devel|headers)'
find /usr/src/kernels -mindepth 1 -maxdepth 1 -type d -printf '%f\n'
```

Do not erase RHEL kernel packages to force a custom kernel RPM transaction. Do not replace the RHEL userspace kernel-headers package with an upstream one.



## 4.4 NVIDIA module is missing for the custom kernel

Verify that the running kernel and development tree match:

```bash
uname -r
ls -ld "/usr/src/kernels/$(uname -r)"
sudo dkms status
```

Inspect DKMS logs:

```bash
sudo find /var/lib/dkms -type f \( -name make.log -o -name '*.log' \) -print
```

A module built for the RHEL kernel does not prove that a module exists for the upstream kernel. DKMS must build the open NVIDIA module for the exact custom kernel release. If the custom kernel was built with an optional patch or configuration variant, compare against the exact release selected in [chapter 2](02-upstream-kernel.md#optional-build-customizations).

Do not mix the NVIDIA .run installer with RPM/DNF-managed NVIDIA packages. Use one installation method only.

## 4.5 Custom kernel fails; boot using the RHEL fallback

This usually means the custom-kernel module build failed, matching development files are missing, or the module was not rebuilt after a kernel/driver update.

Boot the custom kernel and check:

```bash
uname -r
sudo dkms status
modinfo nvidia
sudo journalctl -b -k | grep -iE 'nvidia|nouveau|dkms|module'
```

If necessary, boot the RHEL kernel to recover the system while repairing DKMS. Keep the RHEL kernel installed. **Do not assume the NVIDIA desktop driver will work in that fallback boot:** a historical RHEL 10.3 DKMS attempt with NVIDIA `615.71.10` failed because of an incomplete `struct cxl_dev_state` type. The guide does not install a precompiled NVIDIA module for the custom upstream kernel. The RHEL kernel may therefore use Nouveau or a basic display path instead. A low-resolution, slow or otherwise limited desktop—and in some configurations a black screen until the display stack recovers—does not necessarily mean the RHEL kernel itself is broken.

## 4.6 Nouveau is loaded

Check:

```bash
lsmod | grep nouveau
lspci -k -d 10de:
```

Do not add a global blacklist that also changes the RHEL fallback entry. Use the per-kernel GRUB procedure in [section 3.8](03-nvidia-driver.md#38-check-whether-nouveau-already-owns-the-gpu), then rebuild the custom kernel's initramfs and reboot. NVIDIA's driver documentation explains why Nouveau must be prevented from loading; dracut documents `rd.driver.blacklist=nouveau`.

## 4.7 Secure Boot blocks the kernel or NVIDIA module

A locally built kernel and third-party DKMS module may not be trusted by Secure Boot.

```bash
mokutil --sb-state
sudo dmesg | grep -iE 'secure boot|lockdown|verification|key'
```

If Secure Boot is enabled, stop: signing is explicitly outside the scope of this guide. The custom kernel image and every loaded kernel module must be signed by keys trusted by the boot chain. Signing only NVIDIA modules or importing only the DKMS certificate is insufficient. For this documented procedure, disable Secure Boot in UEFI as described in [chapter 1](01-clean-install.md#12-secure-boot-decision). For an independently implemented Secure Boot setup, use the [official RHEL 10 signing procedure](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/10/html/managing_monitoring_and_updating_the_kernel/signing-a-kernel-and-modules-for-secure-boot).

## 4.8 Collect useful diagnostics

Include these outputs when asking for help:

```bash
cat /etc/redhat-release
uname -a
rpm -qa | sort | grep -E '^(kernel|nvidia|dkms)'
sudo grubby --default-kernel
sudo grubby --info=ALL
sudo dkms status
nvidia-smi
sudo journalctl -b -k --no-pager | tail -n 250
```

Redact serial numbers, usernames, hostnames or other private details before posting logs publicly.

## 4.9 DNF reports that kernel packages were filtered by the NVIDIA plugin

A message similar to this can appear when the precompiled NVIDIA kernel-module workflow is active:

```bash
NVIDIA driver: some kernel packages have been filtered due to missing precompiled modules.
Please run "dnf nvidia-plugin" as a command to see a report on the filter being applied.
```

Inspect the plugin report:

```bash
sudo dnf nvidia-plugin
```

When booted into the **official RHEL kernel**, if the NVIDIA plugin filters its matching RHEL development packages, disable the plugin for that one DNF transaction:

```bash
sudo dnf --disableplugin=nvidia install kernel-devel-$(uname -r) kernel-devel-matched kernel-headers
```

Do not use this command to install the custom upstream `kernel-devel` RPM. That separate package has the `kernel-devel-matched` dependency conflict described in chapter 2 and must be handled using the procedure there.

This warning is associated with the precompiled kmod workflow. This guide targets the DKMS open-module package for the custom upstream kernel. Verify which NVIDIA kernel-module packages are installed and review the DNF transaction. Do not force-install a precompiled module that was not built for the running kernel.

## 4.10 DKMS reports an incomplete CXL type (`struct cxl_dev_state`)

Historical DKMS logs for NVIDIA `615.71.10` on the RHEL 10.3 kernel `6.12.0-264.9.1.el10_3.x86_64` showed this separate error (the test date was not retained):

```bash
nv-linux.h:1270:34: field 'cxlds' has incomplete type
struct cxl_dev_state
```

This was distinct from the Linux 7.3 `dmem_cgroup_register_region()` API issue described in chapter 3. In the same troubleshooting session, `nvidia-smi` worked while booted into `7.3.1-custom`, even though DKMS reported a failed autoinstall for the RHEL kernel and a “Differences between built and installed modules” status.

Do not apply the DMEM patch to try to fix this CXL error; they are unrelated interfaces. No confirmed fix for this CXL error is included in this guide. Check which kernel DKMS was building for, inspect that kernel's matching development headers and the full `make.log`, then test the custom-kernel target independently:

```bash
uname -r
sudo dkms status
sudo find /var/lib/dkms -name make.log -print
```

Only consider the NVIDIA setup successful for this guide when the custom-kernel module is installed and `nvidia-smi` works while booted into that exact custom kernel.


## 4.11 NVIDIA DKMS fails with objtool `missing int3 after ret` on Linux 7.3.7

This specific failure was observed with NVIDIA open DKMS `620.70.10` targeting `7.3.7-custom`. It is distinct from the older `MITIGATION_RETHUNK` / naked-return failure in section 3.6.

The log contained repeated messages such as:

```text
nvidia.o: error: objtool: ...: missing int3 after ret
```

The tested workaround moved the `CONFIG_MITIGATION_SLS` objtool argument inside the `ifndef KBUILD_EXTMOD` block in:

```text
/usr/src/kernels/7.3.7-custom/scripts/Makefile.lib
```

This stopped objtool's SLS validation from being applied to external modules. After this targeted edit, `sudo dkms build nvidia/620.70.10 -k 7.3.7-custom` completed and signed the five NVIDIA modules. Subsequent DKMS installation and boot validation with the NVIDIA driver also succeeded on that kernel.

Read [chapter 3, section 3.10](03-nvidia-driver.md#310-nvidia-6207010-dkms-build-objtool-reports-missing-int3-after-ret-on-linux-737) for the exact kernel configuration, backup procedure, guarded edit, security trade-off, and build command. Do not treat this as a universal fix or assume that a successful build means the module has passed objtool's SLS checks.




## 4.12 NVIDIA 620.70.10 DKMS fails with a naked-return RETHUNK objtool error on Linux 7.3.8-bore

The initial DKMS autoinstall triggered by the `kernel-7.3.8_bore` RPM failed with errors such as:

```text
nvidia.o: error: objtool: ...: 'naked' return found in MITIGATION_RETHUNK build
```

This is separate from the `missing int3 after ret` error recorded for Linux 7.3.7 in [section 4.11](#411-nvidia-dkms-fails-with-objtool-missing-int3-after-ret-on-linux-737).

The tested 7.3.8 workaround placed both `--rethunk` and `--sls` objtool arguments inside an `ifndef KBUILD_EXTMOD` block in the matching `/usr/src/kernels/7.3.8-bore/scripts/Makefile.lib`. This let NVIDIA 620.70.10 DKMS build and install all five open modules. It does not disable the kernel's RETHUNK/SLS configuration, but it skips those objtool validation passes for external modules; the resulting NVIDIA module has not passed those specific objtool checks.

Read [chapter 3, section 3.11](03-nvidia-driver.md#311-nvidia-6207010-dkms-build-objtool-reports-a-naked-return-in-the-rethunk-build-on-linux-738-bore) for the exact edit, security limitation, and observed successful boot validation. Do not copy the edit blindly to another kernel release or driver version.


## 4.13 NVIDIA updates in DNF and GNOME Software

This workstation uses two measures documented in [chapter 3, section 3.12](03-nvidia-driver.md#312-hold-nvidia-driver-packages-to-avoid-automatic-updates):

1. DNF versionlock entries for the NVIDIA driver, CUDA, DKMS and related RPM packages.
2. GNOME Software's `org.gnome.software download-updates` setting set to `false`, which disables automatic update downloads for the current user.

Verify the package locks:

```bash
sudo dnf versionlock list
```

Verify the GNOME Software setting:

```bash
gsettings get org.gnome.software download-updates
```

Expected output is `false`. This does not disable every manual update check or user-initiated installation; it only disables automatic downloading.

Do not disable Flatpak updates for this purpose. Flatpak does not update the host NVIDIA kernel module or the RPM driver packages.
