# MuPiBox Classic → NG Migration

[Deutsch](README.md) | English

This tool helps you move an existing MuPiBox Classic (5.0/5.1) to NG without reinstalling DietPi from scratch. It backs up your data, installs NG and helps remove the old Classic installation afterwards.

> **Important: experimental test version.** Automated offline tests passed, but full migration and recovery on real Raspberry Pi hardware have not yet been tested. Use a spare test SD card only. Keep your working original card unchanged!

## How it works

| Step | What happens? |
| --- | --- |
| 1. Back up | Create a full SD-card image beforehand and store it on an external drive. |
| 2. Start | Download the script with wget and run it. It checks the box and downloads the matching NG package. |
| 3. Migrate | After confirmation, Classic services are stopped, data is backed up and supported content is imported into NG. |
| 4. Test | Reboot and check that NG and your data work. |
| 5. Clean up | Remove the old Classic application and archive its remaining program files externally. |

## Quick start

**Read the [step-by-step guide](docs/GUIDE.en.md) first.** You need a spare Classic test card, ARM64, DietPi 10.7 or later, enough free space and an already verified external SD image.

In a terminal on the Classic box:

```bash
mkdir -p ~/classic2ng
cd ~/classic2ng
wget -O migrate-classic-to-ng.sh https://github.com/splitti/MuPiBox-Classic2NG-Migration/releases/download/v1.1.0-migration-rc.2-tools.1/migrate-classic-to-ng.sh
wget -O SCRIPT-SHA256SUMS https://github.com/splitti/MuPiBox-Classic2NG-Migration/releases/download/v1.1.0-migration-rc.2-tools.1/SCRIPT-SHA256SUMS
sha256sum -c SCRIPT-SHA256SUMS
```

Only if the checksum reports `OK`, review and run the script:

```bash
sudo bash migrate-classic-to-ng.sh --check
sudo bash migrate-classic-to-ng.sh
```

The script asks for your external backup directory and SD image. You do not need to download the NG package manually. After migration, reboot, test NG and **only then** remove Classic:

```bash
cd ~/classic2ng
sudo bash migrate-classic-to-ng.sh --finalize
sudo bash migrate-classic-to-ng.sh --purge-classic
```

The final removal only deletes the previously archived quarantine. Personal media and separate data directories are not automatically deleted. Shared packages remain installed initially.

## What is migrated?

Supported data includes categories, compatible media references, local music and audiobooks, basic settings, unambiguous NFC assignments, profiles and reliably matched local playback checkpoints. Music services must be linked again. This is not a complete one-to-one migration. Individual libraries, PINs, parental controls, NAS and hardware settings require review.

## Further information

- [Step-by-step guide: backups, migration, cleanup and troubleshooting](docs/GUIDE.en.md)
- [German step-by-step guide](docs/ANLEITUNG.md)
- [Raspberry Pi hardware test checklist](docs/HARDWARE-TEST.md)
- [Technical documentation and data converter](docs/classic-ng-migration-development.md)
- [Releases and downloads](https://github.com/splitti/MuPiBox-Classic2NG-Migration/releases)
- [Report an issue](https://github.com/splitti/MuPiBox-Classic2NG-Migration/issues)

If you already have NG, use the Classic ZIP import feature of a compatible NG build instead; the in-place script refuses existing NG installations. See the technical documentation for details.

The Go converter and NG installer remain in the NG source repository because of direct dependencies. The exact upstream revision is documented in [SOURCE.md](SOURCE.md). The project uses the [MuPiBox-NG license](LICENSE) (see also [NOTICE](NOTICE)); public visibility does not make the software open source.
