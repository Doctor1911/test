# DirtyFrag-Android-Root/Jailbreak

## ⚠️ **ARCHIVED — USE THE DFROOT**

**Use the [DFRoot](https://github.com/diabl0w/DFRoot) instead. It is the
active upstream project with newer fixes and improvements.**

**DFRoot repository:** <https://github.com/diabl0w/DFRoot>

DirtyFrag Android Root is an Android app and helper
module chain based on DirtyFrag (CVE-2026-43284).
Tested on iQOO Z9 5G.

It is an independent DFRoot fork and device-port. The core DirtyFrag exploit chain is inherited and credited to DFRoot, LSPromise, DFReroot, and DirtyInit. This project adds a manual standalone flow, manager-neutral ksud loading, KMI/module selection, vendor-target fallbacks, diagnostics, and a redesigned Android interface.

[![Views](https://hits.sh/github.com/ankitrawatgit/DirtyFrag-Android-Root-Jailbreak.svg?label=views&color=3A56D4)](https://github.com/ankitrawatgit/DirtyFrag-Android-Root-Jailbreak)


Built with the help of [Codex](https://openai.com/codex/).

## Device support

The bundled helper modules cover **8 Android KMI/kernel-version combinations**
(`android12-5.10`, `android13-5.10`, `android13-5.15`, `android14-5.15`,
`android14-6.1`, `android15-6.6`, `android16-6.12`, and `android17-6.18`). That
is a list of module build targets, **not eight confirmed devices**. A matching
KMI is only an initial compatibility check. Kernel configuration, exported
symbols and symbol versions, SELinux behavior, and the device paths used by
the exploit also matter.

## Use

Download the latest APK from the repository's [Releases](https://github.com/ankitrawatgit/DirtyFrag-Android-Root-Jailbreak/releases) page.

### Root manager downloads

Install a compatible manager before launching the app. The automatic loader
supports explicit selection of KernelSU, KernelSU Next, BakaSU, SukiSU Ultra,
SukiSU Nova, YukiSU, and FinaSU. Automatic mode checks those managers in that
order and then falls back to `/data/adb/ksu/bin/ksud`. A manual selection never
silently falls back to a different manager. The selected manager package is
also used for the post-load app handoff.

- [KernelSU Manager releases](https://github.com/tiann/KernelSU/releases)
- [ReSukiSU Manager releases](https://github.com/ReSukiSU/ReSukiSU/releases)

The manager package identifiers used by the selector are:

| Root Manager | Android package |
|---|---|
| KernelSU | `me.weishu.kernelsu` |
| KernelSU Next | `com.rifsxd.ksunext` |
| BakaSU | `com.resukisu.resukisu` |
| SukiSU Ultra | `com.sukisu.ultra` |
| SukiSU Nova | `com.sukisu.nova` |
| YukiSU | `org.rouyashiki.yukisu` |
| FinaSU | `me.yuki.fina` |

1. Install the APK and open **DirtyFrag Android Root**.
2. Review the device profile and detected KMI in Settings.
3. Choose **Automatic detection** or the exact installed Root Manager in the
   Root Manager selector. Install the manager from its official source first.
4. Optionally choose a compatible custom `ksud` loader; this overrides the
   manager-provided binary but keeps the selected manager as the app handoff.
5. Tap **Launch root** and review the run log.

The selector chooses a manager package and its `libksud.so` loader; it does not
by itself prove that the manager's kernel driver/LKM is compatible with the
bundled DirtyFrag helper. Verify compatibility on the target device before
relying on a successful handoff. Dynamic Switching / Universal KSU is not part
of this phase.

For a device whose vendor library layout differs, open **Settings → Advanced
patch #2 targets** and enter one existing `/vendor/` or `/system/vendor/` library path per line. The
app tries the saved paths in order during patch #2. Restore the defaults when
finished testing; changing this list does not change patch #1, build a kernel
module, or prove compatibility.

### Finding a different patch #2 library

The target is only a file carrier for the helper module. Its name can differ
between vendors and Android releases. You can try the following using an ADB shell:

```bash
adb shell 'for d in /vendor/lib64 /vendor/lib /system/vendor/lib64 /system/vendor/lib; do
  [ -d "$d" ] && find "$d" -maxdepth 1 -type f -name "*.so" -size +16k 2>/dev/null
done'
```

For a candidate, inspect its size and SELinux label:

```bash
adb shell 'ls -lZ /vendor/lib64/example.so; stat -c "%s %n" /vendor/lib64/example.so'
```

Choose a regular library large enough for the selected `.ko`, normally with a
`vendor_file`-type label. Avoid `libc`, the linker, and other critical runtime
libraries. Enter the path under **Settings → Advanced patch #2 targets**, one
path per line. A shell may still receive `permission denied`; in that case the
app cannot prove the candidate before rooting, so use the run log and submit
the failing path and log for a device profile.

### Patch #1 portability

Patch #1 is a separate stage. It injects `splicehelper` into
`/apex/com.android.runtime/bin/crash_dump64` and depends on that file's ABI,
page-cache behavior, and SELinux transition. Replacing the filename alone is
not enough. A different firmware needs a tested patch profile or a new
backend; changing the patch #2 target list cannot repair a patch #1 failure.

Use the run log to locate the failing stage:

- `patch #1 failed` or `patch #1 verify FAILED`: the `crash_dump64` page was
  not modified or cannot be executed on that firmware. Check its SELinux label,
  APEX/verity state, and page-cache behavior. Vendor-library fallback paths do
  not fix this stage; the carrier or patch method needs a firmware-specific
  port.
- `read_vendor ... exit 1/3`: the helper ran but could not open the selected
  vendor file or its pipe was sanitized. Check `ls -lZ` for the candidate
  libraries and choose an existing `vendor_file` carrier.
- `read_vendor ... signal 6` for every candidate: collect logcat and the
  crash/tombstone entry for `crash_dump64`. This usually means the helper was
  not the code that executed, or the firmware's crash handler aborted before
  vendor access.
- `libc++: mutex acquired, loading custom module` followed by
  `***FAILED***: check logs`: patch #1, the vendor carrier, and the trigger
  worked, but the kernel rejected `dirtyfrag.ko` or the module did not create
  its result marker. Check the kernel log with `dmesg` or `logcat` for
  `invalid module format`, `module_layout`, `vermagic`, `Unknown symbol`, or
  `CFI/UBSAN` errors. In that case the problem is the `.ko`, not the vendor
  library and not `ksud` yet.
- `Unknown symbol register_kprobe`, `Unknown symbol unregister_kprobe`, or
  `no symbol version for module_layout`: the bundled helper was built for a
  different kernel configuration or symbol table. Build
  `dirtyfrag-lkm/dirtyfrag.ko` against the device's exact kernel source,
  headers, configuration, compiler settings, and architecture. Matching only
  Android/KMI and `5.15` or `6.1` is not sufficient; if the kernel does not
  expose kprobes, the helper needs a different implementation.
- `***FAILED***: ksud exited with error` after a module-load marker: the
  module did initialize, but the staged loader could not find or run a
  compatible arm64 `ksud`. Select the matching KernelSU/ReSukiSU loader or a
  compatible custom file.
- Patch #2 succeeds but `ksud` fails: use a compatible arm64 `ksud` from the
  installed KernelSU/ReSukiSU manager, or select a custom loader in Settings.

## Exploit outline

The exploit uses crafted ESP traffic and a page-cache write primitive to place
helper code into mapped system files, trigger a privileged hook, and stage the
DirtyFrag helper module. The helper invokes the staged `ksud` loader. The app
restores its temporary library patches during cleanup.

This project builds on work from:

- DirtyFrag PoC and related code: <https://github.com/lsposed/lspromise>
- SELinux helper module work: <https://github.com/polygraphene/DFReroot>
- Unprivileged XFRM socket method: <https://github.com/combeng6th/DirtyInit>

## Build with GitHub Actions

This repository includes a manual GitHub Actions workflow at
`.github/workflows/android-build.yml`.

1. Push this repository to your GitHub account.
2. Open the repository's **Actions** tab.
3. Select **DirtyFrag Android CI Build**.
4. Choose **Run workflow**, enter the desired `versionName`, and start it.
5. When the run completes, open the run and download the
   `DirtyFrag-Release-arm64-v8a` artifact.

The workflow builds the release variant on an Ubuntu x86-64 runner using JDK
21, Android SDK 36, NDK 28.2.13676358, and CMake 3.22.1. It verifies that the
APK contains `lib/arm64-v8a/libexp.so` and that the library is an ELF64 AArch64
binary before uploading the APK. A successful build verifies packaging and
architecture only; it does not establish that the exploit or bundled kernel
modules are compatible with a particular device. Test only on devices you own
or are authorized to assess.


## ksud diagnostics / Chẩn đoán ksud (bilingual)

After an exploit attempt, the app now appends a private diagnostic section to the run log. It records the selected manager, Android/kernel versions, resolved `ksud` path, file metadata, manager package version when available, the exact `late-load --kmi` invocation, captured `ksud` stdout/stderr, and the exit code. The diagnostic file is stored in the app-private data directory as `ksud-diagnostics.log` and is copied into the in-app run log after the native routine returns. Labels are English/Vietnamese.

Sau mỗi lần chạy, ứng dụng bổ sung phần nhật ký chẩn đoán song ngữ: Root Manager được chọn, phiên bản Android/kernel, đường dẫn `ksud`, thông tin tệp, phiên bản ứng dụng Manager (nếu đọc được), lệnh `late-load --kmi`, stdout/stderr và mã thoát. Nhật ký được lưu trong thư mục dữ liệu riêng của ứng dụng (`ksud-diagnostics.log`) và hiển thị trong log của ứng dụng.

This change improves observability only; it does not change the exploit payload or claim that a failed `ksud` invocation is safe to retry. Review the device-specific output before another attempt.

Thay đổi này chỉ cải thiện khả năng chẩn đoán, không thay đổi payload exploit và không có nghĩa là có thể chạy lại an toàn khi `ksud` thất bại. Hãy kiểm tra log cụ thể của thiết bị trước khi thử lại.
