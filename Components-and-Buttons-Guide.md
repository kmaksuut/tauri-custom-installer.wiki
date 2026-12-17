# Components & Buttons Guide (Zero-Guesswork Reference)

This page explains **every screen, every UI control, and exactly what happens behind the scenes when each button is clicked**. Even if you write a brand-new installer UI from scratch, wiring your buttons to these exact actions ensures full safety and feature parity.

---

## 1. Custom Window Title Bar (`TitleBar`)

TCI windows are frameless (`decorations: false` in `tauri.conf.json`) so you can style rounded corners, transparent borders, or WebGL backgrounds. That means your UI provides the drag bar and window buttons.

| Control | Purpose | Exact Wiring | Common Mistake to Avoid |
| --- | --- | --- | --- |
| **Header Drag Bar** | Lets the user drag the window around the screen. | Add the `data-tauri-drag-region` HTML attribute to the bar container. | Do **not** wrap clickable buttons inside `pointer-events-none`; keep buttons as siblings inside the bar. |
| **Window Title** | Shows setup vs uninstall context. | `{isUninstallMode ? \`${appName} Uninstaller\` : \`${appName} Setup\`}` | — |
| **Minimize (`─`)** | Minimizes the native window to the taskbar. | `onClick={minimize}` (calls `InstallerApi.minimizeInstaller()`) | — |
| **Close (`✕`)** | Safely closes the installer. **If installation is running, automatically cancels and rolls back first!** | `onClick={exit}` (calls `InstallerApi.exitInstaller()`) | Never use `window.close()` directly; use `exit()` so in-progress transactions roll back cleanly. |

---

## 2. Welcome Screen (`WelcomeStep`)

The landing screen shown right after `store.init()` loads system metadata.

### What to Display
- `manifest.appName`, `manifest.version`, `manifest.publisher`
- Optional Upgrade/Repair pill: check `action === 'upgrade'` (with `systemInfo?.existing_version`) or `action === 'repair'`
- Optional License Terms viewer: check `manifest.licenseText`

### Buttons & Actions
1. **"Customize" / "Next" / "Advanced Options" Button:**
   - **Action:** `() => setStep('options')`
   - **Behind the scenes:**Pure UI transition—does not touch disk. (If you add a custom `'license'` screen first, transition `'welcome'` → `'license'` → `'options'`.)
2. **"Install Now" / "Express Install" Button:**
   - **Action:** `() => startInstall()`
   - **Behind the scenes:**
     1. Validates the default install directory.
     2. Calls `InstallerApi.checkRunning(...)` to see if the target app is open.
     3. If running → switches to `step = 'running_warning'`.
     4. If closed → switches to `step = 'installing'` and starts extraction.

---

## 3. Options / Destination Screen (`OptionsStep`)

Lets the user pick where the app goes and which shortcuts/startup hooks are created.

### Controls & Actions
1. **Folder Text Input (`installPath`):**
   - **Value:** `installPath`
   - **On change:** `(e) => setInstallPath(e.target.value)`
   - **Behind the scenes:** Immediately calls Rust `validateInstallPath` and updates `validation` (`is_valid`, `available_bytes`, `error_message`), blocking system paths like `C:\Windows`.
2. **"Browse..." Button:**
   - **Action:** `browseInstallPath()`
   - **Behind the scenes:** Opens the native Windows folder dialog (`IFileOpenDialog`). If the user picks `D:\Apps`, Rust normalizes it to `D:\Apps\<AppName>` automatically and re-runs validation.
3. **Install Scope Switcher (Optional — when `manifest.installMode === 'both'`):**
   - **Action:** `setInstallScope('perUser' | 'perMachine')`
   - **Behind the scenes:** Switches between `%LOCALAPPDATA%\Programs\<AppName>` and `Program Files\<AppName>` (requiring UAC admin).
4. **Disk Capacity Indicator:**
   - Display free disk space (`validation.available_bytes`) vs required space (`manifest.uncompressedSizeBytes`) and render `validation.error_message` when `validation.is_valid === false`.
5. **Checkboxes / Switches:**
   - Desktop Shortcut: `createDesktopShortcut` / `setCreateDesktopShortcut(!val)`
   - Start Menu Shortcut: `createStartMenuShortcut` / `setCreateStartMenuShortcut(!val)`
   - Launch on Windows Startup: `autoLaunchOnStartup` / `setAutoLaunchOnStartup(!val)`
   - Add to `PATH` (optional): `addToPath` / `setAddToPath(!val)`
6. **"Back" Button:** `() => setStep('welcome')`
7. **"Install Now" Button:**
   - **Must set:** `disabled={Boolean(validation && !validation.is_valid)}`
   - **Action:** `startInstall()`

---

## 4. Running Process Warning (`RunningWarningStep`)

Shown automatically when `startInstall()` detects an active instance of your app inside the install folder.

- **Display:** `runningProcesses.process_names` / `runningProcesses.process_ids`.
- **"Close App & Continue" Button:**
  - **Action:** `terminateRunningAndInstall()`
  - **Behind the scenes:** Rust (`close_running_app_processes_strict`) opens process handles, verifies both executable path (contained inside the target install dir) and creation timestamp (`GetProcessTimes` anti-PID-reuse check), terminates the app safely, and immediately begins installation.
- **"Back" / "Cancel" Button:** `() => setStep('options')` or `exit()`.

---

## 5. Installing Progress Screen (`InstallingStep`)

Live installation telemetry view (`step === 'installing'`).

### What to Display (`progress` object)
- **Percent:** `Math.round(progress.percent)` (drives progress bar width `0%`–`100%`)
- **Stage label (`progress.stage`):**
  - `'verifying'` → Verifying cryptographic package signature & SHA-256
  - `'extracting'` → Streaming files (`progress.current_file`)
  - `'creating_shortcuts'` → Native Win32 `.lnk` creation
  - `'registering'` → Registry entries, certificates, `uninstall.exe`
  - `'finished'` → Transaction committed!
- **Telemetry:** Speed (`(progress.speed_bps / 1048576).toFixed(1) MB/s`), ETA (`progress.eta_seconds`), and file counter (`progress.files_completed`).

### "Cancel" Button
- **Action:** `cancelInstall()`
- **Behind the scenes:** Signals Rust (`request_cancel()`). Rust aborts safely, deletes newly written files, **restores every overwritten file from `.tci-backup` / `.tci-tx-backup`**, reverts Registry snapshots & hooks, and sends `CANCELLED:...` so the UI lands cleanly on `step = 'cancelled'`.

---

## 6. Completed Screen (`CompletedStep`)

Shown after the unified `InstallTransaction` commits cleanly (`step === 'completed'`).

1. **"Launch App Now" Checkbox / Toggle:**
   - Bound to `launchAfterInstall` / `setLaunchAfterInstall(val)`.
2. **"Finish" Button (Important Async Rule!):**
   - With `useInstaller`:
     ```tsx
     onFinish={launchAfterInstall ? launchApp : exit}
     ```
   - `store.launchApp()` already `await`s `InstallerApi.launchInstalledApp()` before calling `InstallerApi.exitInstaller()`.
   - If you use `InstallerApi` directly (as in Svelte/Vue/Vanilla), **always `await` launch before `exitInstaller()`**:
     ```ts
     if (launchAfter) {
       await InstallerApi.launchInstalledApp();
     }
     await InstallerApi.exitInstaller();
     ```

---

## 7. Error / Cancelled Screen & One-Click UAC Button

When installation fails or is cancelled (`step === 'error' || step === 'cancelled'`):

- Show `errorMessage` and `structuredError?.code`.
- **Automatic UAC Elevation Button:** Whenever `structuredError?.code === 'ELEVATION_REQUIRED'` (for example, installing into `Program Files` without Admin rights), offer a button that triggers Windows UAC:
  ```tsx
  {structuredError?.code === 'ELEVATION_REQUIRED' && (
    <button
      onClick={async () => {
        await InstallerApi.requestElevation();
        await exit();
      }}
    >
      Restart as Administrator (UAC)
    </button>
  )}
  ```
- **"Return to Options" Button:** `() => setStep('options')`
- **"Exit" Button:** `exit()`

---

## 8. Uninstaller Screen (`UninstallView`)

When `isUninstallMode === true` (launched from Windows **Installed Apps** or `uninstall.exe`), render the uninstall flow (`useUninstall` hook in React or `store.startUninstall()`):

- **`step === 'confirm'`:** Shows app icon/name + **"Delete user settings and cache"** (`purgeUserData`) toggle + **Cancel** (`exit()`) + **Uninstall** (`startUninstall()`).
- **`step === 'running_warning'`:** Shows **Close & Uninstall** (`terminateRunningAndUninstall()`).
- **`step === 'uninstalling'`:** Progress bar driven by `progress.percent` and `progress.message`.
- **`step === 'completed'` / `'error'`:** Result summary + **Close** (`exit()`).

---

## 9. Passing Onboarding Choices to Your App (`onboardingData`)

Want to ask the user for a workspace path, theme, or telemetry choice during setup and hand it to your app on first launch?

1. Pass `onboarding_data: { theme: 'dark', workspace: 'D:\\Projects' }` to `InstallerApi.startInstallation(...)`.
2. Rust writes it atomically to `<install_dir>\.tci\onboarding.json`.
3. When the user clicks **Finish**, Rust launches your app with `--tci-onboarding="C:\...\MyApp\.tci\onboarding.json"`!
