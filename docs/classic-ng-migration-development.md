# Classic → NG: staged migration (development)

For everyday use, see the [German guide](ANLEITUNG.md) or [English guide](GUIDE.en.md). Hardware acceptance remains pending; see [test checklist](HARDWARE-TEST.md). The commands and limitations below are intended for developers and experienced testers.

This is an experimental in-place migration implementation, **not production-ready**.
Do not test on the only copy of a family's library. Keep an external
Classic full backup and, for OS changes, a bootable SD-card image.

## Restore on an existing NG installation

In NG Admin → Maintenance → Restore, select a Classic ZIP and optionally
enable media restoration. The backend recognizes the Classic configuration
and either the 5.0 or the 5.1 library path. It returns a preview without
changing the target. Confirm the experimental partial import explicitly.
The archive is uploaded a second time for the import; the existing NG
restore pipeline checks the staged database and media and takes its safety
database snapshot. Only portable contents are replaced; the current NG
device settings and credentials remain. Existing media files of the same
name may be replaced; back up NG before proceeding. No Classic application
files, scripts, provider passwords or system configuration are installed.

Supported in this first stage:

- category grouping and Spotify albums, artists, playlists and shows;
- HTTP(S) radio and podcast references, valid local library paths;
- Audible book IDs, compatible Jellyfin artist/album/playlist/track IDs, and TIDAL references (playback needs a compatible NG build and provider authentication);
- full backup: regular audio and cover image files below Classic's
  audiobook, music and other folders (optional, restored to NG's media root).
  A category-level local browser makes those files accessible.

Not yet converted in portable restore: Classic profiles, progress, RFID, NAS connections,
configuration, themes, custom covers outside the local album folders,
other media types and extensions. Spotify duplicates across categories
and unsupported entries are explicitly counted; provider logins must
be redone. Category/artist grouping and presentation are not 1:1.
Only the active library is imported for a multi-user backup.

## Offline conversion / script
Build the local development converter from the pinned upstream NG checkout (see SOURCE.md):

    go build -o /tmp/mupibox-classic-migrate ./cmd/mupibox-classic-migrate

Read-only preview:

    /tmp/mupibox-classic-migrate classic.zip

Create a private, portable NG archive (with supported local media):

    /tmp/mupibox-classic-migrate -allow-partial -include-media -output ng.zip classic.zip

Or use the migration preparation script:

    bash scripts/migrate-classic-to-ng.sh --check
    MUPIBOX_MIGRATION_CONVERTER=/tmp/mupibox-classic-migrate bash scripts/migrate-classic-to-ng.sh --prepare classic.zip ng.zip
    bash scripts/migrate-classic-to-ng.sh --cleanup-plan

The preflight is read-only. The cleanup-plan command only lists potentially
obsolete packages and runs an APT simulation.

## Standalone in-place shell workflow (experimental)

No changes to the Classic application or Classic Admin UI are required.
Run from a local console or reliable wired SSH connection on a dedicated
Classic Raspberry Pi on mains power. An external offline SD image is a
mandatory precondition. The script checks that the image is present on a
different mounted filesystem, not whether that image is actually bootable.
Verify it yourself and use an expendable card for the first tests.

A matching migration-enabled NG release artifact and its independently
verified SHA256 are required; older artifacts cannot run this workflow.
A matching experimental RC.2 artifact is provided through this migration repository’s Releases. A local test build can be created with scripts/build-release.sh in the pinned upstream checkout.

    bash migrate-classic-to-ng.sh --self-test
    sudo bash migrate-classic-to-ng.sh --check
    sudo bash migrate-classic-to-ng.sh --migrate /path/to/ng-test.tar.gz SHA256 /mnt/backup /mnt/backup/classic.img

Append --no-media to skip copying the MP3/media archive (the originals and full SD image remain). Empty libraries are supported for the offline migration; portable Restore intentionally rejects an empty content snapshot to prevent accidental data loss. An optional hardware profile can be supplied: generic, waveshare-5-dsi, waveshare-4.3-dsi. The interactive script sets a new NG admin password before the first network-visible start.

The script checks DietPi 10.7+, ARM64 Raspberry Pi hardware, existing
installations, disk space and artifact integrity. It records service and
package state, stops Classic services, copies configuration and personal
data to a private external ZIP, verifies its CRC and prints an import
report. On explicit acceptance it stages the NG installer without a reboot,
imports supported contents into the stopped NG database and copies eligible
media without overwriting existing files. It starts NG and checks health.
The original Classic files are not removed. Local media are copied, not
hardlinked, so enough space for a second copy is needed.

Reboot manually and check the display, sound,
touch, network, hardware and all migrated contents. The installer uses the
selected hardware profile and test channel in this prototype. Volume limits, startup volume, idle display/shutdown times, TTS language, daily playback limits and quiet-hour windows are mapped. Unambiguous local, Spotify, radio and Audible NFC assignments are mapped, but reader activation must be configured manually. The family-profile development branch is integrated into this test build. Classic users become native NG profiles with stable new IDs, and the active user is selected. Local resume percentages are converted into milliseconds only when track identity/order and measured duration are unambiguous. The script exports each user as a native .mupiuser backup, plus the original private library/settings and a profile-mapping.json with pending checkpoints, to the external backup. NG currently shares navigation and parental settings (explicit MULTIUSER confirmation is required for a multi-user backup): the active Classic user's library and settings become the box defaults, and other users' individual libraries/settings are preserved separately, not merged into shared navigation. PIN hashes and hardware/charging configuration are not copied automatically.

    sudo bash migrate-classic-to-ng.sh --finalize

This requires a different boot ID, healthy NG services and explicit user
acceptance. Classic application directories and known systemd units are
moved to a private quarantine, not deleted. The original user data and
external backups are retained.

    sudo bash migrate-classic-to-ng.sh --cleanup-plan
    sudo bash migrate-classic-to-ng.sh --purge-packages chromium

The last command is only an example. Select actual unneeded packages after
reviewing the simulated APT output and other applications on the device.
Only explicitly selected allowlisted packages can be purged, additional
removals or installs are refused, and no autoremove is run. Quarantine is not automatically deleted. The standalone tools update supports `--purge-classic` after finalization: it verifies both external backups, archives the entire quarantine, compares the archive to the source files, checks its SHA256 and removes the local quarantine only after explicit confirmation. No personal media or separate data directory is automatically deleted.

## Deferred Spotify checkpoints

Classic often stores album track numbers, not stable track IDs. After linking the corresponding Spotify account and opening the affected albums in NG to populate the metadata cache:

    sudo bash migrate-classic-to-ng.sh --resolve-spotify CLASSIC_USER_ID SPOTIFY_ACCOUNT

The script stops NG briefly and snapshots its database on the private external backup. It resolves a checkpoint only if the cached track number and duration uniquely match, and refuses to replace existing progress. NG stores Spotify progress by account, not by local profile. Ambiguous multi-disc entries, playlists, unsupported providers and missing media remain in the private report.

## Failure handling and remaining release blockers

The script attempts to restore recorded service/autostart state if cancelled before the NG installer begins. For a pre-install interruption, --rollback can explicitly restore the previous services. --status reads the recorded phase. After installer changes start, use the saved recovery helper from a separate Linux recovery computer with the target SD card unmounted:

    sudo python3 restore-classic-image.py /path/to/classic.img SHA256 /dev/DEVICE

Use the checksum recorded in sd-image.sha256. The helper requires a raw image, verifies its checksum and signature, refuses internal/mounted/busy devices and the image's own device, requires two confirmations, opens the target exclusively, and verifies all written bytes. It never writes the running system's root disk. --verify-only checks the image without touching a device. Full OS rollback cannot safely be performed in-place on the running Pi. The phase is recorded in /var/lib/mupibox-classic-migration/phase. Interrupted NG installation resumption and real SD recovery still require hardware testing.

Provider-specific resume formats without stable identifiers, Classic-specific per-user navigation/PIN/parental rules, NAS connections and hardware settings still require manual review or new NG capabilities. Validation with real 5.0/5.1 devices remains required. Do not equate an HTTP health check with hardware acceptance.
Verify the entire staged install, boot, recovery, quarantine and cleanup
on expendable Raspberry Pi SD cards before releasing the script to users.

RC.2 is an experimental test build; no hardware migration has been performed by this development branch.

## Standalone tools update

The repository script now defaults to `--download` with no arguments. It downloads the pinned RC.2 ARM64 package over HTTPS to the external backup filesystem, verifies its embedded expected SHA256 and then invokes the existing interactive migration. Classic-specific user cron jobs are suspended before service shutdown and restored if pre-install rollback is required. Finalization removes known Classic 5.0/5.1 program paths and unit definitions from active paths or masks vendor units. Shared packages and personal data remain untouched unless explicitly selected as documented. See the repository READMEs for the versioned wget URL. The original RC.2 package is unchanged; use the updated external script.
