# MuPiBox Classic → NG Migration

Deutsch | [English](README.en.md)

Eigenständiges Werkzeug zur Datenmigration von MuPiBox Classic 5.0/5.1 zu MuPiBox NG, optional mit anschließender Umstellung der bestehenden DietPi-Installation. Keine Änderungen an der Classic-Anwendung erforderlich.

**Status: experimenteller Release Candidate 1.1.0-migration-rc.2. Nicht für Produktivsysteme freigegeben.** Ein vollständiger Praxistest auf echter Raspberry-Pi-Hardware steht aus.

## Voraussetzungen

- Raspberry Pi mit ARM64 und DietPi 10.7 oder neuer für die In-place-Migration.
- Externes, unabhängig auf Bootfähigkeit geprüftes SD-Karten-Abbild und genügend freier Speicher für eine zweite Medienkopie.
- Das exakt passende NG-Migrationspaket aus [Releases](https://github.com/splitti/MuPiBox-Classic2NG-Migration/releases) und dessen unabhängig überprüfte SHA256-Prüfsumme. Ein normales NG-Release ist nicht automatisch kompatibel.
- Lokale Konsole oder zuverlässige kabelgebundene SSH-Verbindung, stabile Stromversorgung und eine entbehrliche Test-SD-Karte.

## Prüfung und Testmigration

```bash
bash scripts/migrate-classic-to-ng.sh --help
sudo bash scripts/migrate-classic-to-ng.sh --check
```

Die Vorprüfung verändert keine Daten oder Dienste. Die In-place-Migration wird erst nach manueller Bestätigung gestartet:

```bash
sudo bash scripts/migrate-classic-to-ng.sh --migrate /pfad/zum/paket.tar.gz SHA256 /mnt/backup /mnt/backup/classic.img
```

`SHA256` muss durch den verifizierten Hash aus `SHA256SUMS` ersetzt werden. Das optionale Argument `--no-media` überspringt das Kopieren der lokalen Medien. Nach dem Neustart müssen Display, Ton, Netzwerk und Inhalte manuell geprüft werden. `--finalize` verschiebt Classic-Komponenten erst nach Bestätigung in Quarantäne; Paketbereinigung ist ein separater, bewusst freizugebender Schritt. Eine vollständige OS-Wiederherstellung erfordert einen separaten Linux-Rechner und das externe Abbild.

## Datenmigration ohne Neuinstallation

Der passende Converter `bin/mupibox-classic-migrate` befindet sich im ARM64-Releasepaket. Damit kann ein Classic-ZIP zunächst ohne Änderungen analysiert und anschließend in ein portables NG-Archiv umgewandelt werden. Details und Einschränkungen stehen in der [Entwicklungsdokumentation](docs/classic-ng-migration-development.md). Ein kompatibles NG-System kann Classic-ZIPs auch direkt über seine Restore-Funktion importieren. Leere Bibliotheken werden beim portablen Restore aus Sicherheitsgründen nicht übernommen.

## Umfang und Grenzen

Unterstützt werden u. a. Kategorien, unterstützte Medienreferenzen, optionale lokale Medien, grundlegende Einstellungen, eindeutige NFC-Zuordnungen, Profile und eindeutig zuordenbare lokale Hörstände im Offline-/In-place-Modus. Anbieter müssen neu angemeldet werden; mehrdeutige Hörstände, individuelle Bibliotheken und Jugendschutzregeln, NAS- sowie Hardware-Einstellungen erfordern eine manuelle Prüfung. Es handelt sich nicht um eine vollständige 1:1-Migration.

## Quellstand und Pflege

Dieses Repository enthält die eigenständigen Shell-/Recovery-Werkzeuge, ihre Dokumentation und versionierte Releasepakete. Der Go-Konverter und die migrationsfähige NG-Installation bleiben wegen ihrer Abhängigkeit von NG-Datenbank, Server und Provider-Code im NG-Quellrepository. Das verhindert divergierende Datenbankschemata und doppelte Implementierungen. Der für RC.2 verwendete Quellstand ist in [SOURCE.md](SOURCE.md) festgehalten. Bei einem neuen NG-Stand müssen Converter, Paket und Prüfsummen gemeinsam neu getestet werden.

Fehlerberichte bitte über die [Issues](https://github.com/splitti/MuPiBox-Classic2NG-Migration/issues) dieses Repositorys; niemals persönliche Backups, Zugangsdaten, PINs oder private Bibliotheken anhängen.

Lizenz: siehe [LICENSE](LICENSE) und [NOTICE](NOTICE).
