# Data Flow & Sources: Where Does Everything Come From?

When building or customizing an installer UI, the most common beginner question is:
**"Should I read the app name, version, install directory, or disk space from `installer.config.json`, `tci.config.json`, or a Rust API call?"**

This page maps out the exact source of every value in your installer.

---

## The Golden Rule

1. **In Browser Preview (`bunx tci dev`):**
   There is no Rust window running, so your UI reads fallback defaults from `src/installer.config.json` plus simulated OS data from `MockInstallerDriver`.
2. **In the Real `Setup.exe` (`tci build` or `tci dev --tauri`):**
   Rust reads the **cryptographically signed `AppManifest`** embedded in the SFX footer and returns it inside `InstallerApi.getSystemInfo()` (`info.manifest` / `store.manifest`).
3. **Security Trust Boundary:**
   During real installation, security-critical fields (`appId`, `appName`, `executableName`, `hooks`, `certificates`, `urlSchemes`, `fileAssociations`) are **always enforced by Rust from the signed manifest**. Even if someone modifies the JavaScript UI, Rust ignores untrusted frontend overrides.

---

## Data Source Cheat Sheet

| Data You Want to Display in UI | Where It Comes From | Plain-English Explanation |
| --- | --- | --- |
| **App Name, Version, Publisher, EXE Name** | `store.manifest` (fallback: `src/installer.config.json`) | Uses `installer.config.json` at startup in browser dev; automatically replaced by the signed Rust `manifest` inside a real `Setup.exe`. |
| **Default Install Folder** (`C:\Users\...\AppData\Local\Programs\MyApp`) | `info.default_install_path` (`store.installPath`) | Calculated by Rust based on OS paths, `installMode` (`perUser` vs `perMachine`), or any pre-existing install location found in the Windows Registry. |
| **Install Type (`install` / `upgrade` / `repair` / `downgrade`)** | `info.action` (`store.action`) | Rust compares the installed version in the Registry against the package version so your Welcome screen can show **Upgrade** or **Repair** badges automatically. |
| **Currently Installed Version** | `info.existing_version` | Example: `"1.0.0"`. Show `"Upgrading v1.0.0 -> v1.2.0"` on your Welcome screen when present. |
| **Setup Mode vs Uninstaller Mode** | `info.is_uninstall_mode` (`store.isUninstallMode`) | Automatically `true` when launched via `uninstall.exe` or `--uninstall`. Render your Uninstall screen instead of Setup when `true`. |
| **Administrator Elevation Status** | `info.is_elevated` | Tells you whether the installer currently has Windows Administrator privileges. |
| **Is Selected Folder Valid / How Much Free Disk Space?** | `InstallerApi.validateInstallPath(path, reqBytes)` (`store.validation`) | Returns `{ is_valid, is_writable, has_enough_space, available_bytes, error_message }`. Called automatically whenever the user types or browses a path. |
| **Required Disk Space (Bytes)** | `manifest.uncompressedSizeBytes` | Computed automatically by `tci build` when compressing your application files. |
| **Is the App Currently Running?** | `InstallerApi.checkRunning(exe, dir)` (`store.runningProcesses`) | Returns `{ is_running, process_ids, process_names }` so you can prompt the user before overwriting locked `.exe`/`.dll` files. |
| **Live Progress (%, Current File, Speed MB/s, ETA)** | `onProgress` callback inside `startInstallation` (`store.progress`) | Streamed from Rust over a Tauri `Channel`: `percent`, `stage`, `current_file`, `files_completed`, `total_files`, `speed_bps`, `eta_seconds`. |
| **OS Locale & Right-to-Left Flag** | `info.locale` (`store.locale`, `store.t`, `store.isRtl`) | Automatically resolves built-in translations (`store.t`) and RTL direction. |
| **User Checkboxes** (Desktop shortcut, Start Menu, Auto-launch, Launch now, Purge user data) | UI Store State (`createInstallerStore`) | Controlled by user checkboxes; initialized from `manifest` defaults and passed to Rust inside `startInstallation(options)`. |

---

## `tci.config.json` vs `src/installer.config.json`

| File | Where It Lives | Purpose |
| --- | --- | --- |
| **`tci.config.json`** | Your project root | **Master build & security config.** Defines bundle ID, payload compression (`zstd`/`zip`), hooks, bundled certificates, Ed25519 / ML-DSA-65 signing keys, and Authenticode settings. `tci build` embeds this as the authoritative signed manifest. |
| **`src/installer.config.json`** | Inside `./installer/src/` | **Frontend fallback config.** Gives the UI app name, ID, version, and estimated byte size when previewing standalone in a web browser (`bunx tci dev`). |

---

## Screen Step Lifecycle (`step`)

The SDK store manages a deterministic state machine:

```mermaid
stateDiagram-v2
  [*] --> welcome: App opens (store.init)
  welcome --> license: Optional EULA screen
  welcome --> options: Customize / Next clicked
  welcome --> installing: Express Install (app closed)
  welcome --> running_warning: Express Install (app is open!)
  options --> welcome: Back clicked
  options --> installing: Install Now (app closed)
  options --> running_warning: Install Now (app is open!)
  running_warning --> installing: Close App & Continue
  running_warning --> options: Back clicked
  installing --> completed: 100% Finished
  installing --> cancelled: Cancel clicked (Auto Rollback)
  installing --> error: Error (UAC, Disk Full, Security)
  error --> options: Return to Options / Retry
```

> When `isUninstallMode === true`, the store switches to `uninstallStep`: `confirm` → (`running_warning`) → `uninstalling` → `completed` / `error`.
