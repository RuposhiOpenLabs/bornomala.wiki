# Architecture & Windows TSF Internals

Bornomala separates pure-Rust platform-independent typing/conversion logic from Win32 desktop integration so the core engines can run and be property-tested cleanly on both Windows and Linux.

---

## 1. System Architecture

```mermaid
graph TD
    subgraph Windows Integration
        APP["bornomala.exe (Win32 Tray, Toolbar, Hooks, Converter, Settings, Updater)"]
        TSF["bornomala_tsf.dll / bornomala_tsf_x86.dll (TSF COM Server + Watchdog)"]
    end

    subgraph Pure Rust Core Libraries
        ENG["bornomala-engine (Unicode, ANSI, Doc Converter, Office Tools, AppConfig)"]
        PHO["bornomala-phonetic (Avro Rules, 159k FST Dict, Aliases, BORNMEM2)"]
        UI["bornomala-ui (SVG Themes, Localization BN/EN, Assets)"]
        UPD["bornomala-update (GitHub Checker, SHA-256 & Ed25519 Verifier)"]
    end

    subgraph Tooling & Oracle Tests
        CLI["bornomala-cli"]
        LAB["bornomala-lab"]
        SPEC["bornomala-spec-tools (Vector Oracle Verifier)"]
    end

    APP --> ENG
    APP --> UI
    APP --> UPD
    TSF --> ENG
    ENG --> PHO
    CLI --> ENG
    CLI --> UI
    LAB --> ENG
    SPEC --> ENG
```

---

## 2. Cargo Workspace Crates

| Crate | Source Path | Key Purpose |
| --- | --- | --- |
| `bornomala-app` | `crates/bornomala-app` | Main Windows executable: `BornomalaCoreMsgClass` message loop, system tray (`tray.rs`), floating toolbar (`toolbar.rs`), global `WH_KEYBOARD_LL`/`WH_MOUSE_LL` & `SetWinEventHook` (`hook.rs`), Mode OSD (`osd.rs`), 25 SVG menu icons (`menu_icons.rs`), Settings, Converter, Snippet Picker, Layout Viewer, About, Changelog, and Self-Updater (`updater.rs`). |
| `bornomala-engine` | `crates/bornomala-engine` | Core input state machines, layout JSON registry, bidirectional Unicode ⇄ SutonnyMJ converter, document converter (`.docx`, `.doc`, `.pdf`, `.txt`), calculator, Kothay number-to-words, 2019 Bangla date, text expander, live stats, and `AppConfig`. |
| `bornomala-phonetic` | `crates/bornomala-phonetic` | Avro 5.6.0 rule parser/evaluator, FST lexicon search, suffix engine, autocorrect, fuzzy Beyond-Avro aliases, and encrypted time-decayed context memory (`BORNMEM2`). |
| `bornomala-tsf` | `crates/bornomala-tsf` | Windows Text Services Framework (`ITfTextInputProcessor` / `ITfKeyEventSink` / `ITfEditSession`) compiled for both 64-bit (`x86_64`) and 32-bit (`i686` WOW64). |
| `bornomala-ui` | `crates/bornomala-ui` | SVG UI toolkit, Desi Light / Dark Emerald / High-Contrast palettes, and bilingual BN/EN strings. |
| `bornomala-update` | `crates/bornomala-update` | Release parser, semver rollback prevention (`v_remote > v_installed`), SHA-256 & Ed25519 payload verification. |
| `bornomala-cli` | `crates/bornomala-cli` | Cross-platform command-line converter and inspection tool. |
| `bornomala-lab` | `crates/bornomala-lab` | Terminal interactive typing lab. |
| `bornomala-spec-tools` | `crates/bornomala-spec-tools` | Automated test vector verifier against `data/test_vectors/`. |

---

## 3. TSF Watchdog & Crash Isolation

Because a Windows TSF COM DLL loads directly inside third-party host processes (Explorer, Notepad, Word, browsers), `bornomala-tsf` enforces strict isolation:
1. **FFI Panic Boundaries:** Public COM entry points and callbacks wrap execution in `std::panic::catch_unwind`.
2. **5-Error Circuit Breaker:** Consecutive errors trip the watchdog, degrading Bornomala automatically to **Pass-Through Mode** so physical typing never locks or crashes the host application.
3. **Process-Safe Coordination:** `Bornomala_SingleInstance_Mutex` prevents duplicate main instances while coordination messages align hook state and TSF host state cleanly.

---

## 4. Local Configuration, Data Paths & Registry

| Component | Location |
| --- | --- |
| User Preferences | `%APPDATA%\Bornomala\settings.json` |
| Smart Phonetic Memory | Encrypted `BORNMEM2` file inside `%APPDATA%\Bornomala\` |
| Updater Staging Cache *(EXE installs)* | `%LOCALAPPDATA%\Bornomala\updates\` (`bornomala-updater.exe` and temporary setup installers, auto-cleaned after restart) |
| Install Metadata *(EXE Setup)* | `HKLM\Software\Bornomala` (`InstallDir`, `Version`, `Publisher`, `PendingChangelog`) |
| TSF COM Registration *(EXE Setup)* | `HKCR\CLSID\{7B8961D0-2A41-4E6A-91D0-006A4E202611}` (64-bit native & `WOW6432Node` 32-bit) |
| Startup Entry *(EXE Setup, optional)* | `HKLM\Software\Microsoft\Windows\CurrentVersion\Run\Bornomala` |
