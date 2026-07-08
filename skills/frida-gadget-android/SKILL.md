---
name: frida-gadget-android
description: Inject Frida Gadget into Android APKs for dynamic instrumentation without a rooted device. Use when Codex or Claude needs to patch Java, Kotlin, or Flutter Android APKs with Frida Gadget, choose between objection and manual apktool/smali injection, handle ABI coverage, rebuild and sign APKs, or troubleshoot gadget loading and attach issues.
---

# Frida Gadget Android Setup

Inject Frida Gadget into an Android APK (Java/Kotlin or Flutter) for dynamic instrumentation without a rooted device. Output is a ready-to-use patched APK — no device connection required during patching.

> **Living skill:** During execution, if you discover a new failure mode, a working technique not covered here, an edge case, or a better approach — ask the user: *"I found something worth adding to the skill — want me to update it?"* If yes, update this `SKILL.md` file immediately.

---

## Prerequisites

Verify these are installed before starting:

```bash
frida --version          # pip install frida-tools
objection --version      # pip install objection
apktool --version        # https://apktool.org
java -version            # required by uber-apk-signer and apktool
uber-apk-signer --help   # globally installed, or use: java -jar uber-apk-signer-1.3.0.jar
```

Check which ABIs the APK ships (no decompile needed):
```bash
unzip -l target.apk | grep "lib/"
# Example: lib/arm64-v8a/  lib/armeabi-v7a/
```

If the APK has **no `lib/` folder** (pure Java app), note that — handled in Step 2.

Download the gadget for **every ABI present** from https://github.com/frida/frida/releases

Pattern: `frida-gadget-<version>-android-<arch>.so.xz` → decompress with `xz -d`

| APK lib folder   | Frida release arch    |
|------------------|-----------------------|
| `arm64-v8a`      | `android-arm64`       |
| `armeabi-v7a`    | `android-arm`         |
| `x86_64`         | `android-x86_64`      |
| `x86`            | `android-x86`         |

> **Version alignment:** always match frida-tools, gadget, and frida-server versions.
> `pip show frida | grep Version` → download the same version from GitHub releases.

---

## Approach 1 — objection patchapk (fast path)

Use this when you want a working patched APK quickly. objection handles decompile, gadget injection, repack, and signing in one command.

```bash
# Basic patch (uses bundled gadget version)
objection patchapk --source target.apk

# Specify gadget version to match frida-tools
objection patchapk --source target.apk --gadget-version 16.x.x

# For 32-bit devices
objection patchapk --source target.apk --architecture armeabi-v7a
```

Output: `target.objection.apk` — already signed with a debug cert.

Re-sign with uber-apk-signer:
```bash
uber-apk-signer --apks target.objection.apk --out ./signed/
# or: java -jar uber-apk-signer-1.3.0.jar --apks target.objection.apk --out ./signed/
```

Final APK: `signed/target.objection-aligned-debugSigned.apk`

Verify gadget is present in the output:
```bash
unzip -l signed/target.objection-aligned-debugSigned.apk | grep frida
```

**If objection fails or the app crashes** — proceed to Approach 2 (manual injection).

---

## Approach 2 — Manual apktool + smali injection

Use when objection fails, you need fine-grained control over the injection point, or the app crashes after objection patching.

### Step 1 — Decompile

```bash
apktool d target.apk -o target_decoded --no-res
# --no-res skips resource decoding (faster, avoids res decode errors)
# Remove --no-res if you need to modify resources/manifest
```

**Check `extractNativeLibs` in `target_decoded/AndroidManifest.xml`:**
```xml
<application android:extractNativeLibs="false" ...>
```
If `false`, the system won't extract `.so` files to disk — gadget will never load. Change it to `"true"`:
```xml
<application android:extractNativeLibs="true" ...>
```

**If the APK has no `lib/` folder** (pure Java app):
```bash
mkdir -p target_decoded/lib/arm64-v8a
# Add for every ABI you want to support
```
Also ensure `extractNativeLibs="true"` is set in the manifest (add the attribute if missing).

### Step 2 — Place Gadget and Config for every ABI

Copy gadget into every ABI folder present:
```bash
cp frida-gadget-android-arm64.so   target_decoded/lib/arm64-v8a/libfrida-gadget.so
cp frida-gadget-android-arm.so     target_decoded/lib/armeabi-v7a/libfrida-gadget.so
cp frida-gadget-android-x86_64.so  target_decoded/lib/x86_64/libfrida-gadget.so
cp frida-gadget-android-x86.so     target_decoded/lib/x86/libfrida-gadget.so
# Only copy for folders that exist
```

Create `libfrida-gadget.config.so` (must use `.so` extension so apktool includes it):
```json
{
  "interaction": {
    "type": "listen",
    "address": "127.0.0.1",
    "port": 27042,
    "on_port_conflict": "pick-next",
    "on_load": "resume"
  }
}
```

> **`on_load: resume`** — app starts immediately; attach frida after launch.
> **`on_load: wait`** — app pauses at startup until frida attaches. Use this when hooking SSL pinning, root checks, or anything that runs at init time.

Copy config into every ABI folder alongside the gadget:
```bash
cp libfrida-gadget.config.so target_decoded/lib/arm64-v8a/libfrida-gadget.config.so
cp libfrida-gadget.config.so target_decoded/lib/armeabi-v7a/libfrida-gadget.config.so
cp libfrida-gadget.config.so target_decoded/lib/x86_64/libfrida-gadget.config.so
# Only for folders that exist
```

### Step 3 — Find the injection target

No single injection point works for every app. Use this priority order — start from the top and move down if one doesn't work.

**Find the Application class first** (preferred injection target):
```bash
grep -r "android:name" target_decoded/AndroidManifest.xml | grep "application"
# Example: android:name="com.example.MyApp"
```
Map to smali: `com.example.MyApp` → `target_decoded/smali/com/example/MyApp.smali`

**Find the launcher Activity** (fallback):
```bash
grep -A5 "android.intent.action.MAIN" target_decoded/AndroidManifest.xml
# Look for android:name on the enclosing <activity> tag
```

> **Multi-dex:** if the class isn't in `smali/`, check `smali_classes2/`, `smali_classes3/`, etc.

### Step 4 — Inject System.loadLibrary (try in order)

No single method works for all apps. Try each injection point in order, rebuild and test after each. Ask the user after each attempt whether the gadget loaded.

---

#### Injection Point 1 — Application class `<clinit>` (static initializer)

Earliest possible load — fires before any instance is created.

If a `<clinit>` already exists, insert the two lines at the top of its body (after `.locals`).
If no `<clinit>` exists, add the full block before the first `.method`:

```smali
.method static constructor <clinit>()V
    .locals 1

    const-string v0, "frida-gadget"
    invoke-static {v0}, Ljava/lang/System;->loadLibrary(Ljava/lang/String;)V

    return-void
.end method
```

---

#### Injection Point 2 — Application class `attachBaseContext`

Fires before `onCreate`, reliable for MultiDex apps and apps with early context setup.

If `attachBaseContext` exists, insert the two lines at the top after `.locals`.
If it doesn't exist, add the full method:

```smali
.method protected attachBaseContext(Landroid/content/Context;)V
    .locals 1

    const-string v0, "frida-gadget"
    invoke-static {v0}, Ljava/lang/System;->loadLibrary(Ljava/lang/String;)V

    invoke-super {p0, p1}, Landroid/app/Application;->attachBaseContext(Landroid/content/Context;)V

    return-void
.end method
```

---

#### Injection Point 3 — Application class `onCreate`

Standard hook point. Works for most apps that don't have early native init.

Find `onCreate` in the Application smali and insert at the top after `.locals`:
```smali
const-string v0, "frida-gadget"
invoke-static {v0}, Ljava/lang/System;->loadLibrary(Ljava/lang/String;)V
```

---

#### Injection Point 4 — Launcher Activity `<clinit>`

Use when the Application class is obfuscated, missing, or modifications to it cause crashes.

Same pattern as Injection Point 1, but in the launcher Activity smali file.

---

#### Injection Point 5 — Launcher Activity `onCreate`

Last resort. Insert at the top of `onCreate` after `.locals`:
```smali
const-string v0, "frida-gadget"
invoke-static {v0}, Ljava/lang/System;->loadLibrary(Ljava/lang/String;)V
```

---

> **`.locals` note:** every method must declare enough local registers. If you add `v0` and the method already uses all declared locals, increment `.locals N` by 1. Build error `unknown register name v0` means this.

### Step 5 — Rebuild and sign

```bash
apktool b target_decoded -o target_patched.apk
# If build fails on resources, add: --use-aapt2

uber-apk-signer --apks target_patched.apk --out ./signed/
# or: java -jar uber-apk-signer-1.3.0.jar --apks target_patched.apk --out ./signed/
```

Verify gadget and config are present in the output APK:
```bash
unzip -l signed/target_patched-aligned-debugSigned.apk | grep frida
# Should show libfrida-gadget.so and libfrida-gadget.config.so for each ABI
```

Final APK: `signed/target_patched-aligned-debugSigned.apk`

### Step 6 — Test and iterate

Install the patched APK and launch the app. Then ask the user:

> **"Did the app start successfully and can frida attach?"**

**If yes:** done. Connect with frida:
```bash
# With on_load: resume (app already running)
frida -U -n "App Name"
frida -U com.package.name

# With on_load: wait (app paused at startup)
frida -U -f com.package.name
```

**If no (app crashes or gadget doesn't load):**
1. Undo the current smali injection (revert the edited file to its original state)
2. Move to the next injection point in Step 4
3. Rebuild, sign, and test again
4. Repeat until one works

---

## Flutter-Specific Notes

Flutter apps load `libflutter.so` and `libapp.so`. The gadget must load before Dart VM initializes.

### With objection (preferred)

```bash
objection patchapk --source flutter_app.apk --gadget-version 16.x.x
```

objection detects Flutter and handles load order automatically.

### Manual Flutter injection

1. Follow Approach 2 steps 1–5 above.
2. Check for `extractNativeLibs="false"` in the manifest — Flutter apps commonly set this. Change to `"true"`.
3. For the injection point, search for `FlutterApplication` or the custom Application class:
   ```bash
   grep -r "FlutterActivity\|FlutterApplication" target_decoded/smali* --include="*.smali" -l
   ```
4. Start with Injection Point 2 (`attachBaseContext`) — this fires before Flutter engine init. Fall back through the order if it doesn't work.

---

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| App crashes immediately, no gadget log | Arch mismatch or extractNativeLibs=false | Check `lib/` folders, set `extractNativeLibs="true"` in manifest |
| Gadget missing for an ABI | Partial gadget coverage | `unzip -l target.apk \| grep lib/` and copy gadget for each folder |
| Gadget loads but nothing hooks | Wrong `on_load` mode | Use `on_load: wait` for startup hooks |
| `apktool b` fails | Resource decode issue | Add `--use-aapt2` to build command |
| smali build error: unknown register | `.locals` count too low | Increment `.locals N` by 1 in the injected method |
| objection patchapk hangs | Large APK | Add `--skip-resources` flag |
| Frida version mismatch | frida-tools vs gadget differ | Pin both: `pip install frida==16.x.x` + same version gadget |
| Flutter app crashes, no gadget log | Load order issue | Use `attachBaseContext` injection, not Activity |
| App starts but frida can't attach | Port conflict | Config uses `pick-next` — check which port gadget picked in logcat |

---

## Quick Reference

```bash
# Check ABIs without decompiling
unzip -l target.apk | grep "lib/"

# Approach 1 — objection
objection patchapk --source app.apk --gadget-version 16.x.x
uber-apk-signer --apks app.objection.apk --out ./signed/
unzip -l signed/*.apk | grep frida   # verify gadget present

# Approach 2 — manual
apktool d target.apk -o target_decoded --no-res
# → check extractNativeLibs in AndroidManifest.xml
# → copy libfrida-gadget.so + libfrida-gadget.config.so into every lib/<abi>/
# → inject System.loadLibrary in smali (try injection points 1→5 until one works)
apktool b target_decoded -o target_patched.apk
uber-apk-signer --apks target_patched.apk --out ./signed/
unzip -l signed/*.apk | grep frida   # verify gadget + config present

# Connect (on_load: resume)
frida -U com.package.name
# Connect (on_load: wait)
frida -U -f com.package.name
```
