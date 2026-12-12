---
name: windows-android-emulator
description: Set up and troubleshoot an official Android emulator on Windows with evidence-based SDK discovery, boot readiness, keyboard and window checks. Use for authorized mobile-app exploration; preserve existing installs, AVD data and account boundaries.
---

# Windows Android emulator

Use official Android tooling, verify each stage, and preserve the user's existing
environment and emulator data. This skill documents a workflow, not authorization
to install tools, accept licenses, change Windows features or access accounts.
Commands below are templates for an authorized setup, not commands to run merely
because this skill was installed or read.

## Establish scope and inspect before installing

- Confirm the intended app/task, installation destination, download/storage budget
  and whether a visible emulator must remain running after the session.
- Check actual executables and paths, not just directory names or environment
  variables. An Android Studio directory can exist without bundled Java; an
  `ANDROID_HOME` value can point to a missing SDK. Inspect `JAVA_HOME`, PATH and
  existing authorized tool locations before proposing another installation.
  Run the discovered Java executable's version command and check the selected
  tools' runtime requirements. Java 17 worked in one setup; it is not a permanent
  requirement for future command-line-tools releases.
- Inspect firmware virtualization, whether a hypervisor is present, and available
  disk and memory. Once available, run `emulator.exe -accel-check` to check the
  emulator's actual acceleration backend. Windows Hypervisor Platform reporting
  available and operational does not require speculative BIOS or Windows-feature
  changes. If unavailable, report the specific result and obtain authorization
  for any required system changes or reboot.
- Reuse a suitable existing SDK/AVD. Do not remove installations, reset environment
  variables, overwrite an AVD or kill other emulator instances to make setup easier.

## Acquire the official tools and install deliberately

1. Discover the current Windows command-line-tools archive from Google's
   [repository metadata](https://dl.google.com/android/repository/repository2-1.xml):
   find `remotePackage` with path `cmdline-tools;latest`, then its Windows archive,
   relative URL, size and checksum type/value. Resolve the archive URL against
   Google's Android repository URL; do not hardcode a release URL as timeless.
2. Obtain explicit approval before accepting the
   [Android SDK terms](https://developer.android.com/studio/terms) and downloading
   multiple GB of SDK/system images. Do not auto-accept every license silently.
   Leave Google and app account sign-ins to the user.
3. Download from the official source and verify the archive using the checksum
   algorithm specified by that metadata before extraction. A historical archive
   used SHA1; this checks consistency with the HTTPS metadata, not an independent
   signature. In PowerShell XML, checksum content may be a string or an XML node's
   `.InnerText`, not a `'#text'` property. Require a nonempty digest and a match;
   stop on missing metadata, unsupported algorithms or mismatch.
4. A conventional per-user SDK root is:

   ```powershell
   $sdk = Join-Path $env:LOCALAPPDATA 'Android\Sdk'
   ```

   Inspect the extracted layout before placing tools under the SDK's
   `cmdline-tools\latest` directory; avoid an accidental extra `cmdline-tools`
   nesting level. Prefer full executable paths. If discovery needs `ANDROID_HOME`
   and `ANDROID_SDK_ROOT`, set both to the same verified root in the current
   process only. Do not silently change persistent user/machine environment values.
5. Inspect the installed tools and their help before choosing syntax. One observed
   release shipped `android.exe`, not `android.bat`; `sdkmanager.bat --version`
   delegated to a newer CLI and printed deprecation notices. The newer CLI accepted
   one package per install call:

   ```powershell
   $android = Join-Path $sdk 'cmdline-tools\latest\bin\android.exe'
   & $android --no-metrics "--sdk=$sdk" sdk install 'platform-tools'
   if ($LASTEXITCODE -ne 0) { throw 'platform-tools installation failed' }
   ```

   After confirming that syntax in the installed help, install `emulator` and the
   selected system image separately, checking each exit code. Use `--no-metrics`
   for that CLI's subsequent calls where supported; it does not retroactively
   disable collection by earlier invocations. Do not assume legacy/new flags are
   interchangeable.

## Create and inspect an AVD

Select an image supported by the host and the intended app. A **version-specific
example**, not a universal default, is
`system-images;android-35;google_apis_playstore;x86_64` with device profile `pixel_6`.
Use available package/device listings to select current identifiers. Prefer a
Google Play image when the authorized workflow needs the Play Store.

Legacy `avdmanager.bat` remained available alongside the newer installer in the
observed setup. After listing existing AVDs and choosing a new, noncolliding name:

```powershell
$avdmanager = Join-Path $sdk 'cmdline-tools\latest\bin\avdmanager.bat'
$avd = 'ExamplePhone'
$image = 'system-images;android-35;google_apis_playstore;x86_64'
'no' | & $avdmanager create avd -n $avd -k $image -d 'pixel_6'
if ($LASTEXITCODE -ne 0) { throw 'AVD creation failed' }
```

Do not use `--force` for a new AVD. In the observed version,
`create avd --help` failed; use documented global help placement or the installed
tool's appropriate help syntax instead of interpreting that failure as a broken SDK.

Inspect the generated AVD's actual `config.ini` location. A Play Store image once
generated `PlayStore.enabled=no`; it was changed to `yes`, and the Play Store
package was subsequently confirmed installed. This does not establish that the
flag change was necessary. The flag alone does not install the Play Store or
convert a non-Play image. Do not prescribe a blanket `hw.ramSize=4G` or core count:
check current free host memory, CPU utilization and competing workloads before
launch and again during stalls, leaving headroom for Windows and other processes.
A guest can boot with an allocation that still produces an unusable UI under
contention; more guest resources are not automatically better. For host keyboard input,
inspect `hw.keyboard` and set it to `yes` if needed. Modify only the selected AVD,
while it is stopped.

## Launch persistently and verify readiness

Check existing instances and select an unused emulator port; `5580` below is only
an example. Keep the matching serial explicit on every ADB operation:

```powershell
$emulator = Join-Path $sdk 'emulator\emulator.exe'
$adb = Join-Path $sdk 'platform-tools\adb.exe'
$serial = 'emulator-5580'
# Pass these arguments to the execution host's persistent process launcher.
$emulatorArguments = @('-avd', $avd, '-port', '5580', '-no-audio',
                       '-no-boot-anim', '-gpu', 'auto')
```

Use the execution host's detached/long-lived process facility when the emulator
must survive the agent returning. A short-lived attached command may kill it at
session shutdown. Record the exact process/AVD/serial for later operations; avoid
duplicate launches. Do not use `-wipe-data`.

Start ADB explicitly and check its native exit code. Under Windows PowerShell 5.1,
`$ErrorActionPreference='Stop'` can turn benign native stderr from ADB daemon startup
into a terminating `NativeCommandError`. Use a narrowly scoped native-command
invocation strategy that retains stderr and checks exit codes without treating
every stderr message as failure. Restore any temporary preference afterward.
Do not discard all stderr or hide genuine startup failures.

Cold boot may take several minutes; ADB can initially report `offline`. A launched
window, a running process or an ADB connection alone is not Android readiness.
Poll with a finite deadline and modest interval:

```powershell
& $adb -s $serial shell getprop sys.boot_completed
$bootExitCode = $LASTEXITCODE
```

For each probe, capture stdout separately from stderr, and require **both** exit
code zero and trimmed stdout equal to `1`. Report a timeout with the last observed
state rather than returning success; do not poll forever. Then inspect:

```powershell
& $adb devices -l
& $adb -s $serial shell pm path com.android.vending
```

Require the intended serial to be online and the package query to succeed with a
package path before claiming the Play Store is installed. This still does not
prove a healthy UI, store sign-in, target-app installation or the user's task works.
Responsive ADB and `sys.boot_completed=1` can coexist with a frozen Android UI.
Separately check for system/app "isn't responding" dialogs, responsive navigation
and actual host-keyboard text entry in the intended field using nonsensitive text.
Do not treat input-device detection or programmatic text injection as a substitute
for the host-keyboard test.

## Troubleshoot only the selected instance

**Host keyboard:** If `hw.keyboard=no`, change it to `yes` while the AVD is stopped.
For a running instance, request a clean shutdown with
`adb -s <serial> emu kill`, wait with a deadline for only that AVD's identified QEMU
PID to exit, then relaunch with `-no-snapshot-load` to apply the changed hardware
without loading the old snapshot. This is not `-wipe-data`; preserve apps/sign-ins.
Recheck boot readiness, then inspect the effective `hardware-qemu.ini` and
`adb -s <serial> shell dumpsys input`. In the observed setup these showed
`hw.keyboard = true` and a built-in AT Translated Set2 keyboard after restart.
That verified configuration/device detection only: a subsequent human typing
attempt failed while Android displayed `Process system isn't responding` over
sign-in and a stylus-handwriting tutorial. Do not diagnose this as only a missing
keyboard device or claim successful typing from the configuration checks.

After navigation recovered, foreground focus was verified and
`System.Windows.Forms.SendKeys.SendWait` entered diagnostic text through the host
input path, confirmed visually without an ANR during that short test.
`WScript.Shell.SendKeys` alone had not entered text reliably; failure of one
synthetic host-input method does not prove a guest field or keyboard-device fault.
ADB text entry had also worked, but tests a different path. Use nonsensitive text,
verify actual insertion and focus, and avoid submitting forms. A successful
synthetic host-input test is not confirmation of manual physical-keyboard typing
or sustained UI health.

**UI stalls and resource contention:** Inspect current host headroom and guest
load as well as the visible UI; boot-time checks can become stale. The observed
stall coincided with saturated host CPU, low free host memory and high guest CPU
largely in kernel time. This supports investigating contention, not a proven root
cause. Lowering live render resolution/density and hiding the software keyboard
with a physical keyboard did not fix that freeze. Disabling
`stylus_handwriting_enabled` and dismissing the tutorial did not establish recovery
either; do not present these as proven remedies or automatically change secure
settings for a typing complaint.

An authorized, data-preserving cold boot with fewer guest cores and less RAM may
be a proportionate mitigation when host headroom is low. A change from four cores
and 4 GB to two cores and 2 GB initially still showed a System UI ANR. After allowing
startup services to settle and reopening the Play Store, navigation and the short
host-input test above succeeded. The retained AVD configuration and desktop shortcut
used two cores/2 GB, with guest size 720x1600 and density 280. These are historical
settings, not universal recommendations or proof that allocation changes alone
fixed recurring stalls. Other concurrent host workloads were substantial; no
unrelated processes were stopped. Keep any settling wait bounded, record each
change, and recheck boot, UI responsiveness and typing rather than accumulating
speculative tuning or claiming sustained recovery from one short test.

**Off-screen window:** Identify the target QEMU window using its AVD name and port,
then operate on that exact PID/window handle. Inspect the intended monitor's
`System.Windows.Forms.Screen.WorkingArea`, which excludes reserved desktop space.
An authorized Windows remedy can restore the window with `ShowWindow(SW_RESTORE)`,
read `GetWindowRect`, proportionally shrink if necessary, and move it inside the
working area with margins using `SetWindowPos`. A foreground request may be denied
by Windows; do not equate it with focus. Account for negative multi-monitor origins
and coordinate/DPI virtualization: compare rectangles in a consistent coordinate
space. Re-read the window rectangle and require full containment. This programmatic
placement check succeeded in the observed setup; user visual confirmation remains
a separate check. Never kill processes by name to reposition a window.

**Persistent shortcut:** When requested, use `WScript.Shell.CreateShortcut` with
the verified `emulator.exe` as `TargetPath` and the selected AVD's launch arguments.
Resolve the desktop with `[Environment]::GetFolderPath('Desktop')`; do not assume
`USERPROFILE\Desktop`, since Desktop can be redirected or backed by OneDrive.
Do not overwrite a different shortcut or embed credentials.

## Keep app exploration and export claims separate

Verify the intended app's publisher/package from an official listing before
opening it. An observed Wodify listing was package `com.wodify.client.prd` at
<https://play.google.com/store/apps/details?id=com.wodify.client.prd>.
For a verified package, a store deep link can be opened with:

```powershell
$package = 'com.wodify.client.prd'
& $adb -s $serial shell am start -a android.intent.action.VIEW `
    -d "market://details?id=$package" -p com.android.vending
```

Check the result and foreground activity. In the observed workflow the store opened
its unauthenticated sign-in activity; Wodify installation, sign-in and emulator
compatibility were **not** verified. Do not infer completion from opening a listing.

For data portability, prefer an official export or documented API first. Consider
own-account authorized mobile API observation only where permitted, with UI
automation/OCR as a fallback and its accuracy limits stated. An emulator alone
does not decrypt TLS; modern apps may reject user CA certificates, use certificate
pinning or restrict emulators. Do not promise bypasses or invent working endpoints.
No proxy, certificates, interception, Appium or export was configured or verified
by this setup. Each requires its own authorized scope and evidence.

Keep tokens, captures, account details and exported personal data local in an
agreed private location outside Git. Reports should distinguish tooling installed,
acceleration checked, Android booted, store present, keyboard detected, window
contained, user interaction confirmed, app usable and export verified. Record
the last observed state and smallest concrete next step for any incomplete stage.
