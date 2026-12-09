# 3. Install and build the NVIDIA open driver

**Do not treat this as a normal plug-and-play NVIDIA installation.** This chapter is specifically for the upstream custom kernel built in chapter 2. On this system, NVIDIA DKMS required a matching custom kernel development tree, extra build dependencies, a kernel-version compatibility patch, module signing, and a separate check for Nouveau claiming the GPU.

The known-good reference combination from the project testing was NVIDIA **615.71.10** with Linux **7.3.0-custom** and an RTX 5070. Driver and kernel releases change; do not blindly apply an old patch to a newer NVIDIA source tree. First check whether the current driver already contains the compatibility change.

## 3.1 Confirm the custom kernel development tree

Boot the custom kernel and check:

    uname -r
    test -e "/usr/src/kernels/$(uname -r)/Makefile" && echo "matching kernel-devel is present"
    gcc --version
    g++ --version
    make --version

The custom kernel's kernel-devel package must match `uname -r` exactly. Do not substitute RHEL's `kernel-devel-matched` package for the custom upstream build tree.

If you built the optional BORE variant or another custom configuration from [chapter 2's optional build customizations](02-upstream-kernel.md#optional-build-customizations), its kernel release may have a separate suffix (for example `-custom-bore`). DKMS must build NVIDIA modules for that exact release. Do not reuse a DKMS result from another kernel variant; each distinct kernel release needs its own module build.

### NVIDIA DNF plugin and kernel-devel are separate issues

During earlier RHEL 10 testing, the NVIDIA DNF plugin filtered kernel development packages because no precompiled NVIDIA module existed for the target kernel. This is separate from the `kernel-devel-matched` dependency conflict described in chapter 2.

The custom upstream `kernel-devel` RPM is installed in chapter 2 using the narrowly scoped RPM workaround documented there. Do not try to solve the `kernel-devel-matched` version conflict by disabling the NVIDIA plugin; disabling a DNF plugin does not remove RPM dependency constraints.

If DNF filters the official RHEL kernel development packages, inspect the plugin report and transaction first. The plugin can be disabled for a specific DNF transaction when installing the official RHEL kernel development packages, but do not use that as a substitute for the custom-kernel procedure in chapter 2.

## 3.2 Install DKMS build dependencies

Enable the RHEL 10 repositories used by the build:

    sudo subscription-manager repos \
      --enable=rhel-10-for-x86_64-baseos-rpms \
      --enable=rhel-10-for-x86_64-appstream-rpms \
      --enable=codeready-builder-for-rhel-10-x86_64-rpms

Install EPEL 10:

    sudo dnf install https://dl.fedoraproject.org/pub/epel/epel-release-latest-10.noarch.rpm -y

Install DKMS and the C++ compiler:

    sudo dnf install -y dkms gcc-c++

The NVIDIA 610.57.04 DKMS package required DKMS >= 3.1.8, gcc-c++, and an exactly matching `nvidia-kmod-common` package version. EPEL 10 supplied DKMS 3.4.3 in the earlier RHEL 10.2 setup.

Verify the installed packages:

    rpm -q dkms gcc gcc-c++ kernel-devel
    dkms --version

Do not proceed if DKMS or the matching kernel development tree is missing.

## 3.3 Configure NVIDIA's official repository

Install the DNF repository-management plugin if the config-manager command is unavailable:

    sudo dnf install -y dnf-plugins-core

Add NVIDIA's official RHEL 10 x86_64 CUDA repository:

    sudo dnf config-manager --add-repo \
      https://developer.download.nvidia.com/compute/cuda/repos/rhel10/x86_64/cuda-rhel10.repo
    sudo dnf clean expire-cache
    sudo dnf makecache

This is the x86_64 repository, not the aarch64 `sbsa` repository. Do not mix it with unrelated NVIDIA driver repositories or the NVIDIA .run installer.

## 3.4 Install the open DKMS driver packages

For a RHEL 10 desktop installation, NVIDIA's current documented DKMS package command uses the package names without embedding the driver version in the name:

    sudo dnf install nvidia-driver kmod-nvidia-open-dkms

This selects the versions currently offered by the enabled NVIDIA repository. Before confirming the transaction, inspect the proposed package versions and verify that `nvidia-driver`, `kmod-nvidia-open-dkms`, and `nvidia-kmod-common` resolve to a mutually compatible, matching NVIDIA release. If you need to pin a historical release such as 615.71.10, first inspect the exact available NEVRAs with `dnf repoquery --show-duplicates`; do not assume that appending a version to the package name is a valid package specification.

The known-good historical driver version used in the project tests was 615.71.10. The exact DNF install command for that historical transaction was not preserved, so the generic package-name command above follows NVIDIA's documented RHEL 10 syntax rather than claiming that a version-suffixed command was tested.

Do not use the precompiled `kmod-nvidia-open` package for the custom upstream kernel: those precompiled modules are built for specific distribution kernels. The DKMS package is needed to compile against the custom kernel.

After installation, identify the actual DKMS module version:

    dkms status
    rpm -qa | grep -E 'nvidia|dkms' | sort

Use the exact version reported by DKMS in the remaining commands. The examples below use 615.71.10.

The RPM installation may trigger DKMS autoinstall attempts for every kernel currently installed, including the retained RHEL kernel. A failure for one kernel does not by itself prove that the build for your running custom kernel failed. Check the DKMS status and build log for each kernel release separately, and do not confuse a failed stock-kernel build with a successful custom-kernel build.

## 3.5 Apply the Linux 7.3 DMEM API compatibility patch when needed

A real compatibility issue was encountered with NVIDIA 615.71.10 on Linux 7.3.0. The kernel changed the `dmem_cgroup_register_region()` API. NVIDIA's source still used the older call:

    dmem_cgroup_register_region(size, name)

The Linux 7.3 interface expects a pointer to `struct dmem_cgroup_init`. In the tested 615.71.10 source tree, the affected file was:

    /var/lib/dkms/nvidia/615.71.10/source/kernel-open/nvidia/os-interface.c

First inspect the source. If the driver release already contains a version-aware Linux 7.3 implementation, **do not apply this patch again**.

Back up the source file:

    sudo cp /var/lib/dkms/nvidia/615.71.10/source/kernel-open/nvidia/os-interface.c \
      /var/lib/dkms/nvidia/615.71.10/source/kernel-open/nvidia/os-interface.c.orig

In the `os_dmem_cgroup_register_region()` implementation, make the call conditional on the kernel version:

    #if LINUX_VERSION_CODE >= KERNEL_VERSION(7, 3, 0)
        region = dmem_cgroup_register_region(
            &(struct dmem_cgroup_init){ .size = size }, name);
    #else
        region = dmem_cgroup_register_region(size, name);
    #endif

Keep the surrounding function's existing variable names and return/error handling; the snippet above replaces the old API call, it is not a replacement for the entire function.

The earlier attempted declaration using a local `struct dmem_cgroup_init init` produced an incomplete-type error. The tested form uses a compound literal, as shown above.

This patch is specific to the affected NVIDIA source/kernel API combination. Check newer NVIDIA driver source before applying it, and do not assume the same patch is appropriate for every future kernel release.

## 3.6 Build and install the DKMS module

Run the build explicitly for the running custom kernel. Use the exact module version shown by `dkms status`:

    sudo dkms build nvidia/615.71.10 -k "$(uname -r)" --force

If the build succeeds:

    sudo dkms install nvidia/615.71.10 -k "$(uname -r)" --force
    sudo depmod -a "$(uname -r)"

The known-good Linux 7.3.0 test completed both commands successfully. DKMS built the five NVIDIA modules:

- `nvidia.ko`
- `nvidia-modeset.ko`
- `nvidia-drm.ko`
- `nvidia-uvm.ko`
- `nvidia-peermem.ko`

If the build fails, stop and inspect the first compiler error in the DKMS `make.log`. Do not continue to module loading after a failed build.

    sudo find /var/lib/dkms -name make.log -print

### Objtool / MITIGATION_RETHUNK failure

An earlier NVIDIA 615.71.09 build on kernel 7.2.9-custom failed with:

    objtool: ... 'naked' return found in MITIGATION_RETHUNK build

The kernel configuration included `CONFIG_MITIGATION_RETHUNK=y` and `CONFIG_OBJTOOL=y`. Attempts to work around this by changing kernel configuration or adding per-object objtool flags did not provide a reliable fix. The later known-good combination used NVIDIA 615.71.10. Do not copy speculative objtool edits into a new driver build; if this error returns, record the exact kernel release, driver version and DKMS build log before choosing a compatibility fix.

## 3.7 Module signing and Secure Boot

In the tested 7.3.0-custom setup, DKMS signed all five modules using:

- Private key: `/var/lib/dkms/mok.key`
- Certificate: `/var/lib/dkms/mok.pub`
- Sign tool: `/lib/modules/7.3.0-custom/build/scripts/sign-file`

Check whether DKMS has a signing key configured and whether the certificate is enrolled:

    mokutil --sb-state
    sudo mokutil --list-enrolled

When Secure Boot is enabled, the kernel must trust the key used to sign the NVIDIA modules. If the key is not enrolled, enroll the public certificate using the MOK procedure and complete enrollment at the firmware boot screen. Do not assume that a DKMS build succeeding means the kernel will accept the module.

Check module metadata:

    modinfo nvidia | grep -E '^(filename|version|vermagic|signer):'

The vermagic must match the running custom kernel release.

## 3.8 Check whether Nouveau already owns the GPU

A successful DKMS build does not guarantee that the NVIDIA driver can claim the GPU. During earlier testing, `modprobe nvidia` failed with `No such device` because the RTX 5070 was already bound to Nouveau.

Inspect the GPU binding:

    lspci -k -d 10de:
    lsmod | grep -E '^(nouveau|nvidia)'

If the GPU is bound to Nouveau, follow the NVIDIA package's documented Nouveau-conflict procedure for the installed driver release, rebuild initramfs, and reboot. Do not add duplicate or conflicting blacklist files blindly. After reboot, verify that `Kernel driver in use` is `nvidia`, not `nouveau`.

## 3.9 Verify the complete working setup

Run these checks while booted into the custom kernel:

    uname -r
    dkms status
    modinfo nvidia | grep -E '^(filename|version|vermagic|signer):'
    lsmod | grep '^nvidia'
    lspci -k -d 10de:
    nvidia-smi

The known-good reference result was:

- Kernel: `7.3.0-custom`
- NVIDIA driver / KMD: `615.71.10`
- GPU: GeForce RTX 5070
- Module path: `/lib/modules/7.3.0-custom/extra/nvidia.ko`
- Module vermagic: `7.3.0-custom SMP preempt mod_unload modversions`

The guide is complete only when `nvidia-smi` detects the RTX 5070 while the machine is running the custom upstream kernel. A DKMS status of `installed` by itself is not sufficient.

No Steam, gaming, GNOME customization, monitoring or other post-driver configuration is included.
