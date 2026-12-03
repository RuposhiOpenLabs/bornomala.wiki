# Converter & Office Tools

Bornomala includes both a 3-tab Windows GUI Converter (`Ctrl + Alt + C`) and a cross-platform terminal utility (`bornomala-cli`).

---

## 1. Graphical Converter (`Ctrl + Alt + C`)

### Tab 1 — Live Text Converter (`📝 টেক্সট রূপান্তর`)
- **Bidirectional Conversion:** Convert Unicode Bangla ⇄ SutonnyMJ ANSI (`Unicode ➔ ANSI` and `ANSI ➔ Unicode`) while accurately handling pre-base vowel reordering (`ি/ে/ৈ`), split vowels (`ো/ৌ`), Reph, and conjunct glyphs.
- **Banglish → Bangla & Digit Conversion:** Built-in actions for quick Banglish transliteration and `0–9` ⇄ `০–৯` numeral conversion.
- **Live Text Statistics:** Real-time counts of **words, characters, sentences, and lines** for both input and output panes.

### Tab 2 — Document & Batch Converter (`📄 নথি ও ব্যাচ রূপান্তর`)
- Supports **`.docx`**, **`.doc`** (Word 97–2003 compound binary format), **`.pdf`**, and **`.txt`**.
- **Modes:** Convert a single file, queue multiple selected files, or convert an entire folder batch.
- Preserves original formatting, tables, layout structure, and styling across conversions.

### Tab 3 — Number to Words (`🔢 কথায় রূপান্তর`)
- Converts both English (`1250.50`) and Bangla (`১২৫০.৫০`, optional `৳` and commas) numbers into formal words in real time.
- Uses **plain script-aware wording by default** (`420` → `Four Hundred Twenty`; `৪২০` → `চারশত বিশ`), with an optional **`টাকা ও মাত্র যোগ করুন (Cheque)`** checkbox when currency wording is desired.

---

## 2. Terminal CLI (`bornomala-cli`)

Defined in [`crates/bornomala-cli/src/main.rs`](https://github.com/RuposhiOpenLabs/bornomala/blob/main/crates/bornomala-cli/src/main.rs):

```bash
# Convert text or files between Unicode and SutonnyMJ ANSI
bornomala-cli convert --to-ansi "আমার সোনার বাংলা"
bornomala-cli convert --to-unicode "Avgvi ‡mvbvi evsjv"

# Number to words (plain by default; add --currency for Taka/Paisa)
bornomala-cli amount 420
bornomala-cli amount --currency 125000.75

# Digit conversion (0-9 <-> ০-৯)
bornomala-cli digits --to-bangla "2026"
bornomala-cli digits --to-english "২০২৬"

# Revised 2019 Bangla Calendar date conversion
bornomala-cli date
bornomala-cli date 2026-12-16

# Inspect codepoints and simulated typing through any engine scheme
bornomala-cli inspect "বাংলা"
bornomala-cli type --scheme phonetic "ami banglay likhi"

# Fonts & Setup HTML preview helpers
bornomala-cli fonts list
bornomala-cli about
```
