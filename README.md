# FileDetector (C) — Educational File Suspicion Scanner

*Author:* Raghav Mishra  
*Purpose:* Educational detection/demonstration tool — scans files for suspicious signs (heuristic), can back up files, and logs results.

> *Important:* This project is only for *defensive / educational* purposes. It *does not* contain ransomware/encryption code and must *not* be used for harmful purposes. Do not run on production servers or sensitive live systems without permission.

## Features
- Heuristic scan for suspicious signs:
  - Suspicious file extensions (configurable list)
  - Shannon entropy calculation (high entropy = possible encryption/compressed)
  - Keyword search for suspicious strings commonly seen with ransomware drop notes
  - Simple FNV-1a file hash as an ID
- Backup module to copy files to backups/ with timestamp
- CSV logging module to record scan results
- Console menu to scan files, backup, view logs

## Files
- main.c — program entry and menu
- scan_module.c/.h — scanning heuristics and utilities
- backup_module.c/.h — backup support
- log_module.c/.h — CSV logging
- Makefile — build rules

## Build
Requires a C compiler (tested with gcc), POSIX-like environment (Linux/macOS). Works on Windows with MSYS / WSL / MinGW with minor path adjustments.

```bash
make
./filedetector
