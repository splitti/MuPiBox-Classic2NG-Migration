# Raspberry Pi acceptance checklist / Praxistest

[Deutsch](ANLEITUNG.md) | [English](GUIDE.en.md)

**Status: pending / ausstehend.** Automated offline checks are not a substitute for testing on real hardware. Use disposable copies of both supported Classic layouts; retain the originals. Check a representative media library and multi-user installation as well as an empty library. Record results separately for each model, OS version and configuration. Do not mark anything passed without evidence.

| Test / Prüfung | Result / Ergebnis |
| --- | --- |
| Classic 5.0 test card boots; external raw image verified | Pending |
| Classic 5.1 test card boots; external raw image verified | Pending |
| Read-only preflight, correct download and pinned SHA256 | Pending |
| Insufficient storage, corrupt package and unsupported OS rejected before installation | Pending |
| External backup and private permissions; no NAS mount copied | Pending |
| Pre-install cancellation restores Classic services and cron jobs | Pending |
| NG installs, backend starts and reboot succeeds | Pending |
| Display, touchscreen, audio, volume, hardware buttons, power and network | Pending |
| Local library, categories, compatible references and NFC/RFID | Pending |
| Profiles, local playback checkpoints and manual review of parental controls | Pending |
| Empty library and optional no-media migration | Pending |
| Provider reauthentication; compatible playback; deferred Spotify checkpoint workflow | Pending |
| Finalization blocked before reboot; Classic services, timers and cron jobs inactive afterwards | Pending |
| No unexpected loss of separate media/data; unrelated services and packages preserved | Pending |
| Verified external quarantine archive; local purge; NG remains healthy | Pending |
| APT simulation and explicitly selected safe package removal | Pending |
| Offline SD recovery on a separate test card; Classic boots again | Pending |
| Interrupted installation and cleanup recovery on disposable cards | Pending |

## Report template / Testbericht

- Script release / Script-Version:
- NG package / NG-Paket:
- Classic version and layout:
- Raspberry Pi, display, audio/HAT:
- DietPi version and architecture:
- Test library (synthetic or anonymized):
- Test step, expected result, observed result:
- PASS / FAIL / BLOCKED / NOT TESTED:
- Sanitized error details:

Do not publish private backup archives, credentials or personal data. Use the repository issue tracker for sanitized findings. Release approval requires actual end-to-end migration, hardware operation and recovery evidence; this checklist itself is not approval.
