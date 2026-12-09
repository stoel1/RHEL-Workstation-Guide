# 3. Install and build the NVIDIA open driver

**Do not treat this as a normal plug-and-play NVIDIA installation.** This chapter is specifically for the upstream custom kernel built in chapter 2. On this system, NVIDIA DKMS required a matching custom kernel development tree, extra build dependencies, a kernel-version compatibility patch, module signing, and a separate check for Nouveau claiming the GPU.

The older reference results below are historical records whose exact test dates were not retained. The `7.3.8-bore` result is a direct workstation validation performed on 9 December 2026. None of these results is a general compatibility guarantee. Driver and kernel releases change; do not blindly apply an old patch to a newer NVIDIA source tree. First check whether the current driver already contains the compatibility change.

| Kernel | NVIDIA version | Result | Notes |
|---|---:|---|---|
| `7.3.8-bore` | `620.70.10` | **Tested working (9 Dec 2026)** | BORE 7.0.0; RTX 5070; DKMS build/install succeeded; booted successfully; `nvidia-smi` detected the GPU with display active; `kernel.sched_bore=1`. |
| `7.3.7-custom` | `620.70.10` | **Tested working** | RTX 5070; DKMS modules built/installed and `nvidia-smi` succeeded after boot. |
| `7.3.0-custom` | `615.71.10` | **Tested working** | RTX 5070; DKMS installed and `nvidia-smi` succeeded. |
| `7.3.1-custom` | `615.71.10` | **Reported working** | `nvidia-smi` succeeded after boot. |
| `7.2.11-custom` | `615.71.10` | **DKMS build tested** | Successful custom-kernel module build/install was recorded. |
| `7.2.9-custom` | `615.71.09` | **Failed** | Objtool / `MITIGATION_RETHUNK` error. |
| `6.12.0-264.9.1.el10_3` (RHEL) | `615.71.10` | **Failed DKMS autoinstall** | Incomplete `struct cxl_dev_state` type; this does not establish failure on the upstream kernel. |

NVIDIA `610.57.04` was also encountered during dependency and DKMS testing, but no complete end-to-end working result is recorded here.

## 3.1 Confirm the custom kernel development tree

Boot the custom kernel and check:

```bash
uname -r
test -e "/usr/src/kernels/$(uname -r)/Makefile" && echo "matching kernel-devel is present"
gcc --version
g++ --version
make --version
```

The custom kernel's development tree must match `uname -r` exactly. On the tested RHEL 10.3 setup, the custom tree was extracted from the upstream kernel-devel RPM into `/usr/src/kernels/$KREL` and linked from `/lib/modules/$KREL/build`; it was not registered as an installed RPM. Do not substitute RHEL's `kernel-devel-matched` package for the custom upstream build tree.

If you built the optional BORE variant or another custom configuration from [chapter 2's optional build customizations](02-upstream-kernel.md#optional-build-customizations), its kernel release may have a separate suffix (for example `-bore`). DKMS must build NVIDIA modules for that exact release. Do not reuse a DKMS result from another kernel variant; each distinct kernel release needs its own module build.

### NVIDIA DNF plugin and kernel-devel are separate issues

During earlier RHEL 10 testing, the NVIDIA DNF plugin filtered kernel development packages because no precompiled NVIDIA module existed for the target kernel. This is separate from the `kernel-devel-matched` dependency conflict described in chapter 2.

The custom upstream `kernel-devel` RPM is installed in chapter 2 using the narrowly scoped RPM workaround documented there. Do not try to solve the `kernel-devel-matched` version conflict by disabling the NVIDIA plugin; disabling a DNF plugin does not remove RPM dependency constraints.

If DNF filters the official RHEL kernel development packages, inspect the plugin report and transaction first. The plugin can be disabled for a specific DNF transaction when installing the official RHEL kernel development packages, but do not use that as a substitute for the custom-kernel procedure in chapter 2.

## 3.2 Install DKMS build dependencies

Enable the RHEL 10 repositories used by the build:

```bash
sudo subscription-manager repos \
  --enable=rhel-10-for-x86_64-baseos-rpms \
  --enable=rhel-10-for-x86_64-appstream-rpms \
  --enable=codeready-builder-for-rhel-10-x86_64-rpms
```

Install EPEL 10:

```bash
sudo dnf install https://dl.fedoraproject.org/pub/epel/epel-release-latest-10.noarch.rpm -y
```

Install DKMS and the C++ compiler:

```bash
sudo dnf install -y dkms gcc-c++
```

During an earlier RHEL 10.2 package test, NVIDIA 610.57.04 required DKMS >= 3.1.8, `gcc-c++`, and an exactly matching `nvidia-kmod-common` package version. EPEL 10 supplied DKMS 3.4.3 in that environment; this is a dependency observation, not an end-to-end compatibility result.

Verify the installed packages:

```bash
rpm -q dkms gcc gcc-c++ kernel-devel
dkms --version
```

Do not proceed if DKMS or the matching kernel development tree is missing.

## 3.3 Configure NVIDIA's official repository

Install the DNF repository-management plugin if the config-manager command is unavailable:

```bash
sudo dnf install -y dnf-plugins-core
```

Add NVIDIA's official RHEL 10 x86_64 CUDA repository:

```bash
sudo dnf config-manager --add-repo \
  https://developer.download.nvidia.com/compute/cuda/repos/rhel10/x86_64/cuda-rhel10.repo
sudo dnf clean expire-cache
sudo dnf makecache
```

This is the x86_64 repository, not the aarch64 `sbsa` repository. Do not mix it with unrelated NVIDIA driver repositories or the NVIDIA .run installer.

## 3.4 Install the open DKMS driver packages

For a RHEL 10 desktop installation, NVIDIA's current documented DKMS package command uses the package names without embedding the driver version in the name:

```bash
sudo dnf install nvidia-driver kmod-nvidia-open-dkms
```

This selects the versions currently offered by the enabled NVIDIA repository. Before confirming the transaction, inspect the proposed package versions and verify that `nvidia-driver`, `kmod-nvidia-open-dkms`, and `nvidia-kmod-common` resolve to a mutually compatible, matching NVIDIA release. If you need to pin a historical release such as 615.71.10, first inspect the exact available NEVRAs with `dnf repoquery --show-duplicates`; do not assume that appending a version to the package name is a valid package specification.

The historical end-to-end working driver version was 615.71.10. The exact DNF install command for that historical transaction was not retained, so the generic package-name command above follows NVIDIA's documented RHEL 10 syntax rather than claiming that a version-suffixed command was tested.

Do not use the precompiled `kmod-nvidia-open` package for the custom upstream kernel: those precompiled modules are built for specific distribution kernels. The DKMS package is needed to compile against the custom kernel.

After installation, identify the actual DKMS module version:

```bash
dkms status
rpm -qa | grep -E 'nvidia|dkms' | sort
```

Set `NVVER` to the exact NVIDIA module version shown by `dkms status`; do not infer it from the RPM package name:

```bash
read -r -p "Enter the NVIDIA version shown by dkms status: " NVVER
if [[ -z "$NVVER" ]]; then
    echo "NVVER is empty; stop."
    exit 1
fi
export NVVER
printf 'Using NVIDIA DKMS version: %s\n' "$NVVER"
```

The RPM installation may trigger DKMS autoinstall attempts for every kernel currently installed, including the retained RHEL kernel. A failure for one kernel does not by itself prove that the build for your running custom kernel failed. Check the DKMS status and build log for each kernel release separately, and do not confuse a failed stock-kernel build with a successful custom-kernel build.

## 3.5 Apply the Linux 7.3 DMEM API compatibility patch when needed

A historical compatibility issue was observed with NVIDIA `615.71.10` on Linux `7.3.0`: the kernel changed the `dmem_cgroup_register_region()` API. The old NVIDIA source used `dmem_cgroup_register_region(size, name)`, while the Linux 7.3 interface expects a pointer to `struct dmem_cgroup_init`.

This is a **version-specific workaround**, not a general NVIDIA patch. Do not apply it unless the DKMS build fails on this exact API and inspection confirms that the installed NVIDIA source still uses the old call. Newer driver releases may already contain the required compatibility code.

Resolve the DKMS source path using the version selected in section 3.4. The path under `/var/lib/dkms` is commonly a symlink into `/usr/src`:

```bash
SOURCE_DIR=$(readlink -f "/var/lib/dkms/nvidia/$NVVER/source")
SOURCE_FILE="$SOURCE_DIR/kernel-open/nvidia/os-interface.c"
test -f "$SOURCE_FILE" || { echo "Source file not found: $SOURCE_FILE"; exit 1; }
grep -n -A12 -B8 'dmem_cgroup_register_region' "$SOURCE_FILE"
```

If the source already contains a version-aware implementation, stop; no patch is needed. If the exact old call is present, generate a unified patch against the actual installed source. The generator aborts unless it finds exactly one occurrence:

```bash
cd "$SOURCE_DIR"
python3 - <<'PY'
from pathlib import Path
import difflib

path = Path("kernel-open/nvidia/os-interface.c")
old = path.read_text()
needle = "region = dmem_cgroup_register_region(size, name);"
replacement = """#if LINUX_VERSION_CODE >= KERNEL_VERSION(7, 3, 0)
        region = dmem_cgroup_register_region(
            &(struct dmem_cgroup_init){ .size = size }, name);
#else
        region = dmem_cgroup_register_region(size, name);
#endif"""
if old.count(needle) != 1:
    raise SystemExit(
        f"Expected exactly one old API call; found {old.count(needle)}. "
        "Do not patch this source."
    )

new = old.replace(needle, replacement, 1)
diff = difflib.unified_diff(
    old.splitlines(True),
    new.splitlines(True),
    fromfile=str(path),
    tofile=str(path),
    n=5,
)
patch = "".join(diff)
if not patch:
    raise SystemExit("No patch generated")

Path("dmem-linux-7.3.patch").write_text(patch)
print(patch)
PY
```

Review and dry-run the generated patch before applying it:

```bash
cat dmem-linux-7.3.patch
patch --dry-run -p0 < dmem-linux-7.3.patch
patch -p0 < dmem-linux-7.3.patch
```

If the source does not match exactly or the dry-run fails, stop. Do not force the patch or modify the context by guesswork. Keep the generated `dmem-linux-7.3.patch` together with the exact NVIDIA version and kernel release for which it was created. A driver update can replace the DKMS source tree and remove the change; repeat the inspection after every driver update.

## 3.6 Build and install the DKMS module

Run the build explicitly for the running custom kernel. Use the exact module version shown by `dkms status`:

```bash
sudo dkms build "nvidia/$NVVER" -k "$(uname -r)" --force
```

If the build succeeds:

```bash
sudo dkms install "nvidia/$NVVER" -k "$(uname -r)" --force
sudo depmod -a "$(uname -r)"
```

Historical validation of `7.3.0-custom` with NVIDIA `615.71.10` recorded successful DKMS build and installation. DKMS built the five NVIDIA modules:

- `nvidia.ko`
- `nvidia-modeset.ko`
- `nvidia-drm.ko`
- `nvidia-uvm.ko`
- `nvidia-peermem.ko`

If the build fails, stop and inspect the first compiler error in the DKMS `make.log`. Do not continue to module loading after a failed build.

```bash
sudo find /var/lib/dkms -name make.log -print
```

### Objtool / MITIGATION_RETHUNK failure

An earlier NVIDIA 615.71.09 build on kernel 7.2.9-custom failed with:

```bash
objtool: ... 'naked' return found in MITIGATION_RETHUNK build
```

The kernel configuration included `CONFIG_MITIGATION_RETHUNK=y` and `CONFIG_OBJTOOL=y`. Attempts to work around this by changing kernel configuration or adding per-object objtool flags did not provide a reliable fix. The later known-good combination used NVIDIA 615.71.10. Do not copy speculative objtool edits into a new driver build; if this error returns, record the exact kernel release, driver version and DKMS build log before choosing a compatibility fix.

## 3.7 Module-signature diagnostics (Secure Boot out of scope)

**Secure Boot is outside the scope of this guide.** The documented procedure assumes Secure Boot is disabled in UEFI as described in [chapter 1](01-clean-install.md#12-secure-boot-decision). The following details are historical diagnostics only; they are not a complete Secure Boot setup.

In the historical `7.3.0-custom` / `615.71.10` setup, DKMS signed all five modules using:

- Private key: `/var/lib/dkms/mok.key`
- Certificate: `/var/lib/dkms/mok.pub`
- Sign tool: `/lib/modules/7.3.0-custom/build/scripts/sign-file`

Check whether DKMS has a signing key configured and whether the certificate is enrolled:

```bash
mokutil --sb-state
sudo mokutil --list-enrolled
```

When Secure Boot is enabled, the kernel must trust the key used to sign the NVIDIA modules, and the custom kernel image itself must also be signed and trusted. Merely running `mokutil --import /var/lib/dkms/mok.pub` is not a complete solution. Do not enable Secure Boot with this guide's unsigned custom-kernel path. For a complete implementation, follow the linked RHEL 10 documentation for generating keys, signing the x86_64 kernel with `pesign`, signing modules with `sign-file`, and enrolling the public key.

Check module metadata:

```bash
modinfo nvidia | grep -E '^(filename|version|vermagic|signer):'
```

The vermagic must match the running custom kernel release.

## 3.8 Check whether Nouveau already owns the GPU

A successful DKMS build does not guarantee that the NVIDIA driver can claim the GPU. During earlier testing, `modprobe nvidia` failed with `No such device` because the RTX 5070 was already bound to Nouveau.

Inspect the GPU binding:

```bash
lspci -k -d 10de:
lsmod | grep -E '^(nouveau|nvidia)'
```

If the GPU is bound to Nouveau, add the blacklist arguments **only to the custom kernel's GRUB entry**, leaving the RHEL fallback entry unchanged. First identify the exact custom kernel image:

```bash
KREL=$(uname -r)
KERNEL_IMAGE="/boot/vmlinuz-$KREL"
test -e "$KERNEL_IMAGE" || { echo "Kernel image not found: $KERNEL_IMAGE"; exit 1; }
```

Add the initramfs and module-loader blacklist arguments to that entry and rebuild its initramfs:

```bash
sudo grubby --update-kernel="$KERNEL_IMAGE" \
  --args="rd.driver.blacklist=nouveau modprobe.blacklist=nouveau"
sudo dracut --force "/boot/initramfs-$KREL.img" "$KREL"
sudo grubby --info="$KERNEL_IMAGE"
```

After the DKMS installation, reboot into the custom kernel before running the final checks in section 3.9, even if Nouveau was not loaded. This gives the newly installed NVIDIA modules a clean opportunity to load. If Nouveau was bound to the GPU, first apply the per-kernel blacklist above and rebuild the initramfs; if Nouveau was not loaded, do not add blacklist arguments unnecessarily.

Reboot into the custom kernel and verify the binding:

```bash
lsmod | grep nouveau || true
lspci -k -d 10de:
```

The expected binding is `Kernel driver in use: nvidia`. If Nouveau still loads, stop and inspect the generated initramfs and kernel command line rather than adding duplicate global blacklist files. NVIDIA's [Linux driver README, Nouveau section](https://download.nvidia.com/XFree86/Linux-x86_64/396.24/README/commonproblems.html) explains that Nouveau must be prevented from loading and that an initramfs containing Nouveau may need to be rebuilt. The `rd.driver.blacklist` syntax is documented in the [dracut usage guide](https://github.com/dracut-ng/dracut/blob/main/man/dracut.usage.adoc). This per-entry method preserves the RHEL fallback's original boot arguments.

## 3.9 Verify the complete working setup

Run these checks while booted into the custom kernel:

```bash
uname -r
dkms status
modinfo nvidia | grep -E '^(filename|version|vermagic|signer):'
lsmod | grep '^nvidia'
lspci -k -d 10de:
nvidia-smi
```

The latest end-to-end reference result (9 December 2026) was:

- Kernel: `7.3.8-bore`
- BORE: `CONFIG_SCHED_BORE=y`; runtime `kernel.sched_bore=1`
- NVIDIA driver / KMD: `620.70.10`
- GPU: GeForce RTX 5070 (Blackwell)
- Display: active; GNOME Shell and Xwayland appeared in `nvidia-smi`
- DKMS: all five open modules built, signed and installed (`nvidia`, `nvidia-modeset`, `nvidia-drm`, `nvidia-uvm`, `nvidia-peermem`)
- The machine rebooted successfully into this exact kernel/driver combination.

Earlier validated reference results include Linux `7.3.0-custom` with NVIDIA `615.71.10`.

The guide is complete only when `nvidia-smi` detects the RTX 5070 while the machine is running the custom upstream kernel. A DKMS status of `installed` by itself is not sufficient.

No Steam, gaming, GNOME customization, monitoring or other post-driver configuration is included.


## 3.10 NVIDIA 620.70.10 DKMS build: objtool reports `missing int3 after ret` on Linux 7.3.7

During testing on RHEL 10.3, the NVIDIA open DKMS module `620.70.10` failed to build for the custom kernel `7.3.7-custom`. The build log at:

```text
/var/lib/dkms/nvidia/620.70.10/build/make.log
```

contained repeated objtool errors similar to:

```text
nvidia.o: error: objtool: ...: missing int3 after ret
```

The kernel configuration included:

```text
CONFIG_X86_KERNEL_IBT=y
CONFIG_CALL_PADDING=y
CONFIG_MITIGATION_RETHUNK=y
CONFIG_MITIGATION_SLS=y
CONFIG_OBJTOOL=y
CONFIG_OBJTOOL_WERROR=y
CONFIG_FUNCTION_PADDING_BYTES=16
CONFIG_MITIGATION_CALL_DEPTH_TRACKING=y
```

The installed kernel-devel tree was present and matched the target release:

- `/usr/src/kernels/7.3.7-custom`
- `/lib/modules/7.3.7-custom/build` pointed to that tree.
- The kernel-devel RPM was `kernel-devel-7.3.7_custom-3.el10.x86_64`.

DKMS itself was `3.4.4`, and the NVIDIA driver source was `620.70.10`. The build for the currently running RHEL kernel had succeeded; only the custom-kernel build was failing.

### Workaround tested

In this kernel's `scripts/Makefile.lib`, the `--sls` objtool argument was being added even for external modules (`KBUILD_EXTMOD`). The workaround was to move that one argument into the existing `ifndef KBUILD_EXTMOD` block, so objtool does not perform its SLS validation pass on external modules.

**This is a targeted workaround, not a general kernel fix.** It does not disable SLS for the kernel itself, but it does mean objtool's SLS validation is skipped for external modules built against this modified kernel-devel tree. Do not describe the resulting NVIDIA module as having passed objtool's SLS validation. The NVIDIA build completing successfully does not independently prove that the module's machine code has equivalent SLS protection.

Before editing, make a backup and ensure the expected lines each occur exactly once:

```bash
sudo python3 - <<'PY'
from pathlib import Path
import shutil

p = Path("/usr/src/kernels/7.3.7-custom/scripts/Makefile.lib")
s = p.read_text()

line = "objtool-args-$(CONFIG_MITIGATION_SLS) += --sls"
anchor = "objtool-args-$(CONFIG_MITIGATION_RETHUNK) += --rethunk"

if s.count(line) != 1 or s.count(anchor) != 1:
    raise SystemExit("Unexpected Makefile contents; nothing changed.")

backup = str(p) + ".bak-nvidia"
if Path(backup).exists():
    raise SystemExit(f"Backup already exists: {backup}; inspect it before proceeding.")

shutil.copy2(p, backup)
s = s.replace(line + "\n", "", 1)
s = s.replace(anchor, anchor + "\n" + line, 1)
p.write_text(s)

print(f"Updated {p}; original saved as {backup}")
PY
```

The resulting relevant block should look like this:

```make
ifndef KBUILD_EXTMOD
objtool-args-$(CONFIG_MITIGATION_CALL_DEPTH_TRACKING) += --hacks=skylake
objtool-args-$(CONFIG_X86_KERNEL_IBT) += --ibt
objtool-args-$(CONFIG_CALL_PADDING) += --prefix=$(CONFIG_FUNCTION_PADDING_BYTES)
objtool-args-$(CONFIG_MITIGATION_RETHUNK) += --rethunk
objtool-args-$(CONFIG_MITIGATION_SLS) += --sls
endif
```

Then retry the build for the exact custom kernel:

```bash
sudo dkms build nvidia/620.70.10 -k 7.3.7-custom
```

**Observed result in this test:** the DKMS build completed successfully and signed all five modules: `nvidia.ko`, `nvidia-modeset.ko`, `nvidia-drm.ko`, `nvidia-uvm.ko`, and `nvidia-peermem.ko`. Subsequent installation and boot-time testing on `7.3.7-custom` with NVIDIA `620.70.10` also succeeded; this is a separate tested kernel/driver combination from the 7.3.8-bore procedure below.

If the workaround does not resolve the error, or if the kernel-devel Makefile differs, stop and inspect the new `make.log`. Do not blindly apply this edit to another kernel release or overwrite a different kernel-devel tree. The backup can be restored with:

```bash
sudo cp -a /usr/src/kernels/7.3.7-custom/scripts/Makefile.lib.bak-nvidia \
  /usr/src/kernels/7.3.7-custom/scripts/Makefile.lib
```

A kernel-devel package update may replace this local change. Recheck the file and reapply only after verifying that the same objtool issue still occurs.




## 3.11 NVIDIA 620.70.10 DKMS build: objtool reports a naked return in the RETHUNK build on Linux 7.3.8-bore

On RHEL 10.3, the NVIDIA open DKMS module `620.70.10` initially failed to build for `7.3.8-bore`. The DKMS log contained repeated errors such as:

```text
nvidia.o: error: objtool: sessionRemoveDependency_IMPL+0x4b: 'naked' return found in MITIGATION_RETHUNK build
```

The kernel configuration retained the hardening-related options, including:

```text
CONFIG_X86_KERNEL_IBT=y
CONFIG_CALL_PADDING=y
CONFIG_MITIGATION_RETHUNK=y
CONFIG_MITIGATION_SLS=y
CONFIG_OBJTOOL=y
CONFIG_OBJTOOL_WERROR=y
CONFIG_FUNCTION_PADDING_BYTES=16
CONFIG_MITIGATION_CALL_DEPTH_TRACKING=y
```

The extracted development tree was `/usr/src/kernels/7.3.8-bore`, with `/lib/modules/7.3.8-bore/build` pointing to it. In this Linux 7.3.8 source version, the relevant `objtool-args` entries in `scripts/Makefile.lib` were not already enclosed by an `ifndef KBUILD_EXTMOD` block.

### Workaround tested

A backup was made first:

```bash
sudo cp /usr/src/kernels/7.3.8-bore/scripts/Makefile.lib \
  /usr/src/kernels/7.3.8-bore/scripts/Makefile.lib.bak-nvidia
```

The `--rethunk` and `--sls` objtool arguments were then placed inside an `ifndef KBUILD_EXTMOD` block. This prevents those two objtool validation passes from being applied to external modules such as NVIDIA DKMS modules, while retaining the corresponding kernel configuration options:

```make
ifndef KBUILD_EXTMOD
objtool-args-$(CONFIG_MITIGATION_RETHUNK) += --rethunk
objtool-args-$(CONFIG_MITIGATION_SLS) += --sls
endif
```

The exact edit used on this tree was:

```bash
sudo python3 - <<'PY'
from pathlib import Path

p = Path("/usr/src/kernels/7.3.8-bore/scripts/Makefile.lib")
s = p.read_text()
old = """objtool-args-$(CONFIG_MITIGATION_RETHUNK)\t\t+= --rethunk
objtool-args-$(CONFIG_MITIGATION_SLS)\t\t\t+= --sls"""
new = """ifndef KBUILD_EXTMOD
objtool-args-$(CONFIG_MITIGATION_RETHUNK)\t\t+= --rethunk
objtool-args-$(CONFIG_MITIGATION_SLS)\t\t\t+= --sls
endif"""
if s.count(old) != 1:
    raise SystemExit("Expected objtool lines not found exactly once; nothing changed.")
p.write_text(s.replace(old, new))
PY
```

**Security and validation limitation:** this is a targeted compatibility workaround, not a general kernel fix. It does not turn off `CONFIG_MITIGATION_RETHUNK` or `CONFIG_MITIGATION_SLS` for the kernel itself. However, objtool's RETHUNK and SLS validation is skipped for external modules built against this modified development tree. A successful NVIDIA build therefore does **not** prove that the NVIDIA module passed those objtool checks or has equivalent mitigation coverage. Keep the backup and re-evaluate this workaround when changing kernel or NVIDIA versions. Do not blindly apply it to a different kernel-devel tree.

Retry DKMS for the exact release:

```bash
sudo dkms build nvidia/620.70.10 -k 7.3.8-bore
sudo dkms install nvidia/620.70.10 -k 7.3.8-bore
```

**Observed result (9 December 2026):** both commands completed successfully. DKMS signed and installed all five modules: `nvidia.ko`, `nvidia-modeset.ko`, `nvidia-drm.ko`, `nvidia-uvm.ko`, and `nvidia-peermem.ko`.

The initramfs was then generated and the system rebooted into `7.3.8-bore`. Post-boot checks confirmed:

- `uname -r` returned `7.3.8-bore`.
- `nvidia-smi` reported NVIDIA-SMI/KMD `620.70.10`, CUDA UMD `13.5`, and the GeForce RTX 5070.
- The display was active; GNOME Shell and Xwayland were visible in the NVIDIA process list.
- `cat /proc/sys/kernel/sched_bore` returned `1`.

This is a successful test of this exact workstation configuration. It is not a general guarantee for other hardware, kernels or driver versions.

## 3.12 Hold NVIDIA driver packages to avoid automatic updates

**Recommendation:** after a known-good NVIDIA DKMS build, pin the installed NVIDIA packages with DNF versionlock and disable GNOME Software's automatic update downloads. This is the method used on this workstation. It reduces the chance that an unattended driver update changes a working DKMS/kernel combination.

Install the DNF versionlock command:

```bash
sudo dnf install 'dnf-command(versionlock)'
```

Add versionlocks for the NVIDIA driver, CUDA, DKMS and related packages:

```bash
sudo dnf versionlock add \
'nvidia-driver-*' \
'nvidia-driver-common-*' \
'nvidia-driver-libs-*' \
'nvidia-driver-cuda-*' \
'nvidia-driver-cuda-libs-*' \
'nvidia-persistenced-*' \
'nvidia-modprobe-*' \
'nvidia-kmod-common-*' \
'kmod-nvidia-open-dkms-*' \
'nvidia-libXNVCtrl-*' \
'nvidia-settings-*' \
'nvidia-driver-selinux-*'
```

Review the locks:

```bash
sudo dnf versionlock list
```

The exact versions shown depend on the packages installed at the time the command is run. For example, the original workstation setup pinned NVIDIA driver packages at `615.71.10`; a later driver installation will pin the versions currently installed when this command is executed. Do not copy an old version number into a new installation.

Disable GNOME Software's automatic update downloads for the current user:

```bash
gsettings set org.gnome.software download-updates false
```

Verify the setting:

```bash
gsettings get org.gnome.software download-updates
```

Expected output:

```text
false
```

This setting disables automatic downloading of updates by GNOME Software. It does **not** disable all manual update checks or prevent a user from deliberately initiating an update. DNF versionlock is the package-version pin; the GNOME setting is an additional desktop-side precaution.

Flatpak does not manage the host NVIDIA kernel modules or the RPM driver packages. **Do not disable Flatpak updates for this purpose.** Flatpak applications and runtimes can continue to be updated normally.

### Deliberately allow an NVIDIA driver update later

When you are ready to test a newer driver, list the locks:

```bash
sudo dnf versionlock list
```

Delete the relevant NVIDIA locks. The versionlock plugin accepts package specifications; use the exact package names shown in the list:

```bash
sudo dnf versionlock delete <package-name>
```

Repeat for each NVIDIA package you intend to update, then perform the update deliberately. After updating, rebuild/install DKMS modules for every kernel you intend to boot and verify `nvidia-smi` before making the new combination your default. Reapply the versionlocks only after the new combination has been validated.
