# 3. Install and verify the NVIDIA driver

Install NVIDIA only after the upstream kernel is running and its matching kernel-devel package is installed.

The reference GPU is an NVIDIA GeForce RTX 5070 (Blackwell). Blackwell requires NVIDIA's **open kernel modules**. RHEL's precompiled kmod stream targets supported Red Hat kernels; it is not the correct choice for an independently built upstream kernel. Use the DKMS open-module package so the module can be built for the custom kernel.

Official reference: [NVIDIA Driver Installation Guide — RHEL](https://docs.nvidia.com/datacenter/tesla/driver-installation-guide/latest/red-hat-enterprise-linux.html).

## 3.1 Confirm custom-kernel prerequisites

    uname -r
    test -e "/usr/src/kernels/$(uname -r)/Makefile" && echo "kernel-devel is present"
    gcc --version

If the matching kernel-devel directory is missing, return to chapter 2. Do not use RHEL's kernel-devel-matched package as a substitute for the custom kernel's own build tree.

## 3.2 Enable repositories required by NVIDIA

NVIDIA's RHEL 10 instructions require BaseOS, AppStream, CodeReady Builder and EPEL for the DKMS dependency path.

    sudo subscription-manager repos \
      --enable=rhel-10-for-x86_64-baseos-rpms \
      --enable=rhel-10-for-x86_64-appstream-rpms \
      --enable=codeready-builder-for-rhel-10-x86_64-rpms

Install EPEL 10 using the official Fedora Project release package:

    sudo dnf install https://dl.fedoraproject.org/pub/epel/epel-release-latest-10.noarch.rpm -y

Refresh metadata:

    sudo dnf clean expire-cache
    sudo dnf makecache

Do not add Fedora repositories. EPEL is a separate add-on repository for Enterprise Linux.

## 3.3 Add NVIDIA's official RHEL 10 x86_64 repository

Use the x86_64 repository, not sbsa (which is for aarch64):

    sudo dnf config-manager --add-repo \
      https://developer.download.nvidia.com/compute/cuda/repos/rhel10/x86_64/cuda-rhel10.repo
    sudo dnf clean expire-cache
    sudo dnf makecache

The repository provides NVIDIA driver packages as well as CUDA packages. This guide installs the driver only; it does not install the CUDA toolkit.

## 3.4 Install open DKMS driver packages

Install the desktop driver and open DKMS kernel-module package:

    sudo dnf install nvidia-driver kmod-nvidia-open-dkms -y

This is NVIDIA's documented RHEL 10 desktop installation package combination for open kernel modules. The DKMS package matters because the active kernel is a custom upstream build.

Review the DNF transaction before confirming it. If DNF proposes removing the custom kernel, removing the RHEL kernel, or replacing core kernel packages, answer no and investigate. Do not mix multiple NVIDIA installation methods.

## 3.5 Build and load the NVIDIA module

Check DKMS status:

    sudo dkms status

If the module has not been built for the running kernel, inspect the DKMS output and build log before retrying. The target kernel must match uname -r exactly and its build tree must exist under /usr/src/kernels/.

After a successful module build, rebuild initramfs and reboot:

    sudo dracut --force
    sudo reboot

## 3.6 Verify the driver

After reboot:

    uname -r
    nvidia-smi

Additional checks:

    lsmod | grep -E '^nvidia'
    modinfo nvidia | grep -E '^(version|license|filename):'
    lspci -k -d 10de:

Confirm that:

- uname -r still reports the custom upstream kernel.
- nvidia-smi detects the RTX 5070 and reports a driver version.
- lspci -k shows the NVIDIA device using nvidia as its kernel driver.
- NVIDIA modules are loaded.

If the driver works only after booting the RHEL kernel, the custom-kernel DKMS build is not complete. Return to the troubleshooting chapter.

## Completion

The guide is complete when the custom upstream stable kernel is the default, the RHEL kernel remains available as fallback, and nvidia-smi works while booted into the custom kernel.

No Steam, gaming, GNOME customization, monitoring or other post-driver configuration is included.
