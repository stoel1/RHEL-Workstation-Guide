# 2. Build and install the upstream stable kernel

This chapter documents the tested Linux **7.3.8-bore** build from kernel.org, including BORE 7.0.0, RPM packaging, installation on RHEL 10.3, and retention of the Red Hat kernel as fallback. The same process can be used for an unmodified upstream build by skipping the optional BORE patch.

Do not use a -rc release. Kernel.org distinguishes stable releases from mainline pre-release candidates.

## Optional build customizations

All optional kernel-source patches and kernel build/configuration changes belong in this chapter, before the RPM build. The default path remains an unmodified upstream stable kernel. Choose only the options you intend to test; do not combine unrelated patches or configuration changes without validating each one.

- [BORE scheduler patch](#optional-add-the-firelzrd-bore-700-scheduler-patch): modifies the kernel source before configuration.
- [Kernel configuration](#23-reuse-the-working-rhel-kernel-configuration): select and verify Kconfig options before `make olddefconfig` and compilation.
- [Build and package](#24-build-binary-rpms): compile only after all selected changes are applied and the final kernel release string has been checked.

When additional optimization guides are added, their instructions should be linked here and applied at the appropriate stage below. Keep runtime tuning (for example CPU energy/performance policy) separate from compile-time kernel options; it does not belong in the kernel source patching stage.

## 2.1 Select the upstream source release

Use the exact upstream source release **7.3.8** for the recorded BORE test. Do not substitute a release candidate source archive or assume a patch for one 7.3.x point release applies to another.

```bash
KVER=7.3.8
```

## 2.2 Download, verify and unpack

The following example is for the 7.x source series. Download both the compressed source archive and its detached signature:

```bash
cd ~/Downloads
wget "https://cdn.kernel.org/pub/linux/kernel/v7.x/linux-$KVER.tar.xz"
wget "https://cdn.kernel.org/pub/linux/kernel/v7.x/linux-$KVER.tar.sign"
```

The .sign file signs the **uncompressed .tar archive**, not the .tar.xz file. Decompress a copy first; verify the signature before extracting the source tree.

Import the kernel maintainer's public key through kernel.org's Web Key Directory. For this release, the signature identifies Greg Kroah-Hartman's key:

```bash
gpg --locate-keys gregkh@kernel.org
```

Before trusting it, inspect the full fingerprint:

```bash
gpg --fingerprint 647F28654894E3BD457199BE38DBBDC86092693E
```

Confirm that it matches this independently published fingerprint:

```text
647F 2865 4894 E3BD 4571 99BE 38DB BDC8 6092 693E
```

Now decompress and verify the detached signature:

```bash
unxz -k "linux-$KVER.tar.xz"
gpg --verify "linux-$KVER.tar.sign" "linux-$KVER.tar"
```

Continue only when GPG reports `Good signature` and the signing-key fingerprint matches. GPG may also print `[unknown]` or warn that the key is not certified with a trusted signature. That warning concerns your local GPG trust database; it does not mean the cryptographic signature failed. The fingerprint check is what confirms that you have the expected signing key. If GPG says `Can't check signature: No public key`, the key is not available in your keyring; do not bypass verification or import an arbitrary key.

If verification succeeds, extract the archive and remove the temporary uncompressed tar to save disk space:

```bash
tar -xf "linux-$KVER.tar"
rm -f "linux-$KVER.tar"
cd "linux-$KVER"
```

For a future major series, use the matching source directory on kernel.org. If you choose not to perform PGP verification, understand that extracting an unverified source archive does not provide the same authenticity assurance.

### Optional: add the Firelzrd BORE 7.0.0 scheduler patch

The default path remains an unmodified upstream kernel using its upstream EEVDF scheduler. To reproduce the tested `7.3.8-bore` build, apply the **Firelzrd BORE 7.0.0** patch before configuring or compiling the kernel. A Kconfig option alone does not add BORE; the source patch is required.

The patch used in the workstation test is published in the BORE repository:

- [BORE 7.0.0 patch for Linux 7.3-rc2](https://github.com/firelzrd/bore-scheduler/blob/main/patches/stable/0001-linux7.3-rc2-bore-7.0.0.patch)
- [Raw patch file](https://raw.githubusercontent.com/firelzrd/bore-scheduler/main/patches/stable/0001-linux7.3-rc2-bore-7.0.0.patch)

Although the patch filename identifies Linux 7.3-rc2, it was explicitly checked against the final Linux 7.3.8 source tree used in this test. Never assume that it applies to another point release. From the root of the unpacked kernel source tree:

```bash
curl -fL \
  https://raw.githubusercontent.com/firelzrd/bore-scheduler/main/patches/stable/0001-linux7.3-rc2-bore-7.0.0.patch \
  -o bore-7.0.0-linux-7.3.patch

git apply --check bore-7.0.0-linux-7.3.patch
```

Continue only if `git apply --check` exits successfully with no error output. Do not force a patch that fails the check. Apply it:

```bash
git apply bore-7.0.0-linux-7.3.patch
```

The recorded application to Linux 7.3.8 produced whitespace warnings (trailing whitespace / space before tab), but no patch failure; `CONFIG_SCHED_BORE` was subsequently present in `init/Kconfig`. Review any warnings when applying this patch to other source versions.

The patch adds BORE scheduler code to the kernel and introduces `CONFIG_SCHED_BORE`. BORE modifies the upstream fair-scheduler/EEVDF path; it is not a separate scheduler class. In the tested build, `CONFIG_SCHED_BORE=y` and the runtime sysctl `kernel.sched_bore` returned `1`.

If you do **not** want BORE, skip this subsection and build the unmodified upstream kernel.

## 2.3 Reuse the working RHEL kernel configuration

```bash
cp "/boot/config-$(uname -r)" .config
```

The RHEL config can reference Red Hat certificate files that are not present in the upstream source tree. Clear those external paths:

```bash
scripts/config --set-str SYSTEM_TRUSTED_KEYS ""
scripts/config --set-str SYSTEM_REVOCATION_KEYS ""
```

Set a unique local version so this kernel cannot be confused with the distribution kernel. The tested BORE build used `-bore`, producing the exact release `7.3.8-bore`. For an ordinary upstream build, use a suffix such as `-custom`. Keep each variant's release string distinct so its DKMS modules cannot be confused with another build:

```bash
# Choose exactly one:
# Ordinary upstream build:
# scripts/config --set-str LOCALVERSION "-custom"
# Tested BORE build:
scripts/config --set-str LOCALVERSION "-bore"

scripts/config --disable LOCALVERSION_AUTO
```

If you applied the BORE patch, explicitly enable it:

```bash
scripts/config --enable SCHED_BORE
```

Then resolve and synchronize the configuration. The explicit `make syncconfig` also refreshes generated configuration files before checking the release string:

```bash
make olddefconfig
make syncconfig
```

### CPU and scheduler configuration used in the workstation test

The copied RHEL configuration retained the following relevant CPU/scheduler options in the tested build. Verify the actual resolved `.config` rather than assuming every option is available in every kernel point release:

```text
CONFIG_PREEMPT=y
CONFIG_PREEMPT_DYNAMIC=y
CONFIG_SCHED_CORE=y
CONFIG_SCHED_CLASS_EXT=y
CONFIG_SCHED_BORE=y
CONFIG_SCHED_AUTOGROUP=y
CONFIG_HZ_1000=y
CONFIG_HZ=1000
CONFIG_SCHED_HRTICK=y
CONFIG_CPU_FREQ_DEFAULT_GOV_PERFORMANCE=y
CONFIG_X86_INTEL_PSTATE=y
CONFIG_INTEL_IDLE=y
CONFIG_SCHED_SMT=y
CONFIG_SCHED_CLUSTER=y
CONFIG_SCHED_MC=y
```

The Intel hybrid P-core/E-core topology is discovered by the kernel; no separate P-core/E-core scheduler switch was enabled. These are recorded configuration choices, not a claim that each option independently improves performance. The BORE patch also adds its own scheduler configuration; keep the patch's default minimum base slice for the first test.

Check the resolved values:

```bash
grep -E '^(CONFIG_PREEMPT=|CONFIG_PREEMPT_DYNAMIC=|CONFIG_SCHED_CORE=|CONFIG_SCHED_CLASS_EXT=|CONFIG_SCHED_BORE=|CONFIG_HZ=|CONFIG_CPU_FREQ_DEFAULT_GOV_PERFORMANCE=|CONFIG_X86_INTEL_PSTATE=|CONFIG_INTEL_IDLE=|CONFIG_SCHED_SMT=|CONFIG_SCHED_CLUSTER=|CONFIG_SCHED_MC=)' .config
```

### Check EFI SBAT before building

A configuration copied from RHEL may enable EFI SBAT and refer to `kernel.sbat`, even when that file is not present in the upstream kernel source tree. With that combination, the build can fail while creating the compressed x86 kernel (for example, `arch/x86/boot/compressed/vmlinux: Error 2`), and the final RPM message may only report a generic `Bad exit status`.

Check the setting and whether the referenced file exists:

```bash
grep -E '^(CONFIG_EFI_STUB|CONFIG_EFI_SBAT|CONFIG_EFI_SBAT_FILE)' .config
ls -l kernel.sbat
```

If `.config` contains `CONFIG_EFI_SBAT=y` and `CONFIG_EFI_SBAT_FILE="kernel.sbat"`, but `kernel.sbat` is absent, clear the SBAT file setting and resolve the configuration again:

```bash
scripts/config --set-str EFI_SBAT_FILE ""
make olddefconfig
```

Verify the result:

```bash
grep -E '^(CONFIG_EFI_STUB|CONFIG_EFI_SBAT|CONFIG_EFI_SBAT_FILE)' .config
```

For this workaround, `CONFIG_EFI_STUB=y` should remain enabled, `CONFIG_EFI_SBAT=y` should no longer be present, and `CONFIG_EFI_SBAT_FILE=""` should be set. This keeps EFI stub support but omits the kernel's embedded SBAT metadata. It does not disable Secure Boot itself; however, SBAT metadata can be used by Secure Boot revocation policy, so understand that trade-off before using this workaround on a Secure Boot system. Do not apply it blindly if your environment requires SBAT metadata; instead provide a valid SBAT file appropriate to that build.

Review the settings:

```bash
grep -E '^(CONFIG_LOCALVERSION=|CONFIG_LOCALVERSION_AUTO=|CONFIG_SCHED_BORE=|CONFIG_MIN_BASE_SLICE_NS=)' .config
```

For a BORE build, confirm `CONFIG_SCHED_BORE=y`. The patch supplies a default `CONFIG_MIN_BASE_SLICE_NS=2000000`; keep that default for the first test. For a standard upstream build, `CONFIG_SCHED_BORE` should not be enabled.

## 2.4 Build binary RPMs

Determine the exact kernel release **before** building. This is the value used to select the RPMs generated by this build:

```bash
KREL=$(make -s kernelrelease)
printf 'Building kernel release: %s\n' "$KREL"
```

For the recorded BORE build, the expected release is `7.3.8-bore`. An ordinary upstream build should use its own distinct suffix, for example `7.3.8-custom`. Keep the exact value for the RPM selection in section 2.5.

Clear old RPM artifacts from the target architecture directory. This prevents a previous build with the same base kernel version from being mixed into the current transaction:

```bash
RPMDIR="$PWD/rpmbuild/RPMS/x86_64"
mkdir -p "$RPMDIR"
find "$RPMDIR" -maxdepth 1 -type f -name '*.rpm' -delete
```

Build the binary RPMs:

```bash
make -j"$(nproc)" binrpm-pkg
```

Verify that the source tree still reports the same release:

```bash
test "$(make -s kernelrelease)" = "$KREL" || {
    echo "Kernel release changed; stop."
    exit 1
}
```

Binary RPMs are normally placed under `~/rpmbuild/RPMS/x86_64/`. List and inspect the generated packages:

```bash
find "$RPMDIR" -maxdepth 1 -type f -name '*.rpm' -printf '%p\n'
for rpmfile in "$RPMDIR"/*.rpm; do
    rpm -qp --qf '%{NAME} %{VERSION}-%{RELEASE}.%{ARCH}\n' "$rpmfile"
done
```

The package set varies with build options and kernel.org packaging changes. Do not assume every RPM should be installed.

**Do not replace RHEL's userspace `kernel-headers` package** with the upstream `kernel-headers` RPM. The matching `kernel-devel` package is the important build tree for out-of-tree modules.

## 2.5 Install the custom kernel RPMs

The RPM filename encodes the kernel release with hyphens converted to underscores, for example `7.3.4-custom` becomes `7.3.4_custom`. Select packages using the exact `KREL` captured before the build, not only `KVER`:

```bash
shopt -s nullglob
KREL=$(make -s kernelrelease)
RPMDIR="$PWD/rpmbuild/RPMS/x86_64"
RPM_VERSION="${KREL//-/_}"
KERNEL_RPMS=( "$RPMDIR"/kernel-"$RPM_VERSION"-*.rpm )

if ((${#KERNEL_RPMS[@]} == 0)); then
    echo "No runtime RPMs found for $KREL; stop and inspect $RPMDIR."
    exit 1
fi

printf '%s\n' "${KERNEL_RPMS[@]}"
for rpmfile in "${KERNEL_RPMS[@]}"; do
    rpm -qp --qf '%{NAME} %{VERSION}-%{RELEASE}.%{ARCH}\n' "$rpmfile"
done
```

Confirm that the list contains the kernel image/package RPM and any runtime subpackages produced for this exact release. Because the RPM directory was cleaned before the build and the glob includes the exact local release, packages from another kernel variant or an earlier rebuild cannot be mixed into this transaction.

### Prepare the custom kernel-devel tree without replacing RHEL packages

Do **not** install the upstream `kernel-headers` RPM. On this RHEL 10.3 system it declared older `kernel-headers` packages obsolete, which would replace the distribution's userspace headers. Keep the RHEL `kernel-headers`, `kernel-devel`, and `kernel-devel-matched` packages intact.

The upstream `kernel-devel` RPM also could not be installed normally alongside the already installed custom `kernel-devel-7.3.7_custom`: its `/usr/lib/.build-id/*` entries collided with files owned by that package. A direct RPM installation is therefore **not** the tested procedure. Do not use `--replacefiles`, `--allowerasing`, or remove the working 7.3.7/RHEL development packages to force the transaction.

The tested workaround is to extract the custom `kernel-devel` RPM payload without registering that RPM in the package database. This places the matching build tree under `/usr/src/kernels/$KREL`, where DKMS expects it, while avoiding shared build-ID file collisions. Set `KREL` and select exactly one matching development RPM:

```bash
KREL=$(make -s kernelrelease)
RPM_VERSION="${KREL//-/_}"
KERNEL_DEVEL_RPM=( "$RPMDIR"/kernel-devel-"$RPM_VERSION"-*.rpm )

if (("${#KERNEL_DEVEL_RPM[@]}" != 1)); then
    printf 'Expected exactly one kernel-devel RPM for %s; found %s. Stop.\n' "$KREL" "${#KERNEL_DEVEL_RPM[@]}"
    exit 1
fi

printf '%s\n' "${KERNEL_DEVEL_RPM[@]}"
```

Extract the RPM into a temporary directory. The example uses the current project layout under `~/kernel-src`:

```bash
EXTRACT="$HOME/kernel-src/extract-$KREL"
mkdir -p "$EXTRACT"
(
  cd "$EXTRACT"
  rpm2cpio "${KERNEL_DEVEL_RPM[0]}" | cpio -idm
)
```

Copy the prepared development tree into place. Stop if that target already exists; inspect it rather than overwriting another kernel's files:

```bash
test ! -e "/usr/src/kernels/$KREL" || {
    echo "Target kernel-devel tree already exists; inspect it before continuing."
    exit 1
}
sudo cp -a "$EXTRACT/usr/src/kernels/$KREL" /usr/src/kernels/
sudo mkdir -p "/lib/modules/$KREL"
sudo ln -s "/usr/src/kernels/$KREL" "/lib/modules/$KREL/build"
```

Verify the build link and key files:

```bash
ls -ld "/lib/modules/$KREL/build"
test -f "/usr/src/kernels/$KREL/Makefile"
test -f "/usr/src/kernels/$KREL/Module.symvers"
```

This manual extraction is a tested workaround for the observed RHEL package conflicts. The kernel-devel RPM is not registered as installed in RPM's database; DKMS uses the extracted build tree through `/lib/modules/$KREL/build`. Do not assume `rpm -q kernel-devel` will report the custom tree as an installed RPM.

Install the custom kernel runtime RPMs. The tested RHEL 10.3 procedure used RPM directly; the runtime kernel RPM installed successfully and registered a GRUB entry. Its package transaction also triggered an automatic DKMS attempt, which failed initially on the objtool issue documented in [chapter 3, section 3.11](03-nvidia-driver.md#311-nvidia-6207010-dkms-build-objtool-reports-a-naked-return-in-the-rethunk-build-on-linux-738-bore). That DKMS failure did not undo the kernel RPM installation:

```bash
sudo rpm -ivh "${KERNEL_RPMS[@]}"
```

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

If NVIDIA packages were already installed for another kernel, the kernel RPM transaction may have attempted DKMS automatically. If that build failed, inspect the matching `make.log`, apply only the release-specific workaround documented in chapter 3 if applicable, then run `dkms build` and `dkms install` for this exact `KREL` and regenerate its initramfs before rebooting. If NVIDIA is not installed yet, complete the first-boot checks now and continue to chapter 3 afterward. If the machine does not boot correctly, select the retained Red Hat kernel from GRUB. Do not proceed until the custom kernel boots reliably and its matching development tree exists.

**Checkpoint:** the upstream stable kernel is installed as default, boots successfully, and the official RHEL kernel remains available as fallback. Continue to [chapter 3](03-nvidia-driver.md).
