<h1 align="center">
  <img src="extras/livearea/pic0.png" alt="ILLUSIA 2 PS Vita Banner" width="700"><br>
  ILLUSIA 2 · PS Vita Port
</h1>

<p align="center">
  <b>Native port of ILLUSIA 2 (Gamevil) for PlayStation Vita and PlayStation TV.</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Platform-PS%20Vita%20%7C%20PS%20TV-003791.svg?style=flat-square&logo=playstation" alt="Platform" />
  <img src="https://img.shields.io/badge/Origin-Android-3DDC84.svg?style=flat-square&logo=android" alt="Origin" />
  <img src="https://img.shields.io/badge/Title%20ID-ILLUSIA02-ff69b4.svg?style=flat-square" alt="Title ID" />
  <img src="https://img.shields.io/badge/Engine-Gamevil%20Nexus2-brightgreen.svg?style=flat-square" alt="Engine" />
  <img src="https://img.shields.io/badge/Renderer-vitaGL-orange.svg?style=flat-square" alt="Renderer" />
  <img src="https://img.shields.io/badge/Status-WIP-red.svg?style=flat-square" alt="Status" />
</p>

<p align="center">
  <a href="#-description">Description</a> •
  <a href="#-features">Features</a> •
  <a href="#-controls">Controls</a> •
  <a href="#-installation">Installation</a> •
  <a href="#-known-issues">Known Issues</a> •
  <a href="#-building-from-source">Build</a> •
  <a href="#-credits">Credits</a>
</p>

---

## 📖 Description

An ARM dynamic binary loader and native wrapper of **ILLUSIA 2** (Android v1.0.3, Gamevil) for the **PlayStation Vita**
and **PlayStation TV**, using [so-loader](https://github.com/TheOfficialFloW/so-loader) and
[vitaGL](https://github.com/Rinnegatamante/vitaGL). The game's `libgameDSO.so` runs on the Vita, with the Android
environment it needs provided by the port (JNI and Dalvik `ArrayObject` bridges, input and rendering HAL).

---

## 🎮 Status & Playability

**Status: Work in progress (WIP).**

- **Execution**: the engine boots and runs without crashing. Crashes were resolved in the JNI and Dalvik
  `ArrayObject` bridges and in native patches.
- **Release notes**: [`RELEASE_v1.0.0.md`](RELEASE_v1.0.0.md) describes the full boot flow (title, main menu,
  cutscenes, in-game), saves, and audio as working. The README's known-issues list still says asset and scene loading
  is incomplete. The two statements need to be reconciled on the next console run.
- **Known issues**: asset and scene loading is still being hooked and polished. In-game menus and stage rendering may be
  partially displayed or missing textures during transitions.

### Changelog highlights (v1.0.0)

- Boot flow: title to main menu to cutscenes to in-game, without startup crashes.
- Terrain, NPCs and the player character load and render in gameplay and in scrolling-background cutscenes.
- Movement and collision match the original engine (no falling through platforms, no false "solid tile" lockups,
  no infinite cutscene loops).
- Save games write to and load from `ux0:data/illusia2/saves/`, including a fix for a struct layout bug that made the
  save-size check fail silently.
- Audio: multi-channel mixer on a dedicated thread (`Tremor` / `libvorbisidec`) through `SceAudioOut`, with looping
  ambient / BGM separated from one-shot sound effects, a soft limiter instead of hard clipping, and correct sound-id
  resolution.
- LiveArea (`icon0`, `bg0`, `pic0`, `startup`) and VPK packaging.

---

## ✨ Features

| Feature | Status | Notes |
| :--- | :---: | :--- |
| Boots to gameplay | ✅ | Title, main menu, cutscenes and in-game (v1.0.0 release notes; device dumps in `logs/`). |
| Graphics / renderer | 🟡 | vitaGL. Menus and stages can show missing textures during transitions. |
| Audio & music | 🟡 | Mixer and BGM / SFX separation in v1.0.0; some music fixes are not yet verified on console (`PORTING_PLAN.md`). |
| Video / cutscenes | 🟡 | Scrolling-background cutscenes work; <!-- TODO: confirm video playback -->. |
| Physical buttons | ✅ | D-Pad, Cross / Circle / Square / Triangle, L / R, Select, Start. |
| Analog sticks / camera | ✅ | Left stick moves and navigates menus. |
| Touch screen | ✅ | Native touch and on-screen UI. |
| Button remapping / port menu | 🧪 | Start + Select menu with remapping, language and frame rate; <!-- TODO: confirm on console -->. |
| Save data | ✅ | `ux0:data/illusia2/saves/`. |
| Native trophies | ❌ | Not documented in this repo. |
| Languages | 🧪 | English original, plus a Spanish / Portuguese translation pack. Switching in game is pending console confirmation. |
| Performance | ❔ <!-- TODO --> | No measured numbers in the repo. |
| Online / IAP / ads | ➖ | Not documented in this repo. |
| PS TV | 🧪 | Same VPK; not tested on PS TV. |

Legend: `✅ Working (verified on console) · 🧪 Implemented, not yet verified on console · 🟡 Partial · ❌ Not working · ➖ Not applicable · ❔ Not documented yet`

---

## 🎯 Controls

| Button | Action |
| :--- | :--- |
| **D-Pad / Left Stick** | Movement / Menu Navigation (Up = Jump) |
| **Cross (✕)** | Attack / OK |
| **Circle (○)** | Game menu / Cancel |
| **Square (□)** / **Start** | Mini map / World map (Menu key) |
| **Triangle (△)** | Change quick slot (#) |
| **L Trigger** / **R Trigger** | Jump left (1) / Jump right (3) |
| **Select** | Soft key 2 |
| **Start + Select** | PS Vita controls / settings menu (game pauses) |
| **Select + R** | Frame rate: 60 FPS / ORIGINAL |
| **Touchscreen** | Native Touch / On-Screen UI interaction |

All buttons can be remapped from the **Start + Select** menu (saved to `ux0:data/illusia2/controls.txt`, hand-editable).
Quick slots 7 / 9 / 0 / * and Quick save are unbound by default. The rear touch panel quadrants can be bound as L2 / R2
(top) and L3 / R3 (bottom). Use the menu's **Exit game** row or the PS button to quit.

### Text language

The Start + Select menu has a **Text language** row (ENGLISH / ESPANOL / PORTUGUES) that switches menus, popups,
help, items, skills, quests, maps and story dialogue **instantly, without restarting**. It needs the translation pack
(`illusia2_vita_traduccion_ES_PT.zip`, distributed separately) extracted into `ux0:data/` so that
`ux0:data/illusia2/assets/data/spa/` and `.../por/` exist.

The original `data/Eng/` files are never modified, and any missing file falls back to English. Accented letters
(á é í ó ú à â ê ô ã õ ñ ü ç, their uppercase forms, ¿ and ¡) are drawn by the port's own text renderer, composed from
the same 8x8 font as the rest of the text. Any other accent, or a string that would not fit its fixed-size slot, is shown
without diacritics. The Help pages "Game Questions", "Warning Details" and "Product Information", which the English
release left in Korean, are translated too. Text baked into images (title menu, HUD labels) stays as it is. Saves are not
affected: the game's own language setting stays English.

---

## 📋 Prerequisites

1. A PS Vita or PS TV with the **VitaShell** installer.
2. A legally purchased copy of **ILLUSIA 2 (v1.0.3)** for Android (APK).
3. Optional: the Spanish / Portuguese translation pack (`illusia2_vita_traduccion_ES_PT.zip`), distributed separately.

---

## 📦 Installation

1. Install the VPK using **VitaShell**.
2. Open the `.apk` file with any archive manager (such as 7-Zip, WinRAR, or `unzip`).
3. Extract `lib/armeabi/libgameDSO.so` and place it in:
   ```text
   ux0:data/illusia2/libgameDSO.so
   ```
4. Extract the contents of the `assets/` folder from the APK and copy them into:
   ```text
   ux0:data/illusia2/assets/
   ```
5. Launch the game from the LiveArea.

### Final File Structure in `ux0:data/illusia2/`

```text
ux0:data/illusia2/
├── libgameDSO.so    <- lib/armeabi/ in the APK
├── assets/          <- assets/ folder from the APK (plus optional translation folders spa/ and por/)
├── saves/           <- save games (created at runtime)
└── controls.txt     <- button bindings (created from the Start + Select menu)
```

---

## 🐛 Known Issues

- **Asset and scene loading** is currently incomplete. The resources and rendering pipeline are still being hooked and polished.
- **In-game menus and stage rendering** may be partially displayed or missing textures during transitions.
- **Pending console checks** (`PORTING_PLAN.md`): live language switching without a crash (with a window open), accented
  glyphs in dialogue, popups and objects, and Help pages 9–11. The music-menu and ambient fix is also awaiting console
  confirmation.
- **Logs and crash dumps**: device crash dumps (`Illusia2-psp2core-*.psp2dmp`) and their `.analysis.txt` files are kept
  in `logs/`.

---

## 🔨 Building from Source

### Prerequisites

- [VitaSDK](https://vitasdk.org/) installed and configured in your environment (`$VITASDK`).
- [vitaGL](https://github.com/Rinnegatamante/vitaGL) installed in your VitaSDK sysroot.
- `libvita2d`, `libvorbisidec` (Tremor), `libpthread-embedded`, `so_util`, `fios2`.

### Compilation

```bash
mkdir build && cd build
cmake ..
make -j$(nproc)
```

This produces `illusia2.vpk`, ready for installation (VPK name `illusia2`, Title ID `ILLUSIA02`, version `01.00`).

### Translation packs

Translation packs are built from the untouched English files of the APK (extracted to `ILLUSIA-2-v1-0-3/`) and the
templates in `illusia2_translation/es` and `illusia2_translation/pt`:

```bash
python3 scripts/illusia2_lang.py test       # identity repack of every source file
python3 scripts/illusia2_lang.py build es   # -> ux0_data/illusia2/assets/data/spa/
python3 scripts/illusia2_lang.py build pt   # -> ux0_data/illusia2/assets/data/por/
python3 scripts/illusia2_lang.py zip        # -> build/illusia2_vita_traduccion_ES_PT.zip
```

---

## 📁 Project Structure

- `source/`: loader and HAL (input, rendering, audio, saves).
- `lib/`: auxiliary libraries <!-- TODO: confirm contents -->.
- `patches/`, `scripts/`, `crash_tools/`: patches, translation and tooling scripts, crash analysis.
- `illusia2_translation/`: translation templates for `es` and `pt`.
- `extras/`: LiveArea assets (`pic0.png` is the banner) and screenshots.
- `decompiled/`, `disasm/`: analysis output; not game assets.
- `PORTING_PLAN.md`: living plan and console-check list.
- `RELEASE_v1.0.0.md`: release notes for v1.0.0.

---

## 📜 Disclaimer

This repository does **not** contain any proprietary assets, game code, audio, or binaries owned by Gamevil. Users must
supply their own legally acquired `libgameDSO.so` and game asset files from the original Android release.

---

## ☕ Support My Work

This project is **free** and will stay free. If you enjoy it, a tip from **$1** helps me keep porting games to the PS Vita:

<p align="center">
  <a href="https://ko-fi.com/metalsyntax"><img src="https://ko-fi.com/img/githubbutton_sm.svg" alt="Support me on Ko-fi"></a>
</p>

- **Ko-fi:** [ko-fi.com/metalsyntax](https://ko-fi.com/metalsyntax)
- **PayPal:** [paypal.me/MetalSyntax](https://paypal.me/MetalSyntax)
- **Bitcoin (BTC):** `133HdCsaWxdjTfmwpgGVykByhNBV338uRc`

**Ko-fi supporters get:**
- **Early access** to new ports before their public release (test builds of upcoming projects).
- **Data preparation scripts and step-by-step guides** to set up your own game files for each new port.
- A say in which games I port next.

> Game files are never distributed. You always need your own legally obtained copy of the game.

---

## 👥 Credits

- **Gamevil**: original developer of *ILLUSIA 2*.
- **TheFloW**: the original `so-loader` concept, dynamic linker implementation, and libc bridge.
- **Rinnegatamante**: [vitaGL](https://github.com/Rinnegatamante/vitaGL) and contributions to the PS Vita homebrew ecosystem.
- **vitasdk developers**: the homebrew toolchain.

---

## 📄 License

The project is licensed under the MIT License (see [LICENSE](LICENSE)). The license file names Andy Nguyen as copyright
holder. The game itself is not covered by this license.
