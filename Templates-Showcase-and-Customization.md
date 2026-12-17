# Templates Showcase & Customization Guide

`tauri-custom-installer` ships with **5 official starter templates** (plus a SolidJS SDK adapter), all sized for the frameless transparent `680×450` Tauri v2 window and powered by `@tauri-custom-installer/client`.

---

## Comparison Matrix

| Template | Aliases | Dev Port | Stack | Standout Features |
| --- | --- | --- | --- | --- |
| **`react`** *(default)* | — | `:1421` | React 19 + Tailwind + Lucide | ReactBits-inspired animated **`ElectricBorder`**, **`SpotlightCard`**, **`AuroraBackground`**, **`ShinyText`**, **`ClickSpark`**, vertical **`StepIndicator`** sidebar |
| **`nebula-3d`** | `3d`, `nebula`, `spatial`, `gaming`, `three`, `threejs`, `futuristic-3d` | `:1421` | Three.js Shaders + React 19 + Tailwind | Asymmetric solid obsidian console + live 3D GLSL volumetric plasma core, iridescent crystal prism, 3D progress arc, 1,200 spiral nebula particles, drag-to-orbit, click shockwave + Web Audio SFX |
| **`svelte`** | — | `:1423` | Svelte 5 Runes (`$state`) + TypeScript | Single-file reactive wizard, ultra-fast builds, tiny bundle |
| **`vue`** | — | `:1424` | Vue 3 Composition API (`<script setup>`) | Idiomatic `ref()` state, clean SFC styling, full install/uninstall parity |
| **`vanilla`** | — | `:1422` | Zero-Framework TypeScript + HTML/CSS | Smallest possible frontend footprint (~KB), zero JS framework overhead |

> Every template sets `"shadow": false` in `tauri.conf.json` (paired with DWM border/backdrop disabling in Rust `window.rs` so zero top white line or Windows glass artifact renders), satisfies strict Tauri Content Security Policy (zero `unsafe-inline` scripts, zero `eval`, zero external CDN fetches), and includes complete install, upgrade, repair, running-process recovery, path validation, error, and uninstall views.

---

## 1. `react` Template (Electric Border Flagship)

Scaffold with:
```bash
bunx @tauri-custom-installer/cli init --template react
```

### Components Included (`templates/react/src/`)
| File | Role | How to Customize |
| --- | --- | --- |
| `components/ui/ElectricBorder.tsx` | Draws a 60fps Canvas multi-filament electric arc around the rounded installer border. Automatically changes color and surge speed by step (`cyan/emerald` ready, fast `2.15×` surge while installing, `emerald` complete, `amber` warning, `rose` error/uninstall). | Change `borderTheme` hex colors, `speed`, `intensity`, or `radius` inside `App.tsx`. Honors `prefers-reduced-motion`. |
| `components/ui/SpotlightCard.tsx` | Mouse-tracking radial glow cards for options, highlights, and telemetry chips (crisp opaque dark fill). | Pass custom `spotlightColor="rgba(...)"` or Tailwind border/bg classes. |
| `components/ui/AuroraBackground.tsx` | Drifting soft atmospheric glows and subtle micro-dot grid behind the obsidian shell. | Adjust `accent` prop or `.tci-dot-grid` in `src/index.css`. |
| `components/ui/ShinyText.tsx` | Specular metallic sweep animation over main headings. | Customize gradient stops in `ShinyText.tsx`. |
| `components/ui/ClickSpark.tsx` | Emits 8 radial micro-sparks on every click across the window. | Change `color` prop or remove the wrapper if you prefer zero click particles. |
| `components/ui/StepIndicator.tsx` | Left `186px` sidebar displaying `AppLogo`, app version, Upgrade/Repair/Uninstall badge, 4-step rail, and cryptographic trust pill. | Edit the `STEPS` array to rename labels or add a `License` step. |
| `components/{Welcome,Options,RunningWarning,Installing,Completed}Step.tsx` & `UninstallView.tsx` | All wizard steps wired to `useInstaller` and `useUninstall` from `@tauri-custom-installer/client/react`. | Modify copy, add custom checkboxes/inputs (`onboardingData`), or restyle Tailwind classes. |

---

## 2. `nebula-3d` Template (Spatial 3D Shader Flagship)

Scaffold with:
```bash
bunx @tauri-custom-installer/cli init --template nebula-3d
# or: --template 3d | nebula | spatial | three
```

### Components Included (`templates/nebula-3d/src/`)
| File | Role | How to Customize |
| --- | --- | --- |
| `components/ThreeCanvas.tsx` | Full Three.js scene positioned so the interactive artifact sits in the open right showcase zone (`x = 1.38`):<br/>• Custom GLSL **volumetric plasma core** shader (`PLASMA_VERTEX` / `PLASMA_FRAGMENT`)<br/>• Refractive **`MeshPhysicalMaterial`** crystal shell with `iridescence` + sharp `EdgesGeometry` wireframe<br/>• Dual metallic gyroscopic rings with orbiting octahedron satellite nodes<br/>• **3D progress halo** arc that fills `0% -> 100%` during extraction<br/>• 1,200 custom circular-shader **spiral nebula particles** that enter warp stream while installing<br/>• Pointer **drag-to-orbit** momentum + **click shockwave pulse** + smooth camera zoom<br/>• Automatic CSS orb fallback if WebGL initialization fails | Customize palette stops inside `getStagePalette(stage, percent)` or adjust crystal geometry/particle count. Always keep the `try { new THREE.WebGLRenderer(...) } catch` and `Math.max(..., 1)` height guard! |
| `components/StepRail.tsx` | Sleek horizontal 4-step spatial pill stepper (`01 Overview` -> `04 Ready`). | Edit `STEPS` array in `StepRail.tsx`. |
| `components/TitleBar.tsx` | Frameless drag bar with `AppLogo`, status badge (`READY` / `DEPLOYING` / `VERIFIED`), **Audio Mute Toggle**, Minimize, and Close. | Customize status badge colors or remove audio button if desired. |
| `components/SoundEffects.ts` | Procedural Web Audio API synthesizer (`hover`, `click`, `pulse`, `warp`, `success`, `error`) — zero external `.mp3`/`.wav` assets needed. | Adjust oscillator frequencies or set `soundEnabled = false` by default. |
| `components/{Welcome,Options,RunningWarning,Installing,Completed}Step.tsx` & `UninstallView.tsx` | Left `408px` solid opaque obsidian console with disk capacity bar, optional EULA preview, 4-stage pipeline telemetry (`Verify`, `Extract`, `Shortcuts`, `Register`), live Speed/ETA/Files cards, and UAC elevation button. | Edit component TSX files freely while keeping `useInstaller` / `useUninstall` hooks wired. |

---

## 3. `svelte` Template (Svelte 5 Runes)

Scaffold with:
```bash
bunx @tauri-custom-installer/cli init --template svelte
```

- **Main entry:** `templates/svelte/src/App.svelte` + `templates/svelte/src/app.css`.
- **How it works:** Uses Svelte 5 `$state` runes directly with `InstallerApi` methods (`onMount` → `getSystemInfo` + `validateInstallPath`, `startInstallation` channel progress, `checkRunning` + `killRunning`, `startUninstallation`, `launchInstalledApp` + `exitInstaller`).
- **Tip:** You can also use `createSvelteInstaller` from `@tauri-custom-installer/client/svelte` if you prefer splitting Svelte components and subscribing with `$store`.

---

## 4. `vue` Template (Vue 3 Composition API)

Scaffold with:
```bash
bunx @tauri-custom-installer/cli init --template vue
```

- **Main entry:** `templates/vue/src/App.vue` + `templates/vue/src/style.css`.
- **How it works:** Uses `<script setup lang="ts">` with `ref()` state and `onMounted` lifecycle hooks calling `InstallerApi`, or `createVueInstaller` from `@tauri-custom-installer/client/vue`.
- **Customizing:** Split steps into child `.vue` components (`WelcomeStep.vue`, `OptionsStep.vue`, etc.) passing props or subscribing to a shared reactive store.

---

## 5. `vanilla` Template (Zero-Framework HTML / CSS / TS)

Scaffold with:
```bash
bunx @tauri-custom-installer/cli init --template vanilla
```

- **Main entry:** `templates/vanilla/index.html`, `templates/vanilla/src/main.ts`, and `templates/vanilla/src/styles.css`.
- **How it works:** Pure DOM event listeners wired to `InstallerApi` (`#btn-install`, `#btn-browse`, `#input-path`, `#btn-uninstall`, `#btn-finish`, `#btn-minimize`, `#btn-close`).
- **Best for:** Ultra-minimal installers where you want the smallest possible compiled UI bundle and direct HTML/CSS control.

---

## 6. SolidJS & Custom Frameworks

`@tauri-custom-installer/client/solid` exports `createSolidInstaller(config)`, or you can connect any framework (Preact, Qwik, Lit, Angular) to the framework-agnostic store:

```ts
import { createInstallerStore } from '@tauri-custom-installer/client';

const store = createInstallerStore(installerConfig);
const unsubscribe = store.subscribe((state) => {
  // Re-render your UI from `state`
});
await store.init();
```
