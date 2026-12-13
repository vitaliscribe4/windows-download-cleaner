# Windows Download Cleaner

A lightweight local Windows PowerShell utility to organize a cluttered `Downloads` folder into clean category folders and optional `YYYY-MM` subfolders—with a safe dry-run preview enabled by default.

## Key Features

- **Dry-run preview by default (`$DryRun = $true`):** Shows every planned file move before anything is actually moved or overwritten.
- **Category & date organization:** Sorts files into `Documents`, `Images`, `Archives`, `Programs`, `Media`, `Code_Config`, `Network_Tools`, and `Other`, with optional `YYYY-MM` subfolders.
- **Safe collision handling:** Appends suffixes like `_1`, `_2`, etc. instead of silently overwriting existing files.
- **Smart skips:** Ignores active/incomplete downloads (`.crdownload`, `.part`, `.tmp`, `.partial`, `.download`, `.ini`, `.lnk`), recent files (`$MinAgeHours`), and system files.
- **100% local & 1-click start:** Runs locally using built-in Windows PowerShell and includes `Start-Cleaner.bat` plus `README.txt`.

## Example Dry-Run Output

Because `$DryRun = $true` is enabled by default, the script previews every planned action without moving or overwriting any files until you explicitly switch it off:

```text
[DRY-RUN] setup_tool.exe -> Programs\setup_tool.exe
[DRY-RUN] invoice_q4.pdf -> Documents\2026-12\invoice_q4.pdf
[DRY-RUN] project_backup.zip -> Archives\2026-12\project_backup.zip
[DRY-RUN] screenshot.png -> Images\2026-12\screenshot.png
[DRY-RUN] report.pdf -> Documents\2026-12\report_1.pdf (name collision avoided)
[SKIP]    active_download.crdownload (incomplete / active download)
[SKIP]    fresh_file.tmp (within $MinAgeHours window)
```

## Quick Start

1. Extract `Download-Cleaner-EN.zip` to a local folder.
2. Run `Start-Cleaner.bat` to preview changes in dry-run mode.
3. Review the output and set `$DryRun =$false` in `Download-Cleaner.ps1` once you are ready to apply moves.

## Ready-to-Run Package

Get the packaged version (`Download-Cleaner-EN.zip`) with the 1-click launcher and documentation on Gumroad:
https://vitaliscribe4.gumroad.com/l/windows-download-cleaner
