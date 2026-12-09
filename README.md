# Commodore 64 One-Time Pad (CT-FOX)

A complete **One-Time Pad (OTP)** encryption/decryption workbench for the **Commodore 64**, written in **100% Pure Commodore BASIC V2**, featuring a **software 80-column hires bitmap display (320×200)**, **non-carrying per-digit mod-10 OTP arithmetic**, the **CT-FOX 2-digit encoding table**, and human-readable PETSCII `SEQ` storage on both **1541 Floppy Disk (Device #8)** and **C2N Audiocassette Datasette (Device #1)**.

![80-Column Hires Workbench Preview](screen_preview.png)

---

## Project Files

| File | Description |
| :--- | :--- |
| `c64_otp.bas` | Complete Pure BASIC V2 source code (480 lines, max 78 chars/line) |
| `c64_otp.prg` | Ready-to-run tokenized C64 BASIC V2 binary (`LOAD "OTP",8` / `RUN`) |
| `c64_otp.d64` | Authentic 1541 35-track floppy image containing `OTP` (`PRG`) + `DEMO.PT`, `DEMO.KT`, `DEMO.CT` (`SEQ`) |
| `c64_otp.tap` | Authentic C2N Datasette v1 pulse-width cassette image containing `OTP` + `DEMO.PT`, `DEMO.KT`, `DEMO.CT` |
| `build_media.js` | Zero-dependency Node.js tokenizer, `.D64`/`.TAP` packager, verifier, and PNG previewer |
| `DESIGN.md` | Full hardware memory map, VIC-II Bank 0/1 register spec, and storage protocol |
| `screen_preview.png` | Pixel-exact 2× render of the 320×200 VIC-II hires workbench |

---

## Quick Start (VICE Emulator or Real C64)

### Option A: From 1541 Floppy Disk (`c64_otp.d64`)
1. Attach `c64_otp.d64` to Drive **#8** (in VICE: *File → Attach disk image → Drive #8*).
2. At the C64 `READY.` prompt, type:
   ```basic
   LOAD "OTP",8
   RUN
   ```
3. Wait ~10 seconds during initial boot while the 8 KB hires bitmap initializes behind the startup banner. The 80-column workbench appears pre-loaded with a verified demo message.

### Option B: From C2N Audiocassette (`c64_otp.tap`)
1. Attach `c64_otp.tap` to the Datasette (in VICE: *File → Attach tape image*).
2. Type `LOAD` and press **Play** on the Datasette, then type `RUN` once `READY.` appears.
3. Inside the Storage Menu (`F7` or `S`), press `D` to switch to **CASSETTE TAPE (DEV #1)** to load `DEMO.PT`, `DEMO.KT`, or `DEMO.CT`—or record your own files to a blank `.TAP` or physical audio cassette!

### Option C: Direct `.PRG` Load
- Drag and drop `c64_otp.prg` directly into VICE (`x64sc`), or copy to an SD2IEC / Ultimate II+.

---

## Workbench Controls

| Key | Action |
| :--- | :--- |
| `F1` or `E` | **Encrypt** (`Plaintext ⊕ Keytext → Ciphertext`, per-digit mod-10 no carry) |
| `F3` or `D` | **Decrypt** (`Ciphertext ⊖ Keytext → Plaintext` numeric + CT-FOX Plain English) |
| `F5` or `T` | **Editor Menu** — type plain English (auto-encoded via CT-FOX), enter raw 2-digit groups, or reload demo |
| `F7` or `S` | **Storage Menu** — Save/Load Plaintext, Ciphertext, or Keytext to **Floppy Disk `#8`** or **Cassette `#1`**, plus Disk Directory (`$`) |
| `+` / `.` / `CRSR DN` | Scroll forward **+48 groups** across all columns |
| `-` / `,` / `CRSR UP` | Scroll back **−48 groups** across all columns |
| `K` | **Random Keytext Generator** — SID Voice 3 noise (`$D41B`) + CIA1 timer jitter (`$DC04`) with unbiased rejection sampling |
| `C` | **Clear / Burn Buffers** — zero Plaintext, Ciphertext, Keytext, or all RAM buffers for OTP hygiene |
| `R` | Refresh all 4 windows |
| `M` or `H` | **Help & CT-FOX Reference Card** |
| `Q` | Clean exit (restores VIC-II Bank 0 text mode and default `MEMTOP`) |

> **Tip for Backslash (`\`, CT-FOX code `53`):** On a Commodore 64 keyboard (and VICE positional/symbolic mappings), press the **`£` (Pound)** key (PETSCII `92` / `$5C`). The custom 4×8 hires font renders it as an authentic `\`.

---

## PETSCII `SEQ` File Format (Disk & Tape)

All saved files are human-readable PETSCII sequential text files with a self-identifying header line and 6 two-digit groups per row:

```text
;CT-FOX PT
20 39 39 20 22 30
46 20 39 46 23 20
```

- Header tags: `;CT-FOX PT` (Plaintext), `;CT-FOX CT` (Ciphertext), `;CT-FOX KT` (Keytext).
- Raw headerless numeric files created externally are also accepted automatically.

---

## Rebuilding After Edits

If you modify `c64_otp.bas`, regenerate `c64_otp.prg`, `c64_otp.d64`, `c64_otp.tap`, and `screen_preview.png` with:

```bash
node build_media.js
```
