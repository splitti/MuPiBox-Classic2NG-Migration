# MuPiBox Classic → NG Migration

[Deutsch](README.md) | English

A standalone tool for migrating data from MuPiBox Classic 5.0/5.1 to MuPiBox NG, with an optional in-place transition of the existing DietPi installation. No modifications to the Classic application are required.

> **Experimental release candidate: 1.1.0-migration-rc.2. Not approved for production use.** End-to-end testing on real Raspberry Pi hardware is still pending. Never test on the only copy of your family's library.

## Requirements

- An ARM64 Raspberry Pi running DietPi 10.7 or later for in-place migration.
- An external SD-card image that you have independently verified to be bootable, plus sufficient free storage for a second copy of your local media.
- The matching NG migration package from [Releases](https://github.com/splitti/MuPiBox-Classic2NG-Migration/releases) and its independently verified SHA256 checksum. Ordinary NG releases are not automatically compatible.
- A local console or reliable wired SSH connection, stable power, and a spare test SD card.

## Preflight and test migration

Download the matching release archive and `SHA256SUMS` from the release page. Verify the archive before running the migration:

```bash
sha256sum -c SHA256SUMS
```

Run the following commands from the migration repository:

```bash
bash scripts/migrate-classic-to-ng.sh --help
sudo bash scripts/migrate-classic-to-ng.sh --check
```

The preflight check does not change any data or services. In-place migration requires explicit interactive confirmation:

```bash
sudo bash scripts/migrate-classic-to-ng.sh --migrate /path/to/package.tar.gz SHA256 /mnt/backup /mnt/backup/classic.img
```

Replace `SHA256` with the verified hash from `SHA256SUMS`. The optional `--no-media` argument skips copying local media. After rebooting, manually verify the display, audio, network, hardware and migrated content. Only after successful verification should you use `--finalize`, which moves Classic application components into quarantine after confirmation. Package cleanup is a separate, explicitly authorized operation. Full operating-system recovery requires a separate Linux computer and the external SD-card image.

## Data migration without reinstalling

The matching `bin/mupibox-classic-migrate` converter is included in the ARM64 release package. It can inspect a Classic ZIP backup without changing it and convert supported contents into a portable NG archive. See the [development documentation](docs/classic-ng-migration-development.md) for commands, supported formats and limitations. A compatible NG installation can also import Classic ZIP backups through its Restore feature. For safety, portable Restore rejects empty libraries.

## Supported data and limitations

Supported items include categories, compatible media references, optional local media, basic settings, unambiguous NFC assignments, family profiles and local playback checkpoints that can be matched reliably in offline/in-place migration mode. Provider accounts must be linked again. Ambiguous playback checkpoints, individual libraries and parental rules, NAS connections and hardware settings require manual review. This is not a complete one-to-one migration.

## Source and maintenance

This repository contains the standalone shell and recovery tools, documentation and versioned release packages. The Go converter and migration-aware NG installer remain in the NG source repository because they depend on its database schema, server and provider code. This avoids duplicate implementations and incompatible schemas. The exact upstream revision used for RC.2 is recorded in [SOURCE.md](SOURCE.md). The converter, release package and checksums must be rebuilt and tested together for new NG versions. The upstream development checkout is not publicly accessible through this repository.

Report problems through the [issue tracker](https://github.com/splitti/MuPiBox-Classic2NG-Migration/issues). Never attach personal backups, passwords, PINs, credentials or private libraries to public issues.

## License

See [LICENSE](LICENSE) and [NOTICE](NOTICE). This project uses the MuPiBox-NG Personal Use License; public repository visibility does not make it open-source software.
