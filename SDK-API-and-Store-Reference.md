# SDK, API & Store Reference

`@tauri-custom-installer/client` is the single bridge between your frontend UI and the hardened Rust backend. In browser preview (`bunx tci dev`), it automatically switches to `MockInstallerDriver`; inside a compiled `Setup.exe` or `tci dev --tauri`, it calls native Tauri v2 commands.

---

## 1. `InstallerApi` (Direct Command Bridge)

| Method | Signature / Parameters | What It Does |
| --- | --- | --- |
| `getSystemInfo` | `(appName?, appId?, requiredBytes?) => Promise<SystemInfo>` | Called on startup. Returns signed `manifest`, `default_install_path`, `program_files_path`, `available_space_bytes`, `is_elevated`, `is_already_installed`, `existing_version`, `action`, `is_uninstall_mode`, `is_passive_mode`, `locale`, and `webview2_version`. |
| `validateInstallPath` | `(path: string, requiredBytes?: number) => Promise<PathValidation>` | Checks if the folder is writable, has enough free space, and is not on the Windows dangerous system path deny-list (`C:\Windows`, drive roots, etc.). |
| `selectFolder` | `(initialPath?, appName?) => Promise<string \| null>` | Opens the native Win32 `IFileOpenDialog` picker and appends `<appName>` to the chosen parent folder when appropriate. |
| `checkRunning` | `(executableName?, installDir?) => Promise<RunningProcessInfo>` | Checks if the target executable is running inside the install directory (`{ is_running, process_ids, process_names }`). |
| `killRunning` | `(pids?, executableName?, installDir?) => Promise<void>` | Safely closes running app instances strictly inside the verified installation directory (checking full image path + `GetProcessTimes` anti-PID-reuse timestamps). |
| `startInstallation` | `(options: InstallOptions, onProgress) => Promise<void>` | Executes the full atomic install transaction (pre-hooks, archive streaming, stripped `uninstall.exe`, shortcuts, Registry snapshot, certificates, post-hooks) and streams live `InstallProgress` frames. Rolls back everything automatically on error or cancel. |
| `cancelInstallation` | `() => Promise<void>` | Requests clean cancellation at the next safe checkpoint and triggers full LIFO rollback. |
| `launchInstalledApp` | `(executablePath?) => Promise<void>` | Launches the installed executable resolved by Rust from verified install state + `--tci-onboarding=...` if onboarding JSON was saved. |
| `openExternalUrl` | `(url: string) => Promise<void>` | Validates `http://` / `https://` URL (blocking control chars/quotes) and opens it via native `ShellExecuteW`. |
| `startUninstallation` | `(options: UninstallOptions, appName?, exeName?, onProgress?) => Promise<void>` | Verifies directory ownership (`.tci/manifest.json`), stops running instances, removes tracked files/shortcuts/Registry snapshots/certificates, and schedules self-cleanup via an ACL-restricted worker. |
| `requestElevation` | `() => Promise<void>` | Triggers a Windows UAC `ShellExecuteW("runas")` relaunch with Administrator privileges. |
| `minimizeInstaller` | `() => Promise<void>` | Minimizes the installer window. |
| `exitInstaller` | `() => Promise<void>` | Cancels and rolls back any active installation before exiting cleanly. |

---

## 2. Reactive Store (`createInstallerStore` / `useInstaller`)

### Readable State Fields (`state.*`)
- `step`: `'welcome' | 'license' | 'options' | 'running_warning' | 'installing' | 'completed' | 'error' | 'cancelled'`
- `uninstallStep`: `'confirm' | 'running_warning' | 'uninstalling' | 'completed' | 'error'`
- `isLoading`, `isUninstallMode`, `action` (`'install' | 'upgrade' | 'repair' | 'downgrade'`)
- `manifest`, `systemInfo`, `installPath`, `installScope` (`'perUser' | 'perMachine'`)
- `createDesktopShortcut`, `createStartMenuShortcut`, `autoLaunchOnStartup`, `launchAfterInstall`, `addToPath`, `purgeUserData`, `licenseAccepted`
- `validation`: `{ is_valid, is_writable, has_enough_space, available_bytes, error_code, error_message }`
- `progress`: `{ stage, current_file, files_completed, total_files, bytes_extracted, total_bytes, speed_bps, eta_seconds, percent }`
- `uninstallProgress`, `runningProcesses`, `errorMessage`, `structuredError`
- `locale`, `isRtl`, `t` (built-in i18n dictionary)

### Actions
`init()`, `setStep(s)`, `setUninstallStep(s)`, `setInstallPath(p)`, `browseInstallPath()`, `setInstallScope(s)`, `setCreateDesktopShortcut(v)`, `setCreateStartMenuShortcut(v)`, `setAutoLaunchOnStartup(v)`, `setLaunchAfterInstall(v)`, `setAddToPath(v)`, `setPurgeUserData(v)`, `setLicenseAccepted(v)`, `startInstall()`, `cancelInstall()`, `terminateRunningAndInstall()`, `startUninstall()`, `terminateRunningAndUninstall()`, `launchApp()`, `openUrl(u)`, `minimize()`, `exit()`, `setScenario(s)`.

---

## 3. Structured Error Codes (`parseStructuredError`)

Rust surfaces errors as `"CODE: Human readable message"`. Use `parseStructuredError(err)` to handle them cleanly:

| Error Code | Cause | Recommended UI Action |
| --- | --- | --- |
| `ELEVATION_REQUIRED` | `perMachine` install attempted without Administrator privileges. | Show a **"Restart as Administrator (UAC)"** button calling `requestElevation()` then `exit()`. |
| `ELEVATION_CANCELLED` | User clicked **No** on the Windows UAC prompt. | Offer switching to `perUser` or retrying elevation. |
| `INSUFFICIENT_SPACE` | Target drive lacks `required_bytes`. | Prompt user to choose another folder/drive via `browseInstallPath()`. |
| `INVALID_PATH` | Empty, over-long (`> 1024`), control chars, or forbidden OS directory. | Prompt user to pick a valid application subfolder. |
| `ACCESS_DENIED` | Insufficient filesystem ACL permissions on target directory. | Suggest another directory or Administrator elevation. |
| `DOWNGRADE_BLOCKED` | Newer version is already installed and `allowDowngrade: false`. | Inform the user a newer version is installed. |
| `CANCELLED` | User cancelled during extraction. | Confirm clean rollback (`step === 'cancelled'`). |
| `ROLLBACK_INCOMPLETE` | Setup failed and one or more restore/cleanup steps reported errors. | Show detailed error text so the user can inspect the install folder. |
| `SECURITY` | Invalid SFX signature, untrusted hook key, junction/traversal attempt, case collision, or archive bomb detected. | Abort and instruct user to re-download the official installer. |
| `UNVERIFIED_TARGET` | Uninstaller refused to delete because directory lacked valid `.tci/manifest.json` + EXE ownership. | Explain safety refusal; never bypass. |
| `MISSING_THUMBPRINT` | Bundled certificate lacks mandatory 64-char SHA-256 thumbprint pin. | Fix `certificates[].sha256Thumbprint` in `tci.config.json`. |

---

## 4. Browser Simulator Query Scenarios (`bunx tci dev`)

Append `?scenario=<name>` to your local Vite URL to test every edge case without compiling Rust:

- `?scenario=success` — Standard clean installation
- `?scenario=already_installed_upgrade` — Shows Upgrade badge + existing version
- `?scenario=repair` — Repair mode
- `?scenario=app_running` — Triggers `RunningWarningStep`
- `?scenario=insufficient_space` — Fails path disk validation
- `?scenario=permission_denied` — Simulates access denied / elevation prompt
- `?scenario=downgrade` — Simulates downgrade block
- `?scenario=corrupted_payload` — Simulates mid-install failure & rollback
- `?scenario=uninstall` (or `?mode=uninstall`) — Previews `UninstallView`
