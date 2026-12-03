# Bornomala (বর্ণমালা) — Official Documentation Wiki

> **"Your mother tongue doesn't need a license key."**  
> **No crack. No virus. No invoice.** — 100% Free, Open Source (`GPL-3.0-or-later`), and Offline Bangla Typing Suite for Windows 10 & Windows 11.

<p>
  <a href="https://apps.microsoft.com/detail/9mvfpwg3sjfd">
    <img src="https://get.microsoft.com/images/en-us%20dark.svg" width="200" alt="Get Bornomala from Microsoft Store" />
  </a>
</p>

**[Get from Microsoft Store](https://apps.microsoft.com/detail/9mvfpwg3sjfd)** · **[Latest GitHub Release (v1.1.1)](https://github.com/RuposhiOpenLabs/bornomala/releases/latest)** · **[Source Repository](https://github.com/RuposhiOpenLabs/bornomala)**

---

## Welcome

**Bornomala (বর্ণমালা)** is engineered from scratch in pure Rust by **[Ruposhi Open Labs](https://github.com/RuposhiOpenLabs)** (Lead Developer: **[Ryan Shelby](https://github.com/MdSagorMunshi/)**, Support: [ryn@disr.it](mailto:ryn@disr.it)).

It is designed for everyday users, journalists, students, courts, publishing houses, and government offices who need reliable **Unicode Bangla** (`U+0980..U+09FF`) and lossless **Legacy SutonnyMJ ANSI** typing and document conversion without cracked software, malware, telemetry, or license keys.

---

## Wiki Sections

| Page | Covers |
| --- | --- |
| **[Typing Modes & Shortcuts](Typing-Modes-and-Shortcuts)** | Phonetic (Avro 5.6.0 compatible + BORNMEM2 learning), Classic Unicode & layouts (`UniJoy`, `National`, `Probhat`, custom JSON), SutonnyMJ ANSI, Per-App Auto-Switch, Quick Calculator, Script-Aware Kothay, Snippet & Date Picker |
| **[Converter & Office Tools](Converter-and-Office-Tools)** | 3-tab Converter UI (Live Text + stats, Batch `.docx`/`.doc`/`.pdf`/`.txt`, Number-to-Words) and `bornomala-cli` command reference |
| **[Architecture & TSF](Architecture-and-TSF)** | Mermaid system diagram, 9-crate Rust workspace breakdown, x64/x86 Windows TSF COM service, panic isolation watchdog, local files & registry keys |
| **[Updates, Security & Build](Updates-Security-and-Build)** | Zero-telemetry offline privacy model, Store MSIX vs signed GitHub Ed25519 self-updater (`InstallBinarySafe`), cross-compilation & CI release pipeline |
| **[Troubleshooting & FAQ](Troubleshooting-and-FAQ)** | SutonnyMJ font tips, 1-click user font repair in Store MSIX, TSF `regsvr32` repair, Per-App switching rules, bug reports |

---

## Installation Options

| Channel | Recommended For | How Updates Work | Link |
| --- | --- | --- | --- |
| **Microsoft Store** | Most Windows 10/11 users (easiest install & automatic updates) | Automatic via Microsoft Store | [Download (`9mvfpwg3sjfd`)](https://apps.microsoft.com/detail/9mvfpwg3sjfd) |
| **Windows Setup Installer (`.exe`)** | System-wide install (`C:\Program Files\Bornomala`), system-wide x64/x86 TSF COM + 10 system fonts | Cryptographically verified GitHub self-updater (`Ed25519` + `SHA-256`) | [Bornomala-Setup-v1.1.1.exe](https://github.com/RuposhiOpenLabs/bornomala/releases/latest) |
| **Portable x64 ZIP** | USB / zero-installer setups or manual per-user `HKCU` registration | Replace folder from new ZIP release | [Bornomala-v1.1.1-portable-windows-x64.zip](https://github.com/RuposhiOpenLabs/bornomala/releases/latest) |

> [!NOTE]
> Inside the **Microsoft Store MSIX** build, `is_msix_packaged()` (`GetCurrentPackageFullName`) automatically disables external GitHub update prompts because the Microsoft Store manages app updates directly.

### 10 Preloaded Bangla Fonts
Bornomala bundles 10 standard and calligraphic fonts:
1. `Nikosh.ttf`
2. `NikoshBAN.ttf`
3. `NikoshGrameen.ttf`
4. `NikoshLight.ttf`
5. `NikoshLightBan.ttf`
6. `SutonnyMJ Regular.ttf`
7. `AdorshoLipi_20-07-2007.ttf`
8. `Bangla.ttf`
9. `SumiBrush-Regular.ttf`
10. `SumiBrush-Bold.ttf`

*(In Microsoft Store installs, open **Settings → থিম ও ফন্ট (Theme & Fonts) → Install/Repair Fonts** to install all 10 fonts per-user in one click.)*
