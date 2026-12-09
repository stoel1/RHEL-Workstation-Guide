# 2. Build and install the upstream stable kernel

This chapter builds the latest stable kernel from kernel.org, packages it as RPMs, installs it with DNF, and makes it the default while retaining the Red Hat kernel as fallback.

Do not use a -rc release. Kernel.org distinguishes stable releases from mainline pre-release candidates.

## 2.1 Find the latest stable release

Open [kernel.org](https://www.kernel.org/) and read the version listed as **Stable**. Do not select mainline, linux-next, or a release ending in -rc.

For reference, the latest stable version on 9 December 2026 is 7.3.8. The version changes; update the variable below to the current stable release before running the commands.

    KVER=7.3.8

## 2.2 Download and unpack

The following example is for the 7.x source series:

    cd ~/Downloads
    wget https://cdn.kernel.org/pub/linux/kernel/v7.x/linux-$KVER.tar.xz
    tar -xf linux-$KVER.tar.xz
    cd linux-$KVER

For a future major series, use the matching source directory on kernel.org.

For stronger supply-chain verification, download the matching kernel.org PGP signature and verify the tarball against a trusted kernel maintainer key. A checksum downloaded from the same untrusted mirror is not an independent authenticity check.

## 2.3 Reuse the working RHEL kernel configuration

    cp "/boot/config-$(uname -r)" .config

The RHEL config can reference Red Hat certificate files that are not present in the upstream source tree. Clear those external paths:

    scripts/config --set-str SYSTEM_TRUSTED_KEYS ""
    scripts/config --set-str SYSTEM_REVOCATION_KEYS ""

Set a unique local version so this kernel cannot be confused with the distribution kernel:

    scripts/config --set-str LOCALVERSION "-custom"
    scripts/config --disable LOCALVERSION_AUTO
    make olddefconfig

Review the settings:

    grep '^CONFIG_LOCALVERSION=' .config
    grep '^CONFIG_LOCALVERSION_AUTO=' .config

Expected values are -custom and n. A version-specific suffix such as -custom738 is also suitable.

## 2.4 Build binary RPMs

    make -j"$(nproc)" binrpm-pkg

This can take a while. Binary RPMs are normally placed under:

    ~/rpmbuild/RPMS/x86_64/

List and inspect the generated packages:

    find ~/rpmbuild/RPMS -type f -name '*.rpm' -printf '%p\n'

    for rpmfile in ~/rpmbuild/RPMS/x86_64/*.rpm; do
        rpm -qp --qf '%{NAME} %{VERSION}-%{RELEASE}.%{ARCH}\n' "$rpmfile"
    done

The package set varies with build options and kernel.org packaging changes. Do not assume every RPM should be installed.

**Do not replace RHEL's userspace kernel-headers package** with the upstream kernel-headers RPM. The matching kernel-devel package is the important build tree for out-of-tree modules.

## 2.5 Install the custom kernel RPMs

Do not copy a guessed wildcard such as `kernel-7.3.8-*.rpm`: the RPM filename includes the local version suffix, for example `kernel-7.3.4_custom-2.el10.x86_64.rpm`. Build the install list from the actual output:

    RPMDIR="$HOME/rpmbuild/RPMS/x86_64"
    KERNEL_RPMS=( "$RPMDIR"/kernel-"$KVER"*.rpm )
    KERNEL_DEVEL_RPM=( "$RPMDIR"/kernel-devel-"$KVER"*.rpm )

Inspect the selected files before installing:

    printf '%s\\n' "${KERNEL_RPMS[@]}"
    printf '%s\\n' "${KERNEL_DEVEL_RPM[@]}"

Make sure the arrays contain the intended kernel image/package RPMs and exactly one matching `kernel-devel` RPM. If a glob did not match, Bash may leave the literal pattern in the array; stop and correct the paths rather than running DNF.

Install the matching kernel RPMs and development package together:

    sudo dnf install "${KERNEL_RPMS[@]}" "${KERNEL_DEVEL_RPM[@]}"

If your build generated additional kernel runtime subpackages, include the matching same-release RPMs too. Do not install the upstream `kernel-headers` RPM over the RHEL userspace `kernel-headers` package.

If DNF reports a kernel-devel-matched conflict, do not remove RHEL kernel packages blindly. The custom kernel's development tree is versioned independently and should coexist with RHEL kernel development packages. Inspect the exact transaction before proceeding.

Verify installed packages and boot files:

    rpm -qa | sort | grep -E '^kernel(|-core|-modules|-devel)'
    ls -lh /boot/vmlinuz-* /boot/initramfs-*.img

## 2.6 Set the custom kernel as default

Find the exact installed image path:

    sudo grubby --info=ALL

Set the custom kernel image as default, substituting the exact path returned above:

    sudo grubby --set-default /boot/vmlinuz-<custom-kernel-release>
    sudo grubby --default-kernel

Do not delete the Red Hat kernel. Keep it available in the GRUB menu as the recovery option.

If the custom kernel's initramfs is missing, generate it using the exact kernel release string:

    sudo dracut --force /boot/initramfs-<custom-kernel-release>.img <custom-kernel-release>

Only run this when the matching initramfs is absent or needs rebuilding.

## 2.7 Reboot and verify before installing NVIDIA

    sudo reboot

After login:

    uname -r
    uname -a

Confirm that the matching development tree exists:

    KREL=$(uname -r)
    test -e "/usr/src/kernels/$KREL/Makefile" && echo "Matching kernel-devel found"

Check GRUB:

    sudo grubby --default-kernel
    sudo grubby --info=ALL

If the machine does not boot correctly, select the retained Red Hat kernel from GRUB. Do not proceed to NVIDIA until the custom kernel boots reliably and its matching kernel-devel directory exists.

**Checkpoint:** the upstream stable kernel is installed as default, boots successfully, and the official RHEL kernel remains available as fallback. Continue to [chapter 3](03-nvidia-driver.md).
