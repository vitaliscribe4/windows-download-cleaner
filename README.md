# Windows Download Cleaner

A lightweight, local Windows PowerShell utility that automatically organizes cluttered `Downloads` folders into structured category directories and optional `YYYY-MM` subfolders.

## Key Features

- **Safe Dry-Run by Default (`$DryRun = $true`):** Preview all planned file moves directly in the PowerShell console before a single file is touched.
- **Collision-Safe File Naming:** Automatically appends `_1`, `_2`, etc. if a file with the same name already exists in the target folder.
- **Active & Incomplete Download Protection:** Skips files newer than `$MinAgeHours`, system/hidden files, and temporary/incomplete extensions (`.crdownload`, `.part`, `.tmp`, `.partial`, `.download`, `.ini`, `.lnk`).
- **Structured Categories:** Sorts files into `Documents`, `Images`, `Archives`, `Programs`, `Media`, `Code_Config`, `Network_Tools`, and `Other`.
- **100% Local & Transparent:** Runs natively on Windows 10/11 without background services, subscriptions, or external cloud servers.

## What's Included in the Release Package

The ready-to-run release archive (`Download-Cleaner-EN.zip`) contains:
1. `Download-Cleaner.ps1` – Clean, readable PowerShell script with configurable paths, age thresholds, and file rules.
2. `Start-Cleaner.bat` – 1-click batch launcher for Windows 10/11 (no manual execution-policy setup required).
3. `README.txt` – Quick-start, customization, and safety guide.

## Get the Ready-to-Run Package

Download the complete package here:  
👉 **[Windows Download Cleaner on Gumroad](https://vitaliscribe4.gumroad.com/l/windows-download-cleaner)**

## Disclaimer

Designed for local folder organization on Windows. Always run in Dry-Run mode first, verify the console preview, and maintain backups of important files.
