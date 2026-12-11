DiskOptimizer 1.0.7 expands the native **System Cleanup** engine (`src/cleanup.rs`) with a dedicated **User Temp** cleanup target (`%LOCALAPPDATA%\Temp`), enabling one-click removal of sandboxed browser profile leftovers (`scoped_dir*`) and stray temporary working directories directly from the elevated UI.

## Highlights

- **User Temp Cleanup Target (`%LOCALAPPDATA%\Temp`)** — Added a seventh target (`CleanItemTemp`) to the **System Cleanup** tab covering `%LOCALAPPDATA%\Temp`, including sandboxed browser/Electron profile folders (`scoped_dir*`), stray `tempfile` working directories, and compiler temporary caches.
- **Elevated Removal of Protected `scoped_dir*` Profiles** — Because `DiskOptimizer.exe` runs with an embedded `requireAdministrator` manifest, browser-created `scoped_dir*` directories that reject standard-privilege deletion (`PermissionError` / access denied) are cleanly removed, while any files currently locked by active processes are skipped safely.
- **NTFS Junction & Reparse-Point Safety (`src/cleanup.rs`)** — Both `measure_dir` and `clean_dir_contents` check `FILE_ATTRIBUTE_REPARSE_POINT` (`0x0400`) and symlinks so directory traversal never descends into NTFS junctions or mount points. Read-only attributes are cleared on demand only when initial removal fails.
- **UI & Persistent Configuration (`src/main.rs`)** — Expanded the System Cleanup card from 6 to 7 rows, included User Temp file counts and reclaimable GB in the top summary strip, and persisted the `Cleanup_Temp` toggle in `settings.txt`.
- **Six-Language Localization (`src/i18n.rs`)** — Added `CleanItemTemp` translations across English, Japanese (`日本語`), Simplified Chinese (`简体中文`), Traditional Chinese (`繁體中文`), French (`Français`), and Spanish (`Español`).

## System Cleanup Targets (v1.0.7)

| # | Target | Location | Safety / Behaviour |
|---|---|---|---|
| 1 | Glary Utilities Logs | `%APPDATA%\GlarySoft\Glary Utilities\Log` | Removes accumulated cleaner log files; locked files are skipped |
| 2 | Rust Cargo Cache | `%USERPROFILE%\.cargo\git`, `registry` | Reclaims crate/git caches while strictly preserving `%USERPROFILE%\.cargo\bin` |
| 3 | Python Package Cache | `%LOCALAPPDATA%\pip\cache`, `uv` | Clears cached wheels and package archives |
| 4 | General / AI Cache | `%USERPROFILE%\.cache` | Clears `torch`, `huggingface`, `puppeteer`, and tool caches |
| 5 | **User Temp Files** *(New)* | `%LOCALAPPDATA%\Temp` | Clears `scoped_dir*`, stray temporary folders/files; skips locked files and NTFS reparse points |
| 6 | Orphaned Windows Installers | `C:\Windows\Installer\*.msi`, `*.msp` | Direct 64-bit Win32 Registry `LocalPackage` cross-check across all user SIDs protects active apps |
| 7 | Windows WinSxS Store | `C:\Windows\WinSxS` | Runs `dism.exe /Online /Cleanup-Image /StartComponentCleanup /ResetBase` silently with live `%` streaming |

## `settings.txt` Additions

```text
Cleanup_Temp=True
```

Stored alongside the existing `Cleanup_Glary`, `Cleanup_Cargo`, `Cleanup_Python`, `Cleanup_Cache`, `Cleanup_Installer`, and `Cleanup_WinSxS` keys.

## Installation

1. Download `DiskOptimizer.exe` from this release (or build from source via `build.bat`).
2. Place it in any writable directory; `settings.txt` is created next to the executable.
3. Launch `DiskOptimizer.exe` and accept the UAC administrator prompt.

## Changelog

See [md/changelog.md](https://github.com/ussoewwin/Windows-Disk-Optimizer/blob/main/md/changelog.md) for the full version history.
