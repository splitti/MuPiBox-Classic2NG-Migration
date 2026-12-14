# MuPiBox Classic → NG Migration

Deutsch | [English](README.en.md)

Eigenständiges Werkzeug zur Datenmigration von MuPiBox Classic 5.0/5.1 zu MuPiBox NG, optional mit anschließender Umstellung der bestehenden DietPi-Installation. Keine Änderungen an der Classic-Anwendung erforderlich.

**Status: experimenteller Release Candidate 1.1.0-migration-rc.2. Nicht für Produktivsysteme freigegeben.** Ein vollständiger Praxistest auf echter Raspberry-Pi-Hardware steht aus.

## Voraussetzungen

- Raspberry Pi mit ARM64 und DietPi 10.7 oder neuer für die In-place-Migration.
- Externes, unabhängig auf Bootfähigkeit geprüftes SD-Karten-Abbild und genügend freier Speicher für eine zweite Medienkopie.
- Das exakt passende NG-Migrationspaket aus [Releases](https://github.com/splitti/MuPiBox-Classic2NG-Migration/releases) und dessen unabhängig überprüfte SHA256-Prüfsumme. Ein normales NG-Release ist nicht automatisch kompatibel.
- Lokale Konsole oder zuverlässige kabelgebundene SSH-Verbindung, stabile Stromversorgung und eine entbehrliche Test-SD-Karte.

## Direkt per wget starten (ohne Git-Checkout)

Nur auf einer entbehrlichen Classic-Test-SD-Karte ausführen. Das externe, bootgeprüfte Classic-Abbild wird vorausgesetzt und muss bereits vorhanden sein. Lade das versionierte Script herunter, prüfe es und starte es:

```bash
wget -O migrate-classic-to-ng.sh https://github.com/splitti/MuPiBox-Classic2NG-Migration/releases/download/v1.1.0-migration-rc.2-tools.1/migrate-classic-to-ng.sh
sudo bash migrate-classic-to-ng.sh
```

Das Script führt die Vorprüfung aus, fragt den externen Backup-Ordner und den Pfad zum SD-Abbild ab, lädt automatisch das passende ARM64-NG-Paket (RC.2) und prüft dessen fest hinterlegte SHA256-Prüfsumme. Es startet keine Migration ohne ausdrückliche Bestätigung. Alternativ: `sudo bash migrate-classic-to-ng.sh --download /mnt/backup /mnt/backup/classic.img`. Nur prüfen: `sudo bash migrate-classic-to-ng.sh --check`.

Nach abgeschlossener Installation manuell neu starten und NG einschließlich der migrierten Daten testen. Erst danach:

```bash
sudo bash migrate-classic-to-ng.sh --finalize
sudo bash migrate-classic-to-ng.sh --purge-classic
sudo bash migrate-classic-to-ng.sh --cleanup-plan
```

`--finalize` entfernt bekannte Classic-Anwendungspfade (auch 5.0), deaktiviert und entfernt bzw. maskiert Classic-spezifische systemd-Dienste, Timer und Sockets und entfernt Classic-Cronjobs aus root/dietpi. `--purge-classic` verschiebt die private Quarantäne nach erneuter Backup-Prüfung in ein verifiziertes externes TAR-Archiv und entfernt sie von der lokalen SD-Karte, jeweils nach Bestätigung. Persönliche Mediendateien und separate Datenverzeichnisse bleiben erhalten. Gemeinsam genutzte Dienste und Pakete werden nicht blind gelöscht; nach Prüfung der APT-Simulation können ausdrücklich ausgewählte Classic-only-Pakete mit `--purge-packages` entfernt werden. Hardwaretests stehen noch aus.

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
