# Troubleshooting & FAQ

### 1. Classic ANSI typing outputs English characters like `Avgvi evsjv`
- That is normal raw SutonnyMJ 8-bit ANSI encoding. Select the text in Word/Photoshop/Illustrator and set the font to **`SutonnyMJ`**.
- For web browsers, chat apps, emails, and modern Windows text fields, use **Phonetic (`F12`)** or **Classic Unicode (`Ctrl + Alt + V`)**.
- Already typed in the wrong encoding? Select the text and press **`Ctrl + Alt + R`** (or open **Converter** via `Ctrl + Alt + C`) to convert Unicode ⇄ SutonnyMJ ANSI cleanly.

### 2. Bangla fonts (`Nikosh`, `SutonnyMJ`, `SumiBrush`) don't appear in Microsoft Store installs
- Microsoft Store packages restrict silent system `C:\Windows\Fonts` writes without special capability approval, so Bornomala bundles all 10 `.ttf` fonts inside the package and gives you a one-click installer:
- Open **Bornomala Settings → থিম ও ফন্ট (Theme & Fonts)** and click **Install/Repair Fonts** to install all 10 fonts into `%LOCALAPPDATA%\Microsoft\Windows\Fonts` and broadcast `WM_FONTCHANGE`.

### 3. Native TSF COM isn't registered or stopped working in an application
- Open **Bornomala Settings → আপডেট ও TSF** and click **`TSF COM সার্ভিস রেজিস্টার / মেরামত করুন (regsvr32)`**.
- If running the **Portable ZIP**, run `scripts\register_user.bat` (per-user `HKCU`, no admin needed) or `scripts\register_admin.bat` (system-wide `HKLM`, UAC).

### 4. Typing stays in English even when Bornomala is open
- Bornomala intentionally defaults to **English Pass-Through** on launch unless changed in **Settings → General**.
- Press **`F12`** (Phonetic), **`Ctrl + Alt + V`** (Unicode), or **`Ctrl + Alt + B`** (ANSI), or choose a mode directly from the floating toolbar / system tray icon.

### 5. Resetting Smart Phonetic Memory
- If phonetic suggestions adapted to typos you don't want remembered, open **Bornomala Settings → শর্টকাট ও স্নিপেট (Shortcuts & Snippets)** and click **`স্মৃতি মুছুন (Reset Memory)`**.

### 6. Getting Help or Reporting Bugs
- **GitHub Issues:** [https://github.com/RuposhiOpenLabs/bornomala/issues](https://github.com/RuposhiOpenLabs/bornomala/issues)
- **Email Support:** [ryn@disr.it](mailto:ryn@disr.it)
