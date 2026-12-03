# Typing Modes, Layouts & Shortcuts

Bornomala starts in **English Pass-Through** mode by default (changeable in **Settings → General**) and shows a brief click-through floating **Mode OSD** pill whenever you switch modes.

---

## 1. Input Modes

| Mode | Default Hotkey | Output Script | Best Used For |
| --- | --- | --- | --- |
| **Phonetic (Avro-compatible)** | `F12` | Unicode Bangla | Natural English-to-Bangla transliteration with live inline composition & candidate suggestions |
| **Classic Fixed Unicode** | `Ctrl + Alt + V` | Unicode Bangla | Web, modern Office, browsers, government portals with traditional fixed layouts |
| **Classic SutonnyMJ ANSI** | `Ctrl + Alt + B` | Legacy 8-bit ANSI | Legacy land/court templates, press printing, CorelDRAW / Illustrator / Photoshop (`SutonnyMJ` font) |
| **English (Pass-Through)** | `Ctrl + Alt + E` | ASCII / English | Normal keyboard input without Bangla conversion |

### Phonetic Engine Highlights
- **100% Avro 5.6.0 Rules:** `289` contextual rules, `2,472` autocorrect entries, `159k+` FST lexicon, and `737` morphological suffixes.
- **Candidate Window Controls:** Type `1–9` to commit candidate N, `↑` / `↓` / `Tab` to navigate, click to select, or `Esc` to cancel composition cleanly.
- **Beyond-Avro Aliases:** Supports forgiving phonetic variants and aliases (e.g., `gyan` → `জ্ঞান`), configurable in Settings.
- **Smart Phonetic Memory v2 (`BORNMEM2`):** Locally learns preferred word frequency with time decay, previous-word bigram context, Backspace self-corrections, and fuzzy stems — stored encrypted locally in `%APPDATA%\Bornomala` and resettable anytime in Settings.

---

## 2. Unicode Keyboard Layouts (`data/layouts/`)

Bornomala ships multiple layouts selectable in **Settings → General**, plus a **`+ কাস্টম (.json)`** importer and an interactive **On-Screen Layout Viewer**:

| Layout ID | Layout File | Description |
| --- | --- | --- |
| `classic_unicode` | `data/layouts/classic_unicode.json` | Classic fixed Unicode layout with visual pre-base vowel reordering (`ি/ে/ৈ`), split `ো` construction, and retroactive Reph (`Shift+A`) |
| `unijoy` | `data/layouts/unijoy.json` | UniJoy Unicode layout |
| `national_jatiya` | `data/layouts/national_jatiya.json` | Bangladesh National (Jatiya) layout |
| `probhat` | `data/layouts/probhat.json` | Probhat phonetic-position fixed layout |

### Fixed Layout Tips
- **Pre-base vowels:** Type `d` + `j` → `কি`, `c` + `j` → `কে`, `c` + `j` + `f` → `কো`.
- **Retroactive Reph:** Type consonant(s) + `Shift + A` (`কম` + `Shift+A` → `কর্ম`).
- **Atomic Backspace:** Toggle in Settings to delete an entire Unicode cluster at once vs. one codepoint at a time.

---

## 3. Opt-In Per-App Auto-Switch (Default: OFF)

Enable **Per-App Mode Switching** in **Settings → General** when you want Bornomala to remember a different input mode per application:
- Driven by instant Win32 `SetWinEventHook(EVENT_SYSTEM_FOREGROUND)` events with UWP `ApplicationFrameHost.exe` child-window resolution and TSF synchronization.
- Supports custom rules such as:
  ```text
  winword.exe = ansi
  notepad.exe = phonetic
  windowsterminal.exe = english
  ```

---

## 4. Complete Shortcut & Inline Macro Reference

All global hotkeys can be customized in **Settings → Shortcuts & Snippets**:

| Action | Default Shortcut / Trigger | What It Does |
| --- | --- | --- |
| **Toggle Phonetic / English** | `F12` | Quick switch between Phonetic Bangla and English |
| **Unicode Mode** | `Ctrl + Alt + V` | Activates Classic Fixed Unicode (or chosen Unicode layout) |
| **SutonnyMJ ANSI Mode** | `Ctrl + Alt + B` | Activates Legacy SutonnyMJ ANSI typing |
| **English Pass-Through** | `Ctrl + Alt + E` | Switches immediately to English pass-through |
| **Open Converter** | `Ctrl + Alt + C` | Opens the 3-tab Bornomala Converter |
| **Inline Selection Convert** | `Ctrl + Alt + R` | Converts selected text (or word at cursor) between Unicode ⇄ SutonnyMJ ANSI in place |
| **Script-Aware Number to Words** | `Ctrl + Alt + W` | `420` → `Four Hundred Twenty`; `৪২০` → `চারশত বিশ` (plain numbers by default without unwanted currency words) |
| **Inline Banglish → Bangla** | `Ctrl + Alt + P` | Transliterates selected/cursor Banglish words into Bangla Unicode in place |
| **Smart Digit Toggle** | `Ctrl + Alt + D` | Toggles numerals between English (`0–9`) and Bangla (`০–৯`) in place |
| **Inline Quick Calculator** | `<expr>=` + `Enter` | Evaluates arithmetic inline in English or Bangla numerals (e.g. `125*8=` + `Enter` → `1000`, `৪২০+৮০=` + `Enter` → `৫০০`), including NumPad keys |
| **Date & Snippet Picker** | `Ctrl + ;` | Opens searchable popup to insert or copy live Bangla dates & official snippets |

### Built-in Snippets (`text_expander.rs`)

| Trigger | Output / Purpose |
| --- | --- |
| `;date` / `;today` / `;tarikh` | Today's date in Bangladesh's Revised 2019 Bangla Calendar |
| `;edate` | Today's Gregorian date formatted with Bangla digits (`০–৯`) |
| `;gov` | `গণপ্রজাতন্ত্রী বাংলাদেশ সরকার` |
| `;memo` | `স্মারক নং: ` |
| `;sub` | `বিষয়: ` |
| `;sal` | `মহোদয়,\nসবিনয় নিবেদন এই যে, ` |
| `;closing` | `বিনীত নিবেদক,\n` |
| `;cc` | `সদয় অবগতি ও প্রয়োজনীয় ব্যবস্থা গ্রহণের জন্য অনুলিপি প্রেরিত হলো:` |
| `;sign` | `স্বাক্ষর ও সিল` |

You can add unlimited custom snippets (`;tag = replacement`) in **Settings → Shortcuts & Snippets**.
