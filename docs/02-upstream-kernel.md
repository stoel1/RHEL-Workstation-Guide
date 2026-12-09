# 2. Build and install the upstream stable kernel

This chapter builds the latest stable kernel from kernel.org, packages it as RPMs, installs it with DNF, and makes it the default while retaining the Red Hat kernel as fallback.

Do not use a -rc release. Kernel.org distinguishes stable releases from mainline pre-release candidates.

## Optional build customizations

All optional kernel-source patches and kernel build/configuration changes belong in this chapter, before the RPM build. The default path remains an unmodified upstream stable kernel. Choose only the options you intend to test; do not combine unrelated patches or configuration changes without validating each one.

- [BORE scheduler patch](#optional-add-the-cachyos-bore-scheduler-patch): modifies the kernel source before configuration.
- [Kernel configuration](#23-reuse-the-working-rhel-kernel-configuration): select and verify Kconfig options before `make olddefconfig` and compilation.
- [Build and package](#24-build-binary-rpms): compile only after all selected changes are applied and the final kernel release string has been checked.

When additional optimization guides are added, their instructions should be linked here and applied at the appropriate stage below. Keep runtime tuning (for example CPU energy/performance policy) separate from compile-time kernel options; it does not belong in the kernel source patching stage.

## 2.1 Find the latest stable release

Open [kernel.org](https://www.kernel.org/) and read the version listed as **Stable**. Do not select mainline, linux-next, or a release ending in -rc.

For reference, the latest stable version on 9 December 2026 is 7.3.8. The version changes; update the variable below to the current stable release before running the commands.

```bash
KVER=7.3.8
```

## 2.2 Download and unpack

The following example is for the 7.x source series:

```bash
cd ~/Downloads
wget https://cdn.kernel.org/pub/linux/kernel/v7.x/linux-$KVER.tar.xz
tar -xf linux-$KVER.tar.xz
cd linux-$KVER
```

For a future major series, use the matching source directory on kernel.org.

### Optional: add the CachyOS BORE scheduler patch

The default path in this guide remains an unmodified upstream kernel using its upstream EEVDF scheduler. If you want to test BORE, apply the **BORE-only patch** from CachyOS before configuring or building the kernel. This is an optional kernel-source modification; setting a Kconfig option alone does not add BORE.

The CachyOS 7.3 patch is published here:

- [CachyOS BORE patch for Linux 7.3](https://github.com/CachyOS/kernel-patches/blob/master/7.3/sched/0001-bore-cachy.patch)
- [Raw patch file](https://raw.githubusercontent.com/CachyOS/kernel-patches/master/7.3/sched/0001-bore-cachy.patch)

From inside the unpacked kernel source directory, download and inspect the patch:

```bash
curl -fL \
  https://raw.githubusercontent.com/CachyOS/kernel-patches/master/7.3/sched/0001-bore-cachy.patch \
  -o 0001-bore-cachy.patch

head -n 20 0001-bore-cachy.patch
patch --dry-run -p1 < 0001-bore-cachy.patch
```

Only continue if the dry-run applies cleanly to the exact upstream source tarball you downloaded. The patch is maintained on a moving branch, so do not assume that a patch which worked with one 7.3.x point release will apply unchanged to every later point release. If it reports rejected hunks, offsets that concern you, or failed files, stop and locate a patch explicitly updated for that kernel version. Do not force it with `--fuzz` or `--force`.

Apply it only after the dry-run succeeds:

```bash
patch -p1 < 0001-bore-cachy.patch
```

The patch adds BORE scheduler code to the kernel; it modifies scheduler and task-management source files, not just `.config`. It introduces `CONFIG_SCHED_BORE` and `CONFIG_MIN_BASE_SLICE_NS`. It identifies the BORE implementation as version 7.0.0. BORE modifies the upstream fair scheduler/EEVDF path; it is not a separate scheduler class.

If you do **not** want BORE, skip this entire subsection and build the unmodified upstream kernel as described below.

For stronger supply-chain verification, verify the detached PGP signature published by kernel.org. The `.sign` file signs the uncompressed `.tar` archive, not the `.tar.xz` file. Download the signature, decompress a copy of the archive, and verify it:

```bash
wget "https://cdn.kernel.org/pub/linux/kernel/v7.x/linux-$KVER.tar.sign"
unxz -k "linux-$KVER.tar.xz"
gpg --verify "linux-$KVER.tar.sign" "linux-$KVER.tar"
```

A successful cryptographic check is meaningful only if the signing key fingerprint has independently been verified against a trusted kernel.org/maintainer source. Do not import an arbitrary key merely because GPG reports that it is missing. Remove the temporary uncompressed archive when verification is complete if disk space is limited:

```bash
rm -f "linux-$KVER.tar"
```

## 2.3 Reuse the working RHEL kernel configuration

```bash
cp "/boot/config-$(uname -r)" .config
```

The RHEL config can reference Red Hat certificate files that are not present in the upstream source tree. Clear those external paths:

```bash
scripts/config --set-str SYSTEM_TRUSTED_KEYS ""
scripts/config --set-str SYSTEM_REVOCATION_KEYS ""
```

Set a unique local version so this kernel cannot be confused with the distribution kernel. For the ordinary upstream build, use `-custom`. If you applied BORE, use a distinct suffix such as `-custom-bore` so its kernel release and DKMS modules cannot be confused with the non-BORE build:

```bash
# Choose exactly one:
scripts/config --set-str LOCALVERSION "-custom"
# BORE build instead:
# scripts/config --set-str LOCALVERSION "-custom-bore"

scripts/config --disable LOCALVERSION_AUTO
```

If you applied the BORE patch, explicitly enable it:

```bash
scripts/config --enable SCHED_BORE
```

Then resolve the configuration:

```bash
make olddefconfig
```

Review the settings:

```bash
grep -E '^(CONFIG_LOCALVERSION=|CONFIG_LOCALVERSION_AUTO=|CONFIG_SCHED_BORE=|CONFIG_MIN_BASE_SLICE_NS=)' .config
```

For a BORE build, confirm `CONFIG_SCHED_BORE=y`. The patch supplies a default `CONFIG_MIN_BASE_SLICE_NS=2000000`; keep that default for the first test. For a standard upstream build, `CONFIG_SCHED_BORE` should not be enabled.

## 2.4 Build binary RPMs

```bash
make -j"$(nproc)" binrpm-pkg
```

For a BORE build, the kernel release should include the distinct suffix, for example `7.3.8-custom-bore`. Verify it before installing:

```bash
make -s kernelrelease
```

This can take a while. Binary RPMs are normally placed under:

```bash
~/rpmbuild/RPMS/x86_64/
```

List and inspect the generated packages:

```bash
find ~/rpmbuild/RPMS -type f -name '*.rpm' -printf '%p\n'

for rpmfile in ~/rpmbuild/RPMS/x86_64/*.rpm; do
    rpm -qp --qf '%{NAME} %{VERSION}-%{RELEASE}.%{ARCH}\n' "$rpmfile"
done
```

The package set varies with build options and kernel.org packaging changes. Do not assume every RPM should be installed.

**Do not replace RHEL's userspace kernel-headers package** with the upstream kernel-headers RPM. The matching kernel-devel package is the important build tree for out-of-tree modules.

## 2.5 Install the custom kernel RPMs

Do not copy a guessed wildcard such as `kernel-7.3.8-*.rpm`: the RPM filename includes the local version suffix, for example `kernel-7.3.4_custom-2.el10.x86_64.rpm`. Build the runtime-kernel install list from the actual output:

```bash
RPMDIR="$HOME/rpmbuild/RPMS/x86_64"
KERNEL_RPMS=( "$RPMDIR"/kernel-"$KVER"*.rpm )
```

Inspect the selected files before installing:

```bash
printf '%s\n' "${KERNEL_RPMS[@]}"
```

Make sure the list contains the kernel image/package RPM for the exact build. If the build produced separate runtime subpackages, include all matching same-release runtime RPMs. If a glob did not match, Bash may leave the literal pattern in the array; stop and correct the paths rather than running DNF.

Install the custom kernel runtime RPMs with DNF:

```bash
sudo dnf install "${KERNEL_RPMS[@]}"
```

### Install the custom kernel-devel package separately

Do **not** include the custom `kernel-devel` RPM in that DNF transaction. On this RHEL system, `kernel-devel-matched` for the installed Red Hat kernel requires the exact matching Red Hat `kernel-devel` package. DNF therefore rejected the custom upstream `kernel-devel` package as a conflicting version.

The workaround that was actually confirmed was to install only the custom upstream `kernel-devel` RPM with RPM's dependency checks disabled:

```bash
KERNEL_DEVEL_RPM=( "$RPMDIR"/kernel-devel-"$KVER"*.rpm )
printf '%s\n' "${KERNEL_DEVEL_RPM[@]}"
sudo rpm -ivh --nodeps "${KERNEL_DEVEL_RPM[@]}"
```

This `--nodeps` exception is narrowly for the custom `kernel-devel` RPM. Do not use it for the kernel runtime RPMs or unrelated packages. The custom development package must match the exact kernel release that will be booted.

Do not install the upstream `kernel-headers` RPM over the RHEL userspace `kernel-headers` package. Keep the official RHEL `kernel-devel` and `kernel-devel-matched` packages installed.

If DNF reports a conflict between `kernel-devel-matched` and the custom upstream `kernel-devel` RPM, do not remove the RHEL development packages. The matched RHEL package requires the exact RHEL `kernel-devel` version. Follow the **Install the custom kernel-devel package separately** procedure above in this section; do not repeat or broaden the `--nodeps` workaround.

Verify installed packages and boot files:

```bash
rpm -qa | sort | grep '^kernel'
ls -lh /boot/vmlinuz-* /boot/initramfs-*.img
```

## 2.6 Set the custom kernel as default

Find the exact installed image path:

```bash
sudo grubby --info=ALL
```

Set the custom kernel image as default, substituting the exact path returned above:

```bash
sudo grubby --set-default /boot/vmlinuz-<custom-kernel-release>
sudo grubby --default-kernel
```

Do not delete the Red Hat kernel. Keep it available in the GRUB menu as the recovery option.

If the custom kernel's initramfs is missing, generate it using the exact kernel release string:

```bash
sudo dracut --force /boot/initramfs-<custom-kernel-release>.img <custom-kernel-release>
```

Only run this when the matching initramfs is absent or needs rebuilding.

## 2.7 Reboot and verify before installing NVIDIA

```bash
sudo reboot
```

After login:

```bash
uname -r
uname -a
```

If this is the optional BORE build, verify that it was compiled in and is enabled at runtime:

```bash
grep '^CONFIG_SCHED_BORE=' "/boot/config-$(uname -r)"
sysctl kernel.sched_bore
```

Expected for an enabled BORE build: `CONFIG_SCHED_BORE=y` and `kernel.sched_bore = 1`. If you chose the ordinary upstream build, this BORE check does not apply.

Confirm that the matching development tree exists:

```bash
KREL=$(uname -r)
test -e "/usr/src/kernels/$KREL/Makefile" && echo "Matching kernel-devel found"
```

Check GRUB:

```bash
sudo grubby --default-kernel
sudo grubby --info=ALL
```

If the machine does not boot correctly, select the retained Red Hat kernel from GRUB. Do not proceed to NVIDIA until the custom kernel boots reliably and its matching kernel-devel directory exists.

**Checkpoint:** the upstream stable kernel is installed as default, boots successfully, and the official RHEL kernel remains available as fallback. Continue to [chapter 3](03-nvidia-driver.md).
