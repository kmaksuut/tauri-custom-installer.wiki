# Welcome to the Tauri Custom Installer (`tci`) Wiki!

Ever wished you could design a Windows installer just like a modern React, Svelte, Vue, or HTML web page—with custom animations, 3D graphics, or Electric Borders—instead of writing rigid 1990s NSIS scripts? **That is exactly what `tauri-custom-installer` (`tci`) does.**

---

## Understand TCI in 30 Seconds

TCI splits an installer into two clean layers so **design stays simple** and **system changes stay safe**:

1. **Frontend UI (Your Web Design):**
   Built with React, Three.js (`nebula-3d`), Svelte 5, Vue 3, SolidJS, or Vanilla TypeScript/HTML. You design the steps, buttons, colors, and animations. **Your UI never copies files directly and never touches the Windows Registry directly.**
2. **Backend Engine (Hardened Rust Core):**
   When the user clicks a button, `@tauri-custom-installer/client` sends a request to Rust. Rust handles signature checks, archive streaming (`.tar.zst` / `.zip`), disk validation, closing running processes safely, shortcuts, Registry entries, X.509 certificates, `uninstall.exe` generation, and **full automatic rollback** if anything fails or is cancelled.

```mermaid
flowchart LR
  A["1. You Configure<br/>tci.config.json + UI code"] -->|"tci build"| B["2. Single Binary Built<br/>MyApp-Setup.exe (Signed SFX V3/V4)"]
  B -->|"User double-clicks"| C["3. WebView UI Opens<br/>React / Nebula 3D / Svelte / Vue / Vanilla"]
  C -->|"Button click -> SDK call"| D["4. Rust Core Executes<br/>Verify, extract, shortcuts, Registry"]
  D -->|"Streams live % telemetry"| C
  D -->|"Finish"| E["5. Installed App + uninstall.exe"]
```

---

## Wiki Contents

| What do you want to learn? | Page |
| --- | --- |
| *"Where do the app name, version, install folder, free disk space, and progress % actually come from?"* | 👉 **[Data Flow & Sources](Data-Flow-and-Sources)** |
| *"What does every screen and every button (`Next`, `Browse`, `Install Now`, `Cancel`, `Finish`, `Uninstall`) do behind the scenes?"* | 👉 **[Components & Buttons Guide](Components-and-Buttons-Guide)** |
| *"How do all 5 templates (`react` Electric Border, `nebula-3d`, `svelte`, `vue`, `vanilla`) work and how do I customize them?"* | 👉 **[Templates Showcase & Customization](Templates-Showcase-and-Customization)** |
| *"What methods, state fields, error codes (`ELEVATION_REQUIRED`), and `?scenario=` testing tools exist in the SDK?"* | 👉 **[SDK, API & Store Reference](SDK-API-and-Store-Reference)** |
| *"How do `tci init`, `tci cert keygen --hybrid`, `tci dev --tauri`, `tci build`, and `tci cert verify` work?"* | 👉 **[Configuration, Signing & Build](Configuration-Signing-and-Build)** |

---

## Your First Custom Installer in 4 Commands

```bash
# 1. Install CLI inside your Tauri v2 project root
bun add -d @tauri-custom-installer/cli@latest

# 2. Scaffold an installer UI (choose: react, nebula-3d, svelte, vue, vanilla)
bunx tci init --template react

# 3. Generate signing keys (SFX V4 Hybrid Ed25519 + Post-Quantum ML-DSA-65)
bunx tci cert keygen --hybrid

# 4. Preview in browser or native Windows sandbox, then build Setup.exe
bunx tci dev
bunx tci build
```
