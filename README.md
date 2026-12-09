# 🗜️ UPX_Soft

<div align="center">

**Two terminal launchers that run UPX across a drive or a folder**

Pick a scope, let the script walk it, and every `.exe` it finds is handed to `upx --best` in place.

[![Python](https://img.shields.io/badge/Python-3-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Windows](https://img.shields.io/badge/Platform-Windows-0078D6?style=for-the-badge&logo=windows&logoColor=white)](https://www.microsoft.com/windows)
[![UPX](https://img.shields.io/badge/UPX-packer-4B4B4B?style=for-the-badge)](https://github.com/upx/upx)
[![pywin32](https://img.shields.io/badge/pywin32-Win32_API-5C2D91?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/mhammond/pywin32)
[![colorama](https://img.shields.io/badge/colorama-console_colour-2E8B57?style=for-the-badge)](https://github.com/tartley/colorama)
[![License](https://img.shields.io/github/license/4q4r/UPX_Soft?style=for-the-badge&logo=gnu&logoColor=white)](LICENCE)

[Features](#-features) · [How it works](#-how-it-works) · [Project structure](#-project-structure) · [Usage](#-usage) · [Limitations](#-limitations--safety) · [License](#-license)

</div>

---

## 📑 Table of Contents

- [Features](#-features)
- [How It Works](#-how-it-works)
- [Project Structure](#-project-structure)
- [Requirements & Installation](#-requirements--installation)
- [Usage](#-usage)
- [Limitations & Safety](#-limitations--safety)
- [License](#-license)

---

## ✨ Features

- **Two scopes, one engine.** `UPX Soft Global.py` sweeps every drive except the system one; `UPX Soft Target.py` sweeps a single path you type in. Both share the same per-folder loop and the same UPX call.
- **Recursive discovery.** Every folder is visited with `os.walk` and checked with a per-folder `*.exe` glob, so executables in subfolders are found too.
- **System-drive guard.** The Global launcher drops `%SystemDrive%` before walking; the Target launcher refuses to work inside it (edge cases are listed under [Limitations](#-limitations--safety)).
- **Live progress in the console title.** The window title switches between `UPX Soft by httpshotmaker`, `Folders found: N` and `Working with <path>` while the scan runs.
- **Coloured console UI.** A red ASCII-art banner and green status lines drawn with `colorama`; the Target launcher asks for a path with a plain `input()` prompt.
- **Tunable pacing.** Two sleep values in `config.py` throttle the scan: one per drive, one per folder.
- **No state anywhere.** No flags, no config format, no log file, no dry-run cache — the only output is what UPX does to the files on disk.

## ⚙️ How It Works

```mermaid
flowchart TB
    A(["python 'UPX Soft Global.py'<br/>or python 'UPX Soft Target.py'"]) --> B{"Which launcher?"}

    B -->|"Global"| C["GetLogicalDriveStrings()"]
    C --> D["Drop %SystemDrive%<br/>walk every other drive"]

    B -->|"Target"| E["input(): drive or folder path"]
    E --> F["walk the given path"]

    D --> W["Visit one folder"]
    F --> W

    W --> X{"*.exe in this folder?"}
    X -->|"no"| W
    X -->|"yes"| Y{"Target only:<br/>folder on %SystemDrive%?"}
    Y -->|"yes"| Z["Print refusal, stop the run"]
    Y -->|"no"| U["os.system('upx --best file')<br/>one file at a time"]
    U --> W
```

Request flow:

1. On import, the script reads `drv` and `fol` from `config.py`, sets the console title to `UPX Soft by httpshotmaker`, clears the screen and draws the banner.
2. The launcher chooses its scope. Global enumerates logical drives and skips the one that matches `%SystemDrive%`; Target reads a single path from `input()`.
3. `os.walk` visits each folder and `glob` collects the `*.exe` files directly inside it. Folders without executables are skipped silently.
4. For every match the screen is cleared, the banner is redrawn, the title shows `Working with <file>`, and `os.system('upx --best "<file>"')` runs synchronously — the scanner waits for UPX to finish before moving on.
5. Nothing is recorded and no exit code is read; the result of a run is whatever UPX wrote to the files, plus whatever its own output showed before the screen was cleared for the next file.

## 📂 Project Structure

```text
UPX_Soft/
├── UPX Soft Global.py    launcher: every drive except the system one
├── UPX Soft Target.py    launcher: one path read from the prompt
├── config.py             two scan delays: drv (per drive), fol (per folder)
├── upx.exe               bundled Windows UPX binary, invoked as `upx`
├── LICENCE               GNU General Public License v3.0
└── README.md
```

## 🧰 Requirements & Installation

| Requirement | Needed by | Why |
| :-- | :-- | :-- |
| Windows | both | `ctypes.windll` and `win32api` are Windows-only |
| Python 3.6+ | both | the scripts use f-strings |
| [`colorama`](https://github.com/tartley/colorama) | both | `Fore` colour constants |
| [`pywin32`](https://github.com/mhammond/pywin32) | Global only | `win32api.GetLogicalDriveStrings` |
| `upx` | both | invoked by bare name through `os.system` |

Install the two Python packages:

```bat
py -m pip install pywin32 colorama
```

`UPX Soft Target.py` needs only `colorama`; `pywin32` is imported by the Global launcher.

Run a launcher from the repository folder, so the bundled `upx.exe` is found:

```bat
cd path\to\UPX_Soft
python "UPX Soft Global.py"
```

Neither script contains a path to UPX. `os.system` passes `upx --best "<file>"` to the shell, which looks in the current directory first and then on `PATH`. The repository keeps `upx.exe` next to the scripts, so running from that folder works; running from anywhere else requires UPX on `PATH`.

## 🚀 Usage

### Global: the whole machine

`UPX Soft Global.py` takes no input. It asks Windows for the logical drive list, skips the drive that contains `%SystemDrive%`, and walks everything else, pausing `drv` seconds before each drive and `fol` seconds before each folder. The console warns, in Russian, that the run may take a long time; on a full disk with many executables it will.

### Target: one path

`UPX Soft Target.py` prints a prompt and waits for one line of input. The prompt text is in Russian; the accepted shape is a drive or a folder, for example `D:` or `D:\myfolder`. The prompt also mentions a program path, but the script hands the value to `os.walk`, which yields nothing for a file — pass a drive or a folder.

If a folder inside the path turns out to contain executables and that folder lies on `%SystemDrive%`, the script prints a refusal and stops the whole walk.

| | `UPX Soft Global.py` | `UPX Soft Target.py` |
| :-- | :-- | :-- |
| Scan scope | every logical drive except `%SystemDrive%` | the single path you enter |
| Input | none | interactive prompt |
| Needs `pywin32` | yes | no |
| System drive | dropped before the walk starts | refused per folder, then the run stops |
| `drv` delay | before each drive | not used |
| `fol` delay | before each folder | before each folder |

### Tuning the scan

`config.py` holds the only two settings. Values are read at import, so restart the launcher after editing.

| Knob | Default | Unit | Applied |
| :-- | :-- | :-- | :-- |
| `drv` | `1` | seconds | before a new drive is walked (Global only) |
| `fol` | `0.01` | seconds | before each folder is inspected (both launchers) |

The comments in `config.py` are in Russian; the values themselves are plain numbers.

## ⚠️ Limitations & Safety

- **Files are compressed in place.** The command is `upx --best "<file>"` with no `-k` and no `-o`, so UPX replaces each executable and keeps no backup. There is no dry run and no undo.
- **Exit codes are ignored.** `os.system` is called for its side effect; a file that UPX refuses (already packed, unsupported format, access denied) is not reported by the launcher, and the scan moves on.
- **The system-drive guard has edges.** Global tests `%SystemDrive%` as a substring of the drive string and skips that drive entirely. Target performs the test per folder, only after finding executables there, and then `break`s out of the whole walk — so it can traverse a large part of the system drive before stopping.
- **Every logical drive means every logical drive.** Global walks whatever `GetLogicalDriveStrings` returns apart from the system drive, including removable and mapped network drives, at `drv` seconds per drive and `fol` seconds per folder.
- **A committed Windows binary.** `upx.exe` (about 400 KB, a PE32+ x86-64 console executable) lives in the repository. The repository does not state which upstream UPX release it came from, so compare it with a UPX build you trust before running it.
- **You are packing software you may not own.** UPX's own documentation says to use it on trusted files only. Repacking third-party executables can breach their licences, and packed binaries commonly trip antivirus heuristics because packing is also what malware does.
- **Console colours depend on the terminal.** The scripts use `colorama`'s `Fore` constants but never call `colorama.init()`, so ANSI support is whatever the host console provides.

The original README's 2022 screenshots are still hosted by GitHub: [Global](https://user-images.githubusercontent.com/80145620/167182012-3e7ea2ca-78e3-4007-a884-393f6bca3864.png) · [Target](https://user-images.githubusercontent.com/80145620/167182091-847133cd-e0e5-4d06-95dc-a8aa973192cd.png).

## 📄 License

This repository is distributed under the **GNU General Public License v3.0** — the full text is in [`LICENCE`](LICENCE), and it is the licence GitHub reports for the project. Original author: **httpshotmaker** (2022), as stated in the console banner and the previous README. An earlier README carried a free-use-with-attribution notice; the `LICENCE` file added in the last commit is the repository's licence.

The bundled `upx.exe` is a build of [UPX](https://github.com/upx/upx), which is distributed under its own upstream licence — check the upstream project for its terms.
