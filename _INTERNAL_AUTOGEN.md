# VER10A Internal (Auto-Generated)

This file is written automatically by VER10A at startup.
Do not edit it manually; it may be overwritten.

Generated (UTC): 2026-04-24T14:37:47Z
Script: C:\Users\edward\OneDrive - Alpa Lumber\Desktop\Testing\BAKVER10A\VER10A.pyw
Script modified (UTC): 2026-04-23T17:15:01Z

## Key Invariants (keep in sync)
- Rotate-only outputs use a trailing 'R' marker: <name>R.CDT
- Reprocess outputs use incrementing leading prefixes: R1.<name>.CDT, R2.<name>.CDT, ... (legacy R. is treated as R1.)
- Script-local temp root is VER10A_TMP/ next to the script; per-run subfolders should self-delete

## Internal Reference Paths
- crash_recovery_path: Reference/CRASH_RECOVERY.md
- autogen_path: Reference/_INTERNAL_AUTOGEN.md

## Runtime Locations
- config.json: C:\Users\edward\OneDrive - Alpa Lumber\Desktop\Testing\BAKVER10A\config.json
- log: C:\Users\edward\OneDrive - Alpa Lumber\Desktop\Testing\BAKVER10A\VER10A_DEBUG.LOG
- script temp root: C:\Users\edward\OneDrive - Alpa Lumber\Desktop\Testing\BAKVER10A\VER10A_TMP

## Debugging Workflow (Hard Rule)
- When diagnosing *any* issue (NL/GL/SL/STA drift, missing outputs, gated flyover, sanity failures), start with VER10A_DEBUG.LOG.
- The GUI per-output log (e.g., OUT/<panel>_processing.log) is useful context, but VER10A_DEBUG.LOG is authoritative for what the script actually decided.
- If a new invariant or recurring failure mode is discovered, update the generator in VER10A.pyw so this document stays current (do not hand-edit this file).
