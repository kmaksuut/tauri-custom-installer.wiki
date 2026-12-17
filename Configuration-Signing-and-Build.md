# Configuration, Signing & Build Guide

Once your installer UI looks great in dev mode, use `tci` CLI commands to configure metadata, generate Ed25519 / Post-Quantum ML-DSA-65 keys, and build your standalone `Setup.exe`.

---

## 1. Authoritative Configuration (`tci.config.json`)

Created by `tci init` in your project root:

```jsonc
{
  "template": "react",
  "productName": "Acme Studio",
  "identifier": "com.acme.studio",
  "version": "1.2.0",
  "publisher": "Acme Software Inc.",
  "mainBinaryName": "acme-studio.exe",
  "obfuscate": true,
  "ui": {
    "root": "./installer",
    "outDir": "./installer/dist",
    "window": {
      "frame": false // Zero shadow, zero top 1px DWM line, zero Windows glass backdrop
    }
  },
  "compression": "zstd", // "zstd" (recommended) | "zip"
  "install": {
    "mode": "perUser", // "perUser" | "perMachine" | "both"
    "shortcuts": {
      "desktop": true,
      "startMenu": true,
      "startMenuFolder": "Acme"
    },
    "autostart": "ask", // "ask" | "always" | "never"
    "runAfterInstall": true,
    "addToPath": false
  },
  "urlSchemes": ["acme"],
  "fileAssociations": [
    { "ext": ".acme", "name": "Acme Project File", "description": "Acme Workspace" }
  ],
  "sign": {
    "ed25519PrivateKeyPath": "./certs/tci-signing.key.pem",
    "ed25519PublicKeyHex": "<64-char-hex>",
    "mlDsa65SeedPath": "./certs/tci-mldsa65.seed.hex",
    "mlDsa65PublicKeySha256": "<64-char-hex>"
  },
  "output": "./dist"
}
```

### Important Security Notes
- **Never store secrets in `tci.config.json` or UI bundles:** SHA-256 CTR armoring protects installer assets against casual inspection/tampering, **not** secret confidentiality.
- **Registry Hooks (`hooks`):** Declarative `WriteRegistry` hooks are restricted to vendor namespaces under `Software\<Vendor>\...` (`is_allowed_hook_registry_key`); OS-critical Microsoft/Classes/Policies keys are blocked automatically.
- **Bundled X.509 Certificates (`certificates[]`):** Every `.cer`/`.crt` entry requires a 64-char `sha256Thumbprint` in release builds (`MISSING_THUMBPRINT` otherwise). Installing to the `Root` store explicitly requires `"allowRootCa": true`.

---

## 2. Cryptographic Signing Keys (Automatic + Mandatory in Release)

Starting in **`v0.4.0`**, release builds **refuse to compile or sign without a pinned publisher public key** (`TCI_TRUSTED_PUBKEY_HEX`) and unconditionally reject unsigned V1/V2 SFX installers.

- **Zero-Friction Setup**: `tci init` automatically generates **Hybrid Ed25519 + FIPS 204 ML-DSA-65 (SFX V4)** keys into `./certs/`, updates `.gitignore`, and writes the `"sign"` block into `tci.config.json` (pass `--no-keygen` or `--no-hybrid` to customize).
- **Automatic Local Provisioning**: If you run `tci build` locally without keys yet, `tci build` auto-provisions keys into `./certs/` and wires `tci.config.json`. CI/CD environments stay fail-closed unless you supply env secrets or pass `--auto-keygen`.
- **Works From `./installer/` Too**: Running `tci build`, `tci dev`, `tci cert keygen`, `tci clean`, or `tci upgrade` inside `./installer/` automatically resolves the parent project root.

```bash
# Manually generate/rotate Hybrid Ed25519 + FIPS 204 ML-DSA-65 (SFX V4) keys:
bunx tci cert keygen --hybrid --force

# Or Classical Ed25519 only (SFX V3), skipping tci.config.json modification:
bunx tci cert keygen --no-write-config --force

# Generate a self-signed dev certificate and auto-pin it into `certificates[]`:
bunx tci cert generate --write-config
```

- Keys are written into `./certs/` (already gitignored). **Never commit `*.key.pem`, `*.seed.hex`, or `*.pfx` to Git.**
- In **SFX V4 Hybrid**, BOTH Ed25519 and ML-DSA-65 sign the exact same canonical transcript (`TCI_SFX_V4_SETUP` / `TCI_SFX_V4_UNINST`), and setting `TCI_REQUIRE_HYBRID=1` blocks classical-only V3 downgrades.

---

## 3. Essential CLI Workflow Commands

| Command | Description |
| --- | --- |
| `bunx tci check` | Checks Rust, Cargo, Bun/Node, Tauri CLI, and project configuration health. |
| `bunx tci dev` | Launches fast browser HMR simulator (`?scenario=...`). |
| `bunx tci dev --tauri` | Launches the real native Tauri v2 window with `TCI_DRY_RUN=1` sandboxed Registry/certs (debug builds only). |
| `bunx tci build [--auto-keygen] [--no-hybrid]` | Compiles your Tauri app, streams `.tar.zst` payload, obfuscates release UI, compiles publisher-pinned runtime, signs SFX V3/V4, and outputs `dist/<App>-Setup-<ver>-<arch>.exe`. |
| `bunx tci cert verify dist/<App>-Setup.exe` | Verifies SFX V3/V4 footer bounds, embedded runtime trust pins (`TCI_RTPIN_V2`), Ed25519 + ML-DSA-65 signatures, SHA-256 hashes, and optional Authenticode trailer. |
| `bunx tci winget` | Generates WinGet singleton YAML manifests. |
| `bunx tci clean` | Cleans temporary `.payload_staging`, `payload/`, and `.tci/` directories. |

---

## 4. Windows Authenticode Signing (`signtool.exe`)

SFX V3/V4 protects internal payload integrity, while **Authenticode** satisfies Windows SmartScreen:

- TCI's backward footer scanner tolerates appended PKCS#7 Authenticode trailers cleanly, so running `signtool.exe` on `YourApp-Setup.exe` does **not** break SFX verification.
- Prefer `sign.certificateThumbprint` (Windows Certificate Store) or `sign.command` over passing PFX passwords on command lines so secrets never appear in process arguments.
