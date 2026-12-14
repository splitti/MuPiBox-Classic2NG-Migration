# Move from Classic to NG — step by step

[Home](../README.en.md) | [Deutsch](ANLEITUNG.md)

**Experimental test version, not approved for production.** Keep your original SD card unchanged. Work on a copy so you can switch back if anything goes wrong. The script does not reboot the box automatically or remove the old installation before you have checked NG.

## 1. Prepare and back up

You need:

- A Raspberry Pi running Classic 5.0/5.1, a 64-bit ARM system and DietPi 10.7 or later.
- A spare SD card, a card reader and a computer for imaging the card.
- A separate USB drive with a Linux filesystem (e.g. ext4) supporting root ownership and private permissions. FAT/exFAT are unsuitable for the private migration backup.
- Enough free space for the full image, the additional data backup, the NG package and the archived Classic program files. The test card also needs room for NG and a second copy of local media.
- Stable power, internet access and preferably a local console or wired SSH connection.

Shut Classic down cleanly. On your computer, use a suitable disk imaging application to create an uncompressed raw image of the **entire** original SD card, not just one partition or a Classic ZIP backup. Save it as `classic.img`. Write that image to the spare card, taking care not to overwrite another drive. Check that the copy boots and contains your Classic data. Store the original card safely. Copy the image to the external backup drive.

Connect the external drive to the running Classic test box and make sure it is mounted. This guide uses `/mnt/backup` as an example; your actual path may differ. Check it:

```bash
lsblk -o NAME,SIZE,FSTYPE,MOUNTPOINTS
findmnt -T /mnt/backup
ls -lh /mnt/backup/classic.img
df -h / /mnt/backup
```

The backup path must be on a different filesystem from the system card. The `classic.img` file must be on that same external filesystem. **The script does not create the full SD image for you.** It checks its format and checksum later, not whether it really boots.

## 2. Download and check the script

Open a terminal on the Classic test box and run these commands as your normal user:

```bash
mkdir -p ~/classic2ng
cd ~/classic2ng
wget -O migrate-classic-to-ng.sh https://github.com/splitti/MuPiBox-Classic2NG-Migration/releases/download/v1.1.0-migration-rc.2-tools.1/migrate-classic-to-ng.sh
wget -O SCRIPT-SHA256SUMS https://github.com/splitti/MuPiBox-Classic2NG-Migration/releases/download/v1.1.0-migration-rc.2-tools.1/SCRIPT-SHA256SUMS
sha256sum -c SCRIPT-SHA256SUMS
```

Expected: `migrate-classic-to-ng.sh: OK`. Stop if verification fails. A checksum detects damaged or different downloads but does not independently establish the trustworthiness of the source. Use official project releases only. Review the script with `less migrate-classic-to-ng.sh` before running it.

```bash
sudo bash migrate-classic-to-ng.sh --check
```

The preflight reports architecture, DietPi version, Classic files, occupied ports and storage usage where available. It changes no services or data. Resolve all `BLOCKED` messages before continuing.

## 3. Start migration

```bash
sudo bash migrate-classic-to-ng.sh
```

Enter your external backup directory and the full SD image path when prompted, for example `/mnt/backup` and `/mnt/backup/classic.img`. The matching NG package is downloaded automatically from GitHub to the external filesystem and verified against a pinned SHA256 hash.

Alternatively, supply both paths directly:

```bash
sudo bash migrate-classic-to-ng.sh --download /mnt/backup /mnt/backup/classic.img
```

Local media are copied by default and the `generic` hardware profile is used. Append `--no-media` to skip copying local media, or select `waveshare-5-dsi` or `waveshare-4.3-dsi` if appropriate. With `--no-media`, you may need to provide local media separately in NG later. Original files are retained. Mounted NAS filesystems are not copied.

### Confirmation prompts

| Input | Meaning |
| --- | --- |
| `MIGRATE` | Confirm the verified external image and accept the limitations of partial migration. |
| New admin password | Enter twice, without visible characters: 12–128 printable ASCII characters including letters and digits. |
| `MULTIUSER` | Only if multiple profiles are detected: accept that individual libraries and parental rules are not fully isolated in NG. |
| `INSTALL` | Review the migration report and confirm the actual NG installation. |

Enter confirmation words exactly as shown, in uppercase. Do not confirm `INSTALL` if the report is not what you expected. Before installation starts, the script attempts to restore changed Classic services and cron jobs on cancellation. After installation begins, full recovery may be required.

Do not switch off the box or disconnect the network or backup drive while migration runs. Duration depends on media size. A private `mupibox-classic-XXXXXXXX` directory is created on the external drive; its path is shown at the end.

## 4. Test NG — do not delete anything yet

After `NG installed and data imported`, reboot manually:

```bash
sudo reboot
```

Open NG on the display and the admin interface using the box's IP address in a browser. Sign in with your new admin password. Check display, touch, audio, volume, network, buttons, standby, media, categories, profiles, playback checkpoints and NFC/RFID. Relink music providers and test playback. Verify PINs and parental controls before children use the box. A successful backend health check alone is not sufficient.

| Data | What to expect |
| --- | --- |
| Local media | Supported files are copied by default; originals remain. |
| Categories and references | Compatible local, Spotify, radio, podcast, Audible, Jellyfin and TIDAL entries; playback depends on NG support and authentication. |
| Profiles and progress | Profiles and reliably matched local playback checkpoints; not all individual settings and contents become active. |
| NFC and settings | Unambiguous mappings and selected volume, timeout and time-limit settings; configure readers and check hardware. |
| Not fully migrated | Provider credentials, PINs, individual libraries/parental rules, NAS connections, themes and hardware settings. Some Spotify checkpoints can be resolved later. |

For multiple Classic users, the active library becomes NG's shared library. Other libraries are privately backed up. Individual profile exports are kept in the backup; they do not prove that all per-user rules have been migrated. See the [technical documentation](classic-ng-migration-development.md).

## 5. Remove the Classic installation

Only once you are satisfied with NG, log in to the terminal again as the same user:

```bash
cd ~/classic2ng
sudo bash migrate-classic-to-ng.sh --finalize
```

Confirm with `CLEANUP`. A real reboot since migration and healthy NG services are mandatory. Known Classic application paths (including 5.0), old controllers, the Classic TIDAL environment, Classic systemd units and cron jobs are removed from active use, disabled or masked. Program files are initially moved to a private quarantine on the system card. Shared services such as PM2 and Lighttpd are disabled during migration, not unconditionally uninstalled.

If the original external drive is still mounted and you also want to remove the local quarantine:

```bash
sudo bash migrate-classic-to-ng.sh --purge-classic
```

Confirm with `REMOVE-CLASSIC`. The script rechecks the full SD image and Classic ZIP, creates and verifies an external archive named `classic-quarantine.tar`, and only then deletes the local quarantine. Separate personal media and data directories are not automatically deleted. Keep the external backups.

### Unnecessary software packages

```bash
sudo bash migrate-classic-to-ng.sh --cleanup-plan
```

This lists installed candidates and simulates removal. Nothing is deleted. If you have established that a listed package is no longer needed, remove it explicitly. Example **only if Chromium is actually unnecessary**:

```bash
sudo bash migrate-classic-to-ng.sh --purge-packages chromium
```

The script repeats the APT simulation and requires `PURGE`. Additional package removals and installations are refused. There is no automatic `autoremove` or unconditional deletion of Node.js, npm or shared services.

## 6. Errors or cancellation — what to do

```bash
cd ~/classic2ng
sudo bash migrate-classic-to-ng.sh --status
```

| Status / message | What to do |
| --- | --- |
| No migration state / `BLOCKED` | Check prerequisites; if no state exists, no state directory has been created yet. |
| `preparing`, `stopping-classic`, `backup` | Do not start a parallel migration. If migration has stopped in `stopping-classic` or `backup`, `--rollback` with `ROLLBACK` can attempt to restore the previous services. |
| `cancelled`, `recovery-needed` | Verify recovery; do not blindly retry. Use the original card if needed. |
| `installing`, `importing` | NG installation has started. No safe live rollback; use the external image or original card. |
| `awaiting-boot` | Reboot and check functionality. |
| `finalizing` | Cleanup was interrupted; inspect state and backup, do not delete files manually. |
| `finalized` | Classic cleanup completed; local quarantine may still exist. |

The simplest recovery is to shut down cleanly, remove the test card, insert the unchanged original card and boot. Alternatively, restore the full image to a separate card using a computer. The included Linux recovery helper is for experienced users; see the [technical documentation](classic-ng-migration-development.md#failure-handling-and-remaining-release-blockers). It overwrites the selected target device completely. Never select the running system disk.

When reporting an [issue](https://github.com/splitti/MuPiBox-Classic2NG-Migration/issues), include Classic version, DietPi version, Pi model, script version, migration state and sanitized error messages. Never publish complete backups, credentials, PINs, personal media or unredacted logs.

## 7. Import data if NG is already installed

In-place migration is not needed. A compatible NG build can import a Classic ZIP via Admin → Maintenance → Restore. Back up NG first: the import may replace portable content and overwrite media with the same filename. Portable Restore migrates fewer settings than the in-place workflow and rejects empty libraries. See the [technical documentation](classic-ng-migration-development.md#restore-on-an-existing-ng-installation).

## Command reference

| Command (`sudo bash migrate-classic-to-ng.sh …`) | Purpose |
| --- | --- |
| `--check` | Read-only preflight |
| No arguments / `--download` | Interactive download and migration |
| `--status` | Show migration phase |
| `--rollback` | Attempt to restore Classic services before installation begins |
| `--finalize` | Remove Classic from active paths after reboot and verification |
| `--purge-classic` | Archive and verify quarantine externally, then delete local quarantine |
| `--cleanup-plan` | Simulate package removal |
| `--purge-packages PACKAGE` | Remove explicitly reviewed packages |
| `--help` | Show all options |

Current version: standalone script `v1.1.0-migration-rc.2-tools.1`, NG package `1.1.0-migration-rc.2`. Both remain test releases. See the [hardware test checklist](HARDWARE-TEST.md) for pending verification.
