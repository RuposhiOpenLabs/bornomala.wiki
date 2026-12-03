# Updates, Security & Build Guide

## 1. Privacy & Offline Architecture

Full policy: [`PRIVACY.md`](https://github.com/RuposhiOpenLabs/bornomala/blob/main/PRIVACY.md) · Security policy: [`SECURITY.md`](https://github.com/RuposhiOpenLabs/bornomala/blob/main/SECURITY.md)

- **Zero Keystroke Logging & Zero Telemetry:** No analytics, crash reporters, account logins, or network sockets exist inside `bornomala-engine`, `bornomala-phonetic`, or `bornomala-tsf`.
- **Microsoft Store Runtime Separation (`is_msix_packaged`):** At runtime, `GetCurrentPackageFullName` detects Store MSIX packaging and skips all GitHub release checks, meaning Store builds make **zero outbound network requests**.

---

## 2. Cryptographic Self-Updater & In-Place Upgrades (`v1.1.1+`)

Used by the standalone **GitHub Setup Installer** distribution (`crates/bornomala-update` + `crates/bornomala-app/src/win32/updater.rs` + `installer/bornomala_setup.nsi`):

1. **Release Metadata & Rollback Protection:** Fetches GitHub Releases JSON and rejects any version `<= current_version`.
2. **Download Progress & Size Tracking:** Uses WinINet `HTTP_QUERY_CONTENT_LENGTH` (`5`) with fallback to GitHub API `asset.size` (`candidate.asset_size`), displaying exact MB/KB size and live speed (`MB/s` or `KB/s`).
3. **Cryptographic Verification:** Validates downloaded payloads against official **SHA-256** and **Ed25519** signatures before launching elevation.
4. **Zero-Lock Elevation (`bornomala-updater.exe`):** `DownloaderWindow` copies the running binary outside `$INSTDIR` (`%LOCALAPPDATA%\Bornomala\updates\bornomala-updater.exe`) prior to UAC `runas`, avoiding self-file locks on `$INSTDIR\bornomala.exe`.
5. **In-Use Binary Replacement (`InstallBinarySafe`):** `installer/bornomala_setup.nsi` closes active Bornomala window classes (`BornomalaCoreMsgClass`, `BornomalaToolbarClass`, etc.), renames any host-locked binary (`bornomala.exe`, `bornomala_tsf.dll`, `bornomala_tsf_x86.dll`, `bornomala-cli.exe`) aside via NTFS `Rename` (`*.old.<pid>`), schedules `MoveFileExW(..., NULL, 4)` (`MOVEFILE_DELAY_UNTIL_REBOOT`), and immediately writes the updated binaries cleanly.

---

## 3. Building & Testing from Source

### Prerequisites
- **Rust toolchain** (`stable` with `x86_64-pc-windows-gnu` and `i686-pc-windows-gnu` targets when cross-compiling Windows binaries on Linux)
- **Linux packaging dependencies (optional):** `gcc-mingw-w64-x86-64`, `gcc-mingw-w64-i686`, `nsis` (`makensis`), `zip`
- **Windows MSIX packaging (optional):** Windows 10/11 SDK (`makeappx.exe`)

### Commands

```bash
# Run all workspace unit, property, conformance, E2E, TSF host, UI, and updater tests
cargo test --workspace

# Verify ground-truth Unicode, ANSI, Phonetic, and Converter test vectors
cargo run -p bornomala-spec-tools

# Cross-compile Windows tests & TSF DLLs from Linux
cargo test -p bornomala-app -p bornomala-tsf --target x86_64-pc-windows-gnu --no-run
cargo check -p bornomala-tsf --target i686-pc-windows-gnu

# Build Windows release binaries, NSIS installer, and Portable ZIP into target/release-dist/
./scripts/package_release.sh
```

### Packaging for Microsoft Store (Windows)

```powershell
.\scripts\build_msix.ps1 `
  -IdentityName "<PARTNER_CENTER_IDENTITY_NAME>" `
  -Publisher "<CN=...>" `
  -PublisherDisplayName "<PUBLISHER_DISPLAY_NAME>"
```

Do **not** self-sign the Store `.msix` before uploading to Microsoft Partner Center; Microsoft signs packages during Store certification.

### Automated CI Release Pipeline
Pushing any `v*` tag triggers [`.github/workflows/release.yml`](https://github.com/RuposhiOpenLabs/bornomala/blob/main/.github/workflows/release.yml) to:
1. Run `cargo test --workspace` and `cargo run -p bornomala-spec-tools`
2. Build `x86_64` and `i686` release binaries + NSIS Setup `.exe` + Portable `.zip` + `SHA256SUMS.txt`
3. Publish the GitHub Release
4. Pack the unsigned Store `.msix` on `windows-latest` using repository secrets (`MSSTORE_IDENTITY_NAME`, `MSSTORE_PUBLISHER_ID`, `MSSTORE_PUBLISHER_DISPLAY_NAME`)
