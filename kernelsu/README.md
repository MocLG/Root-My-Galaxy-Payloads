# Samsung KernelSU late-load builds

The files in this directory are built from KernelSU `v3.2.5`, commit
`b0bc817b4e966aa6aa830834eaf6ef765d821d40`. They are not interchangeable
between KMIs.

## Versioned artifacts

| File | Target | KMI | Purpose |
| --- | --- | --- | --- |
| `SM-X820` (`X820XXSBEZK3`, `gts10pwifi`, SukiSU Nova 3.0.0, device-tested) | `android14-6.1` (`6.1.162-android14-11-abX820XXSBEZK3`) | SukiSU Nova late-load pair with no `--ephemeral` flag and manager package `com.sukisu.nova` baked in; embedded `.ko` must be the paired Nova KDP build below. Rebuild steps are in [SukiSU Nova 3.0.0](#sukisu-nova-30) |
| `android15-6.6_kernelsu-s25u-kdp.ko` | `SM-S938N`, `S938NKSUACZF1` | `android15-6.6` | Standalone reference module from the previously deployed S25U build |
| `ksud-s25u-kdp` | `SM-S938N`, `S938NKSUACZF1` | `android15-6.6` | Late-load binary embedding the 6.6 module |
| `android15-6.6_kernelsu-A566EXXSCCZG6-kdp.ko` | `SM-A566E`, `A566EXXSCCZG6` | `android15-6.6` | Exact A56 module with target `vermagic`, audited for manual relocation; live text patching disabled for Exynos EL2 |
| `ksud-A566EXXSCCZG6-kdp` | Same exact A56 build | `android15-6.6` | Device-tested late-load binary embedding the A56 6.6 no-patch-text module |
| `android15-6.6_kernelsu-A366WVLS3AYG1-kdp.ko` | `SM-A366W`, `A366WVLS3AYG1` | `android15-6.6` | Exact A36 module with target `vermagic`, audited for manual relocation; live text patching disabled for Samsung KDP/RKP |
| `ksud-A366WVLS3AYG1-kdp` | Same exact A36 build | `android15-6.6` | Device-tested late-load binary embedding the exact A36 no-patch-text module |
| `android14-6.1_kernelsu-e3q-S928USQS6DZF2-kdp.ko` | `SM-S928U/SM-S928U1`, `S928USQS6DZF2` | `android14-6.1` | Exact E3Q module with target `vermagic`, audited for manual relocation |
| `ksud-e3q-S928USQS6DZF2-kdp` | Same exact E3Q build | `android14-6.1` | Device-tested late-load binary embedding the E3Q module |
| `android14-6.1_kernelsu-e3q-S928BXXS6DZF2-kdp.ko` | `SM-S928B`, `S928BXXS6DZF2` | `android14-6.1` | Exact S928B no-patch-text module with target `vermagic`, audited for manual relocation |
| `ksud-e3q-S928BXXS6DZF2-kdp` | Same exact S928B build | `android14-6.1` | Late-load binary embedding the S928B no-patch-text module; module-load hardware-tested |
| `android14-6.1_kernelsu-e2s-S926BXXUEDZDR-kdp.ko` | `SM-S926B`, `S926BXXUEDZDR` | `android14-6.1` | Exact E2S no-patch-text module with target `vermagic`, audited for manual relocation |
| `ksud-e2s-S926BXXUEDZDR-kdp` | Same exact E2S build | `android14-6.1` | Device-tested late-load binary embedding the E2S no-patch-text module |
| `android14-6.1_kernelsu-e1s-S921NKSSFDZF3-kdp.ko` | `SM-S921N`, `S921NKSSFDZF3` | `android14-6.1` | Exact S921N no-patch-text module with target `vermagic`, audited for manual relocation |
| `ksud-e1s-S921NKSSFDZF3-kdp` | Same exact S921N build | `android14-6.1` | Device-tested late-load binary embedding the S921N no-patch-text module |
| `android14-6.1_kernelsu-e1s-S921BXXSFDZE1-kdp.ko` | `SM-S921B`, `S921BXXSFDZE1` | `android14-6.1` | Exact E1S no-patch-text module with target `vermagic`, audited for manual relocation |
| `ksud-e1s-S921BXXSFDZE1-kdp` | Same exact E1S build | `android14-6.1` | Device-tested late-load binary embedding the E1S no-patch-text module |
| `android14-6.1_kernelsu-samsung-kdp.ko` | `SM-S721N` `S721NKSSCDZF3`; `SM-S921B` `S921BXXSFDZF2` | `android14-6.1` | Standalone Samsung KDP/RKP/DEFEX module with target `vermagic` |
| `ksud-samsung-android14-6.1-kdp` | Same verified 6.1 targets | `android14-6.1` | Late-load binary embedding the 6.1 module |
| `android12-5.10_kernelsu-samsung-kdp.ko` | `SM-A155N` `A155NKSS6BYH1` | `android12-5.10` | Standalone Samsung KDP/RKP/DEFEX module built against the exact A15 kernel |
| `ksud-samsung-android12-5.10-kdp` | `SM-A155N` `A155NKSS6BYH1` | `android12-5.10` | Late-load binary embedding the 5.10 module |
| `android12-5.10_kernelsu-F9360ZCSAIZF1-c12-nolto.ko` | `SM-F9360` `F9360ZCSAIZF1` | `android12-5.10` | Exact Z Fold4 module for auditing; no-LTO clang-12 (stock THIN-LTO function-sections layout panics on load for this kernel), 201-symbol manual relocation, loaded via `init_module` outside `ksud`; device-tested 2026-08-12 and 2026-09-01. A matching `ksud-F9360ZCSAIZF1-kdp` embedding this module is pending |
| `android13-5.15.189_kernelsu-dm2q-S916BXXSAFZG1.ko` | `SM-S916B`, `S916BXXSAFZG1` | `android13-5.15` | Exact-source FZG1 module; RKP syscall-table and live text patching disabled; hardware load untested |
| `ksud-dm2q-S916BXXSAFZG1-kdp` | Same exact S916B build | `android13-5.15` | Kallsyms-aware late-load binary embedding the exact-source FZG1 module; hardware load untested |
| `android13-5.15.189_kernelsu-gts9-X710XXS6EZF1.ko` | `SM-X710`, `X710XXS6EZF1` | `android13-5.15` | Exact-source module with target `vermagic`; RKP syscall-table and live text patching disabled; audited against the recovered X710 vmlinux (200 undefined imports, zero missing, zero CRC mismatches) |
| `ksud-gts9-X710XXS6EZF1-kdp` | Same exact X710 build | `android13-5.15` | Device-tested late-load binary embedding the exact X710 no-patch-text module; KernelSU Manager reports `Working <LKM> [Jailbreak mode]` |
| `android13-5.15.153_kernelsu-dm1q-S911U1UES6DYI3-kdp.ko` | `SM-S911U1`, `S911U1UES6DYI3` | `android13-5.15.153` | Exact DYI3 module with target `vermagic`, audited for manual relocation; no-patch-text build (RKP) with kretprobe fallback hooks |
| `ksud-dm1q-S911U1UES6DYI3-kdp` | Same exact DYI3 build | `android13-5.15.153` | Device-tested late-load binary embedding the exact DYI3 no-patch-text module |
| `android12-5.10_kernelsu-A536EXXSNGZG3-kdp.ko` | `SM-A536E`, `A536EXXSNGZG3` | `android12-5.10` | Device-tested exact A53 module with Samsung KDP/RKP/DEFEX support and live text/table patching disabled |
| `ksud-A536EXXSNGZG3-kdp` | Same exact A53 build | `android12-5.10` | Device-tested late-load binary embedding the exact A53 module; also serves `SM-A536E` `A536EXXUOGZI3` (`5.10.246`, same KMI `android12-9-31999025`) |
| `android14-6.1_kernelsu-r13s-S731BXXU9CZIF-kdp.ko` | `SM-S731B`, `S731BXXU9CZIF` (One UI 9) | `android14-6.1` | Exact CZIF module built from source with the `android14-6.1-20260313` DDK image and the target release `6.1.162-android14-11`, with `CONFIG_KSU_SAMSUNG_NO_PATCH_TEXT=y` so `ksu_patch_text()` returns `-EOPNOTSUPP` instead of calling `stop_machine()`. That is mandatory on this Exynos 2400 SoC: the live text patching path panics in Samsung/Exynos EL2 and reboots the device. `check_symbol` clean, zero-length `__versions`, and a clean manual-relocation audit against the recovered CZIF `vmlinux` (202 undefined imports, zero missing, zero CRC mismatches). Device-tested: loads on hardware without the `stop_machine()` panic |
| `ksud-r13s-S731BXXU9CZIF-kdp` | Same exact CZIF build | `android14-6.1` | Device-tested late-load binary rebuilt from v3.2.5 + the Samsung patch + a reconstructed `--ephemeral` flag, embedding the exact CZIF module |

The standalone `.ko` files are retained for auditing. Root My Galaxy downloads
the corresponding `ksud-*` file because `ksud late-load` loads its embedded
`<kmi>_kernelsu.ko` asset.

Rebuilding `ksud` from a clean v3.2.5 checkout currently needs four dependency
substitutions, because `Kernel-SU/adb_client`, `Kernel-SU/ksu_props`,
`Kernel-SU/java-properties` and `Kernel-SU/rustix` have been deleted from
GitHub: `adb_client` from `Baka-SU/adb_client` (same revision `d97a9664`),
`prop-rs-android` from `Baka-SU/ksu_props`, and `java-properties 2.0.0` /
`rustix 0.38.34` from crates.io.

The S916B FZG1 pair is built from Samsung's released `SM-S916B_16_Opensource` tree with the live FZG1 config and Android clang `r450784e`. Its zero-length `__versions` section and retained symbol tables are intended for KernelSU's kallsyms-aware manual loader. Audit against the exact recovered FZG1 `vmlinux.elf` found all 200 undefined names. Plain `insmod` is not supported. The target patch [`KernelSU-v3.2.5-dm2q-fzg1.patch`](patches/KernelSU-v3.2.5-dm2q-fzg1.patch) selects the exact FZG1 `enum ucount_type` ABI and hard-stops RKP syscall-table writes; the build also sets `CONFIG_KSU_SAMSUNG_NO_PATCH_TEXT=y`. Use the root helper's guarded `--late-load` operation so the loader's security-domain and stdio transition can complete safely. Module initialization is not yet confirmed on S916B hardware.

The generic 6.1 files remain build-verified only. The E3Q pair is
device-tested and tied to the full S928U DZF2 release string; it must not be replaced
with the generic 6.1 pair. The S928B pair is tied to the full S928B DZF2 release,
uses the no-patch-text Samsung path, is statically audited, and has now been
hardware-tested through module load: the exact `ksud` loaded `kernelsu.ko`,
entered `u:r:ksu:s0`, and survived without a reboot. KernelSU Manager and
Root Checker were then verified: Manager reported `Working <LKM> [Jailbreak
mode]`, version `32525-2`, and one superuser, while Root Checker reported root
access installed. The root remains per-boot because no boot image was
modified; reboot survival is untested.
The E2S pair is tied to the S926B DZDR release,
static-audited, and device-tested: late-load reports version code `32525`, and
the loader runs in `u:r:ksu:s0`. The E1S pair is tied to the S921B DZE1 release,
static-audited against the recovered DZE1 `vmlinux` (202 undefined symbols, zero
missing, zero CRC mismatches, no `stop_machine`), and device-tested: the
no-patch-text module late-loads cleanly and reports KernelSU active. On the same
Exynos 2400 the generic 6.1 module panics in Samsung/Exynos EL2 while attempting
live text patching, so DZE1 uses the no-patch-text build. The A56 CCZG6 pair is
exact-release,
static-audited, and
device-tested. Its first hardware late-load builds panicked in Samsung/Exynos
EL2 while KernelSU tried live text patching; the current A56 build disables
that path, uses the Samsung fallback hooks, loads successfully, and reports
KernelSU version code `32525` for manager compatibility. The A36 AYG1 pair
uses the same fail-closed Samsung path, reports the exact A36 kernel release,
passes the recovered-target symbol audit, and was loaded on hardware with
KernelSU Manager reporting `Working <LKM> [Jailbreak mode]` and version
`32525-2`. The A536E GZG3 5.10 pair was also loaded from the normal Root My
Galaxy app flow; KernelSU Manager reported `Working <LKM> [Jailbreak mode]`
and version `32525-2`. The same A53 module is reused for `A536EXXUOGZI3`
(5.10.246): both releases carry the KMI `android12-9-31999025`, the module has
an allocatable zero-length `__versions` section, and 5.10's `same_magic()`
ignores the release token for modules with crcs, so only the
` SMP preempt mod_unload modversions aarch64` tail is compared. The module's
202 undefined imports all resolve in the UOGZI3 `vmlinux` (zero missing, zero
CRC mismatches), so no new `ksud` is published for that release. The older A15 5.10 pair remains device-untested. The exact F9360ZCSAIZF1 no-LTO module above is device-tested (full-chain root and KernelSU Manager recognition on hardware, 2026-08-12 and 2026-09-01).

## Why the stock module crashes on Samsung

The original S25U failure was captured in
`ksu_mark_running_process_locked+0x154`: a generic inline `put_cred()` wrote
directly to a KDP-protected credential reference count. Samsung's kernel uses
`kdp_usecount_inc_not_zero()` and `kdp_usecount_dec_and_test()` for those
objects; bypassing that path caused a synchronous external abort.

Three other Samsung-specific conflicts were confirmed during the 6.6 port:

1. RKP rejected KernelSU's write to an unused syscall-table slot. The generic
   code nevertheless treated the dispatcher as installed, which redirected
   marked syscalls to the unchanged `ni_syscall` entry.
2. DEFEX retained its own task credential tuple. A KernelSU UID transition
   without synchronizing that tuple triggered credential violations, while
   Safeplace/Immutable-root killed KSU-domain helpers.
3. Late-load could not write a new `/data/adb/ksud` after the module changed the
   loader's security context. The failed destination remained a zero-byte file.

## Patch contents

[`patches/KernelSU-v3.2.5-samsung-kdp-rkp-defex.patch`](patches/KernelSU-v3.2.5-samsung-kdp-rkp-defex.patch)
contains the complete source delta from the tagged v3.2.5 tree:

- resolve Samsung KDP credential helpers and release protected credentials with
  `kdp_usecount_dec_and_test()` plus `__put_cred()`;
- install KDP credentials through `prepare_ro_creds()` on a root workqueue and
  update the target task with the firmware-native `kdp_assign_pgd()` path;
- synchronize the DEFEX task credential record after a successful transition;
- limit the DEFEX allow path to the current UID-0 task already in `u:r:ksu:s0`;
- record a syscall-table hook only if the RKP-protected write succeeds;
- when the dispatcher is unavailable, preserve Manager FD delivery with a
  `__arm64_sys_setresuid` kretprobe and provide sucompat through address-based
  syscall kprobes without modifying the syscall table;
- mark nested sucompat calls so a handler invoking the original syscall cannot
  recursively enter the same kprobe;
- stage `ksud` at `/data/local/tmp/.ksud-stage`, rename it onto the same
  `/data` filesystem before loading the module, then finish labels/assets after
  the module is active.

### The `--ephemeral` late-load flag (not in the patch above)

`su_daemon.c` invokes `logcat late-load --ephemeral --allow-shell
--package-name ...`, but `--ephemeral` is **not** upstream KernelSU `v3.2.5`
and is **not** part of `KernelSU-v3.2.5-samsung-kdp-rkp-defex.patch`. The
released `ksud-*-kdp` binaries were built from an unpublished private patch, so
a plain rebuild rejects the flag with `error: unexpected argument '--ephemeral'
found` and `late-load` dies at `Failed to stage ksud` before the module loads.

The flag exists because Samsung DEFEX Immutable Root v2 blocks writes to
`/data/adb`. Reconstruct it by adding the argument to the `LateLoad` command in
`userspace/ksud/src/cli.rs`:

```rust
        /// Skip /data/adb staging and binary extraction (Samsung DEFEX)
        #[arg(long)]
        ephemeral: bool,
```

Pass it through to `late_load::run`, then in `userspace/ksud/src/late_load.rs`
guard the two `/data/adb` writers:

```rust
    if ephemeral {
        info!("ephemeral mode: skipping daemon staging in /data/adb");
    } else {
        utils::stage_daemon_from("/data/local/tmp/.ksud-stage")
            .context("Failed to stage ksud")?;
    }
    // ...
    if ephemeral {
        info!("ephemeral mode: skipping ksud installation into /data/adb");
    } else {
        utils::finish_install(None).context("Failed to finish ksud installation")?;
    }
```

The module still loads, SELinux policy is still applied and the KernelSU
control channel still works. sucompat is unavailable in this mode because
`/data/adb/ksud` never exists, so root comes from the control channel
(`ksud debug su`) rather than an execve redirect. BusyBox, `bootctl` and the
embedded module must be staged under `userspace/ksud/bin/aarch64/` before the
rebuild; verify the embedded module by recompressing it with `libflate`
(`include-flate` 0.3.4) and matching the full blob inside the stripped binary.

## 6.1 generalization

The first 6.6 implementation invoked an S25U-specific secure monitor command to
assign the task PGD and linked directly against the 6.6 DDK's
`kdp_usecount_dec_and_test` export. The 6.1 build removes both target-specific
assumptions:

- `kdp_assign_pgd(struct task_struct *)` is resolved from the running kernel and
  used as the firmware-native PGD update entry point;
- `kdp_usecount_dec_and_test(struct cred *)` is resolved at runtime, avoiding a
  dependency on a DDK-specific exported-symbol CRC.

Both function prototypes were verified against each target's own BTF before
building. SM-S921B is an Exynos 2400 target and is not compatibility evidence
for Snapdragon E3Q. The E3Q module was therefore rebuilt with the exact
S928U DZF2 release and audited independently against its recovered
`vmlinux.elf`.

## 5.10 generalization

Samsung 5.10 predates the `cred->ucounts` RLIMIT conversion used by the 6.1
build. Its native `commit_creds()` updates `cred->user->processes` directly.
The patch selects that sequence below Linux 5.11 and keeps the existing
`inc_rlimit_ucounts()` / `dec_rlimit_ucounts()` path for later kernels.

The A15 kernel also enables `CONFIG_TRIM_UNUSED_KSYMS`. The matching `ksud`
uses KernelSU's existing manual-relocation loader: it replaces undefined ELF
symbols with absolute `/proc/kallsyms` addresses before `init_module`. The KO
therefore has a zero-length `__versions` section, as required by
`kernel/check_symbol`, while preserving `.symtab` and `.strtab`. All 208
undefined imports were checked against the recovered A15 `vmlinux`; the KDP,
DEFEX, syscall-table, and kprobe symbols resolved by name were checked
separately.

## Rebuild

Apply the patch to a clean v3.2.5 checkout:

```sh
git checkout v3.2.5
git apply KernelSU-v3.2.5-samsung-kdp-rkp-defex.patch
```

For the Samsung 6.1 module, use DDK image
`ghcr.io/ylarod/ddk-min:android14-6.1-20260313` and set:

```sh
CONFIG_KSU=m
CONFIG_KSU_SAMSUNG_KDP=y
CONFIG_KSU_SAMSUNG_RKP=y
CONFIG_KSU_SAMSUNG_DEFEX=y
```

The DDK image defaults to `6.1.166-dirty`, but the target has
`CONFIG_MODULE_FORCE_LOAD=n`. Before building, replace the DDK's generated
`UTS_RELEASE` and `include/config/kernel.release` with the exact target release
`6.1.157-android14-11`. The resulting module must report:

```text
vermagic: 6.1.157-android14-11 SMP preempt mod_unload modversions aarch64
```

The exact container build used here was:

```sh
docker run --rm \
  -v "$PWD:/workspace" \
  -w /workspace/kernel \
  ghcr.io/ylarod/ddk-min:android14-6.1-20260313 \
  bash -lc '
    sed -i "s/6.1.166-dirty/6.1.157-android14-11/g" \
      "$KDIR/include/generated/utsrelease.h" \
      "$KDIR/include/config/kernel.release"
    make clean
    CONFIG_KSU=m \
    CONFIG_KSU_SAMSUNG_KDP=y \
    CONFIG_KSU_SAMSUNG_RKP=y \
    CONFIG_KSU_SAMSUNG_DEFEX=y \
    CC=clang make -j$(nproc)
    modinfo ./kernelsu.ko
  '
```

Run the generated symbol checker against the recovered target ELF before
stripping:

```sh
kernel/check_symbol kernel/kernelsu.ko /path/to/S721NKSSCDZF3/vmlinux.elf
kernel/check_symbol kernel/kernelsu.ko /path/to/S921BXXSFDZF2/vmlinux.elf
llvm-strip -d kernel/kernelsu.ko
```

For E3Q DZF2, replace the generated DDK release with the full exact target
release before building:

```text
6.1.145-android14-11-33419968-abS928USQS6DZF2
```

After `check_symbol`, audit the manual-relocation contract against the exact
E3Q ELF and the target-derived symbol-version list:

```sh
python3 kernelsu/tools/audit_module_against_target.py \
  kernel/kernelsu.ko \
  /path/to/S928USQS6DZF2/vmlinux.elf \
  /path/to/S928USQS6DZF2/Module.symvers \
  --manual-relocation
```

This must report zero symbols missing from the target symbol table, zero
module version entries, and zero CRC mismatches. The E3Q audit has 209
undefined imports, all present in the target ELF; 50 are intentionally
resolved through kallsyms rather than conventional exports.

The E2S module uses the same upstream Samsung no-patch-text source as the A56
build, but is rebuilt for the exact 6.1 target release. Its manual-relocation
audit reports 202 undefined imports, zero missing target symbols, an empty
`__versions` section, zero target CRC mismatches, and no `stop_machine`
imports. The published artifacts are:

```text
android14-6.1_kernelsu-e2s-S926BXXUEDZDR-kdp.ko
size: 398368
SHA-256: a6c521a2f660f595f4ea359c243e27b85142cbcd832c84340dac0994f8d12135

ksud-e2s-S926BXXUEDZDR-kdp
size: 4780056
SHA-256: dc3eb02640492a8d6f78f8515c6ae5c75ddbfa593f53cd0f3efdfc82a29c4219
```

Copy the stripped module to:

```text
userspace/ksud/bin/aarch64/android14-6.1_kernelsu.ko
```

Then rebuild `ksud` for `aarch64-linux-android`. The late-load binary and its
embedded module must always be published together.

On Windows with NDK r29, the build environment used was:

```powershell
$ndkBin = "$env:LOCALAPPDATA\Android\Sdk\ndk\29.0.14206865\toolchains\llvm\prebuilt\windows-x86_64\bin"
$env:PATH = "$ndkBin;C:\Program Files\Eclipse Adoptium\jdk-17.0.18.8-hotspot\bin;$env:PATH"
$env:LIBCLANG_PATH = $ndkBin
$env:CARGO_TARGET_AARCH64_LINUX_ANDROID_LINKER = "$ndkBin\aarch64-linux-android35-clang.cmd"
$env:CC_aarch64_linux_android = "$ndkBin\aarch64-linux-android35-clang.cmd"
$env:AR_aarch64_linux_android = "$ndkBin\llvm-ar.exe"
cargo build --release --target aarch64-linux-android -p ksud
```

## Rebuild the A155N 5.10 artifact

Use the exact `A155NKSS6BYH1` IKCONFIG and Samsung source commit
`5074ff414f1b835fba113b71175d4f217b1cdc39`. Prepare the target tree with the
same compiler target from the first configuration step:

```sh
cp target.config out/.config
scripts/config --file out/.config \
  --set-str UNUSED_KSYMS_WHITELIST /path/to/abi_symbollist.raw
make O=out ARCH=arm64 LLVM=1 LLVM_IAS=1 \
  CROSS_COMPILE=aarch64-linux-gnu- \
  CLANG_TRIPLE=aarch64-linux-gnu- olddefconfig modules_prepare
```

Generate SELinux headers for the external module and set the literal target
release in `out/include/config/kernel.release` and
`out/include/generated/utsrelease.h`. Do not import another device's
`Module.symvers`; the late loader requires an empty `__versions` section.

```sh
mkdir -p out/security/selinux
out/scripts/selinux/genheaders/genheaders \
  out/security/selinux/flask.h \
  out/security/selinux/av_permissions.h

make -C out M="$PWD/KernelSU/kernel" src="$PWD/KernelSU/kernel" \
  ARCH=arm64 LLVM=1 LLVM_IAS=1 \
  CROSS_COMPILE=aarch64-linux-gnu- \
  CLANG_TRIPLE=aarch64-linux-gnu- \
  CONFIG_KSU=m \
  CONFIG_KSU_SAMSUNG_KDP=y \
  CONFIG_KSU_SAMSUNG_RKP=y \
  CONFIG_KSU_SAMSUNG_DEFEX=y \
  KBUILD_MODPOST_WARN=1 modules
```

Validate and strip only debug sections:

```sh
KernelSU/kernel/check_symbol \
  KernelSU/kernel/kernelsu.ko /path/to/A155NKSS6BYH1/vmlinux
modinfo KernelSU/kernel/kernelsu.ko | grep vermagic
readelf -SW KernelSU/kernel/kernelsu.ko | grep __versions
llvm-strip -d KernelSU/kernel/kernelsu.ko
```

Expected metadata:

```text
vermagic: 5.10.226-android12-9-31117096 SMP preempt mod_unload modversions aarch64
__versions size: 0
```

Copy the stripped KO to
`userspace/ksud/bin/aarch64/android12-5.10_kernelsu.ko`, force `ksud` to
recompile after the asset changes, and publish the KO and late-load binary as
one versioned pair.

## SukiSU Nova 3.0.0

`kernelsu/ksud-gts10pwifi-X820XXSBEZK3-nova-kdp` and
`kernelsu/android14-6.1_kernelsu-gts10pwifi-X820XXSBEZK3-nova-kdp.ko` form one
matched, device-tested pair for SukiSU Nova (`com.sukisu.nova`) manager builds
`3.0.0 (uapi: 6)`. They are published together with
`kernelsu/patches/SukiSU-Nova-v3.0.0-samsung-kdp-rkp-defex.patch`, and must not
be mixed with KernelSU v3.2.5 or KernelSU-Next artifacts.

- Module vermagic: `6.1.162-android14-11-abX820XXSBEZK3 SMP preempt mod_unload modversions aarch64`
- Module size: 681392 bytes
- Module SHA-256: `3edfa6c152f72eb28a4077a903f4634d1d677a26fb853208fa51e1e4e7ac34fe`
- `ksud` size: 6372784 bytes
- `ksud` SHA-256: `0a7e4d8619932fcd55ff7d55d250f687df100ff8bff39359d357f0a528d94239`
- Patch SHA-256: `02461b4247a2f1375edf3ebe5af8b438405f640638ede46993d859ceb667ee68`

The patch is based on the SukiSU Nova `v3.0.0` tag and ports the repository's
Samsung KDP/RKP/DEFEX late-load support (including `stage_daemon_from` into
`/data/adb/ksud`, which consumes `/data/local/tmp/.ksud-stage`). It carries no
`--ephemeral` flag; load it with `late-load --allow-shell --package-name com.sukisu.nova`
from a global mount namespace.

The patch also removes the late-load-only built-in Zygisk
`apply_sepolicy`/`bootstrap`/`rearm` calls from
`userspace/ksud/src/late_load.rs`, so `late-load` never starts the Zygisk
monitor to ptrace a running zygote (which can crash-loop surfaceflinger/zygote
on Samsung targets). Built-in Zygisk still starts through the standard
cold-zygote path on normal boot, or after one `ksud soft-reboot` (userspace
only, no kernel reboot), controlled by the existing `.builtin_zygisk` flag.

Rebuild from a clean SukiSU Nova `v3.0.0` checkout:

1. Apply `kernelsu/patches/SukiSU-Nova-v3.0.0-samsung-kdp-rkp-defex.patch` with
   `git apply` at the repository root.
2. In `ghcr.io/ylarod/ddk-min:android14-6.1-20260313` (or the matching Android
   14 `android14-6.1` DDK), set `UTS_RELEASE` / `kernel.release` to
   `6.1.162-android14-11-abX820XXSBEZK3` and run:

   ```bash
   cd kernel
   make KDIR=/opt/ddk/kdir/android14-6.1 CONFIG_KSU=m \
     CONFIG_KSU_SAMSUNG_KDP=y CONFIG_KSU_SAMSUNG_RKP=y \
     CONFIG_KSU_SAMSUNG_DEFEX=y CONFIG_KSU_SAMSUNG_NO_PATCH_TEXT=y \
     CC=clang -j$(nproc)
   llvm-strip -d kernelsu.ko
   cd ..
   cp kernel/kernelsu.ko userspace/ksud/bin/aarch64/android14-6.1_kernelsu.ko
   ```

   Verify `modinfo -F vermagic` matches the target release and `check_symbol`
   passes.
3. Build `ksud` with Android NDK r27c for `aarch64-linux-android` (Rust linker
   `aarch64-linux-android30-clang`, page size `16384`), using the standard
   `cargo build --release --target aarch64-linux-android -p ksud` with
   `LIBCLANG_PATH` pointing to the host LLVM lib directory.

## KernelSU-Next 3.4.2

`kernelsu/ksud-gts10pwifi-X820XXSBEZK3-next-kdp` and
`kernelsu/android14-6.1_kernelsu-gts10pwifi-X820XXSBEZK3-next-kdp.ko` form one
matched pair for KernelSU-Next (`com.rifsxd.ksunext`) manager builds
`3.4.2 (uapi: 5)` on `android14-6.1`. They are published together with
`kernelsu/patches/KernelSU-Next-v3.4.2-samsung-kdp-rkp-defex.patch` and must
not be mixed with KernelSU v3.2.5 or SukiSU Nova artifacts.

- Module vermagic: `6.1.162-android14-11-abX820XXSBEZK3 SMP preempt mod_unload modversions aarch64`
- Module size: 560800 bytes
- Module SHA-256: `b4d2218f4efbb43d801ced624e5cd9175fc9407459ebd8ac8b974db5c0595154`
- `ksud` size: 4302432 bytes
- `ksud` SHA-256: `ee69f38d5c5dc352b6147d2f183facbdb8757d18608364d4e8bd1533238311ae`
- Patch SHA-256: `7ed06e52bbb419088efe53e27a4ac36bda36c1466c48f93d1846433b41eac9b3`

Load with `late-load --allow-shell --package-name com.rifsxd.ksunext` (no
`--ephemeral` flag).

**Important build parameters**: KernelSU-Next built without
`KSU_MANAGER_PACKAGE` is *unpinned*: after loading, the module walks all of
`/data/app` looking for a manager APK and wedges/panics on Samsung devices
with many installed apps. Always pass `KSU_MANAGER_PACKAGE=com.rifsxd.ksunext`
to `make` so the manager lookup is restricted to that package's APK
directory, alongside the four `CONFIG_KSU_SAMSUNG_*` flags.

Rebuild from a clean KernelSU-Next `v3.4.2` checkout (with full git tags
available so Kbuild derives version `33355` from `git rev-list --count HEAD`):

1. Apply `kernelsu/patches/KernelSU-Next-v3.4.2-samsung-kdp-rkp-defex.patch`
   with `git apply` at the repository root.
2. In `ghcr.io/ylarod/ddk-min:android14-6.1-20260313`, set `UTS_RELEASE` /
   `kernel.release` to `6.1.162-android14-11-abX820XXSBEZK3` and run (if
   building from a git worktree inside Docker, mount `.git` into the
   container so `git describe` works and `KSU_VERSION` is `33355`, not `1`):

   ```bash
   cd kernel
   make KDIR=/opt/ddk/kdir/android14-6.1 CONFIG_KSU=m \
     CONFIG_KSU_SAMSUNG_KDP=y CONFIG_KSU_SAMSUNG_RKP=y \
     CONFIG_KSU_SAMSUNG_DEFEX=y CONFIG_KSU_SAMSUNG_NO_PATCH_TEXT=y \
     KSU_MANAGER_PACKAGE=com.rifsxd.ksunext \
     CC=clang -j$(nproc)
   llvm-strip -d kernelsu.ko
   cd ..
   cp kernel/kernelsu.ko userspace/ksud/bin/aarch64/android14-6.1_kernelsu.ko
   ```

   Verify `strings kernel/kernelsu.ko` shows `version 33355, package name
   com.rifsxd.ksunext` and `modinfo -F vermagic` matches the target release.
3. Build `ksud` with Android NDK r27c for `aarch64-linux-android` (Rust linker
   `aarch64-linux-android30-clang`, page size `16384`), using
   `cargo build --release --target aarch64-linux-android --manifest-path userspace/ksud/Cargo.toml`
   with `LIBCLANG_PATH` pointing to the host LLVM lib directory.
