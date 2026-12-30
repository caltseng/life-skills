---
name: windows-android-emulator
description: Set up and troubleshoot an official Android emulator on Windows with evidence-based SDK discovery, boot readiness, keyboard and window checks. Use for authorized mobile-app exploration; preserve existing installs, AVD data and account boundaries.
---

# Windows Android emulator

Use official tools; preserve existing installations, AVD data and sign-ins.
These commands are templates, not authorization to install tools, change Windows
features or access accounts.

## Inspect the host

- Confirm the task, install location, download/storage budget and emulator lifetime.
- Check actual executables under `JAVA_HOME`, `ANDROID_HOME`, PATH and authorized
  install locations. Verify Java's version against the selected tools'
  requirements. Reuse a suitable SDK and AVD.
- Check virtualization and free CPU, memory and disk. Run
  `emulator.exe -accel-check` when available. If acceleration fails, report the
  result and get approval before changing BIOS or Windows features or rebooting.

## Install official tools if needed

1. Find `cmdline-tools;latest` in Google's
   [repository metadata](https://dl.google.com/android/repository/repository2-1.xml).
   Use the Windows archive's size and checksum; resolve its relative URL against
   Google's Android repository rather than pinning a release.
2. Get approval before accepting [SDK terms](https://developer.android.com/studio/terms)
   or downloading tools or images. Don't silently accept licenses.
3. Before extracting, verify the checksum. Use its declared algorithm, or SHA-1
   for this schema's untyped checksum. Stop on missing metadata, unsupported
   algorithms or mismatch. PowerShell XML checksum content can be a string or
   `.InnerText`.
4. Use a verified SDK root (commonly `$env:LOCALAPPDATA\Android\Sdk`). Place
   `bin` directly under `cmdline-tools\latest`. Prefer full executable paths;
   if needed set `ANDROID_HOME` and `ANDROID_SDK_ROOT` to that root for the current
   process only.
5. Check installed help: newer tools may ship `android.exe` and take one package
   per install call. If that syntax is supported, for example:

   ```powershell
   & $android --no-metrics "--sdk=$sdk" sdk install 'platform-tools'
   if ($LASTEXITCODE -ne 0) { throw 'platform-tools installation failed' }
   ```

   Use verified paths for `$android` and `$sdk`. Install `emulator` and the
   selected image, checking exit codes. Use `--no-metrics` where supported.

## Configure and launch the AVD

- Select a compatible image and device profile from installed tool listings. Use
  a Google Play image when needed; toggling `PlayStore.enabled` alone cannot add
  the store. Choose a noncolliding AVD name and use `avdmanager`'s documented help
  and create syntax. Never use `--force` or `-wipe-data`.
- Inspect the selected AVD's `config.ini`. Leave host headroom rather than fixing
  a universal CPU/RAM allocation. For host typing, set `hw.keyboard=yes` if
  needed, only while the AVD is stopped.
- Choose an even console port in the [supported range](https://developer.android.com/studio/run/emulator-commandline#common).
  Ensure both it and the next port (for ADB) are free. Use the matching serial
  for device commands. Use an authorized persistent launcher if the emulator
  must outlive the session. Record the AVD, PID and serial; avoid duplicate instances.

With the verified `$sdk` root, selected `$avd` name and unused `$port`:

```powershell
$emulator = Join-Path $sdk 'emulator\emulator.exe'
$adb = Join-Path $sdk 'platform-tools\adb.exe'
$serial = "emulator-$port"
$emulatorArguments = @('-avd', $avd, '-port', $port, '-gpu', 'auto')
```

Before launch, run `adb start-server` and check its exit code. In Windows
PowerShell 5.1, `$ErrorActionPreference='Stop'` can make benign native stderr
terminate the call. Scope any adjustment narrowly, retain diagnostics and
restore preferences.

## Verify boot, packages and interaction

Poll at modest intervals using one stopwatch (`$clock`, started before polling)
and one total budget in milliseconds (`$bootBudgetMs`). Initialize the
last-completed diagnostics once per polling run:

```powershell
$bootExitCode = $bootStdout = $bootStderr = $null
```

For each attempt, reset only the status and use the verified `$adb` path and
the `emulator-<port>` serial from above:

```powershell
$bootStatus = 'timeout'
if ($clock.Elapsed.TotalMilliseconds -lt $bootBudgetMs) {
    $probe = New-Object System.Diagnostics.Process
    $probe.StartInfo.FileName = $adb
    $probe.StartInfo.Arguments = "-s $serial shell getprop sys.boot_completed"
    $probe.StartInfo.UseShellExecute = $false
    $probe.StartInfo.CreateNoWindow = $true
    $probe.StartInfo.RedirectStandardOutput = $true
    $probe.StartInfo.RedirectStandardError = $true
    try {
        if (-not $probe.Start()) { throw 'Could not start the boot probe' }
        $stdout = $probe.StandardOutput.ReadToEndAsync()
        $stderr = $probe.StandardError.ReadToEndAsync()
        $remainingMs = [int][Math]::Floor($bootBudgetMs - $clock.Elapsed.TotalMilliseconds)
        if ($remainingMs -gt 0 -and $probe.WaitForExit($remainingMs)) {
            $remainingMs = [int][Math]::Floor($bootBudgetMs - $clock.Elapsed.TotalMilliseconds)
            if ($remainingMs -gt 0 -and
                [System.Threading.Tasks.Task]::WaitAll([System.Threading.Tasks.Task[]]@($stdout, $stderr), $remainingMs)) {
                $bootExitCode = $probe.ExitCode
                $bootStdout = $stdout.Result
                $bootStderr = $stderr.Result
                if ($clock.Elapsed.TotalMilliseconds -lt $bootBudgetMs) {
                    $bootStatus = 'not-ready'
                    if ($bootExitCode -eq 0 -and $bootStdout.Trim() -eq '1') {
                        $bootStatus = 'ready'
                    }
                }
            }
        } elseif (-not $probe.HasExited) {
            Stop-Process -InputObject $probe -ErrorAction Stop
        }
    } finally {
        $probe.Dispose()
    }
}
```

Stop polling on `ready` or `timeout`, and cap retry delays at the remaining
budget. On timeout, report the last completed probe's exit code, stdout and
stderr separately, if available. Stop only the timed-out client process, not
the ADB server or emulator. Confirm the intended serial is online with
`adb devices -l`. For Play Store presence, require a successful
`adb -s <serial> shell pm path <play-store-package>` and a `package:` path in stdout.

Check responsive navigation and system/app "isn't responding" dialogs separately
from boot. Verify focus and real host-keyboard entry in the intended field with
nonsensitive text; don't submit the form. Input-device detection, ADB injection
and synthetic typing don't confirm manual typing.

## Troubleshoot only the selected instance

- **Keyboard:** For hardware changes, shut down cleanly with
  `adb -s <serial> emu kill`, wait with a deadline for the identified QEMU PID,
  edit the stopped AVD and relaunch with `-no-snapshot-load`. Recheck boot,
  `hardware-qemu.ini` and `adb -s <serial> shell dumpsys input`, then test actual
  typing. Never kill processes by name.
- **Stalls:** Check current host CPU/memory headroom and guest load. If headroom
  is low, consider an authorized cold boot with fewer guest cores or less RAM.
  Bound settling time and recheck boot, navigation and typing after each change.
- **Off-screen window:** Match the QEMU window to the AVD/port before using its
  exact handle. Use `ShowWindow(SW_RESTORE)`, `GetWindowRect` and `SetWindowPos`
  to restore and move it (resize proportionally if needed) within the monitor's
  `System.Windows.Forms.Screen.WorkingArea`. Account for DPI and negative
  origins. Re-read the rectangle and confirm full containment; placement is not
  focus or visual confirmation.
- **Shortcut:** When requested, use `WScript.Shell.CreateShortcut` on the Desktop
  resolved by `[Environment]::GetFolderPath('Desktop')`. Set the verified emulator
  path and selected AVD arguments; don't overwrite unrelated shortcuts or embed
  credentials.

## Report each stage separately

Verify app publisher/package against an official listing. Leave sign-ins to the
user; opening a listing doesn't verify installation or usability. Prefer
official exports or documented APIs; keep captures, credentials and personal
data in an agreed private location outside Git.

Distinguish tooling installed, acceleration checked, Android booted, store
present, keyboard detected, window contained, user interaction confirmed, app
usable and export verified. For incomplete stages, report the last result and
the smallest concrete next step.
