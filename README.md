# MuPiBox Classic → NG Migration

Deutsch | [English](README.en.md)

Mit diesem Werkzeug kannst du eine bestehende MuPiBox Classic (5.0/5.1) auf NG umstellen, ohne DietPi komplett neu zu installieren. Es sichert deine Daten, installiert NG und hilft dir anschließend, die alte Classic-Installation zu entfernen.

> **Wichtig: experimentelle Testversion.** Die automatisierten Offline-Tests waren erfolgreich. Die vollständige Migration und Wiederherstellung auf einem echten Raspberry Pi sind noch nicht getestet. Verwende ausschließlich eine Test-SD-Karte. Behalte deine funktionierende Originalkarte unverändert!

## So funktioniert es

| Schritt | Was passiert? |
| --- | --- |
| 1. Sichern | Du erstellst vorher ein vollständiges SD-Karten-Abbild und legst es auf einem externen Datenträger ab. |
| 2. Starten | Du lädst das Script per wget und startest es. Es prüft die Box und lädt das passende NG-Paket. |
| 3. Migrieren | Nach deiner Bestätigung werden Classic-Dienste gestoppt, Daten gesichert und unterstützte Inhalte nach NG übernommen. |
| 4. Testen | Du startest die Box neu und kontrollierst, ob NG und deine Daten funktionieren. |
| 5. Aufräumen | Du entfernst die alte Classic-Anwendung und archivierst ihre verbliebenen Programmdateien extern. |

## Schnellstart

**Bitte zuerst die [Schritt-für-Schritt-Anleitung](docs/ANLEITUNG.md) lesen.** Du benötigst eine Classic-Testkarte, ARM64, DietPi 10.7 oder neuer, ausreichend freien Speicher und ein bereits geprüftes externes SD-Abbild.

Auf der Classic-Box im Terminal:

```bash
mkdir -p ~/classic2ng
cd ~/classic2ng
wget -O migrate-classic-to-ng.sh https://github.com/splitti/MuPiBox-Classic2NG-Migration/releases/download/v1.1.0-migration-rc.2-tools.1/migrate-classic-to-ng.sh
wget -O SCRIPT-SHA256SUMS https://github.com/splitti/MuPiBox-Classic2NG-Migration/releases/download/v1.1.0-migration-rc.2-tools.1/SCRIPT-SHA256SUMS
sha256sum -c SCRIPT-SHA256SUMS
```

Nur wenn die Prüfung `OK` meldet, das Script kontrollieren und starten:

```bash
sudo bash migrate-classic-to-ng.sh --check
sudo bash migrate-classic-to-ng.sh
```

Das Script fragt nach dem externen Sicherungsordner und dem SD-Abbild. Du musst kein NG-Paket manuell herunterladen. Nach erfolgreicher Migration neu starten, NG testen und **erst dann** die Classic entfernen:

```bash
cd ~/classic2ng
sudo bash migrate-classic-to-ng.sh --finalize
sudo bash migrate-classic-to-ng.sh --purge-classic
```

Die abschließende Löschung betrifft nur die zuvor gesicherte Quarantäne. Persönliche Medien und separate Datenverzeichnisse werden nicht automatisch gelöscht. Gemeinsam genutzte Pakete bleiben zunächst installiert.

## Was wird übernommen?

Unterstützt werden unter anderem Kategorien, kompatible Medienreferenzen, lokale Musik und Hörbücher, grundlegende Einstellungen, eindeutige NFC-Zuordnungen, Profile und eindeutig zuordenbare lokale Hörstände. Musikdienste müssen neu verbunden werden. Eine vollständige 1:1-Übernahme aller Classic-Funktionen ist nicht möglich. Insbesondere individuelle Bibliotheken, PINs, Jugendschutz, NAS- und Hardware-Einstellungen müssen überprüft werden.

## Weitere Informationen

- [Schritt-für-Schritt-Anleitung mit Sicherung, Migration, Bereinigung und Fehlerhilfe](docs/ANLEITUNG.md)
- [English step-by-step guide](docs/GUIDE.en.md)
- [Checkliste für den Raspberry-Pi-Praxistest](docs/HARDWARE-TEST.md)
- [Technische Dokumentation und Datenkonverter](docs/classic-ng-migration-development.md)
- [Releases und Downloads](https://github.com/splitti/MuPiBox-Classic2NG-Migration/releases)
- [Fehler melden](https://github.com/splitti/MuPiBox-Classic2NG-Migration/issues)

Wer bereits eine NG-Installation hat, sollte stattdessen die Classic-ZIP-Importfunktion eines kompatiblen NG-Builds nutzen; die In-place-Migration verweigert vorhandene NG-Installationen. Details stehen in der technischen Dokumentation.

Der Go-Datenkonverter und der NG-Installer werden wegen ihrer direkten Abhängigkeiten weiterhin im NG-Quellrepository gepflegt. Der genaue Quellstand ist in [SOURCE.md](SOURCE.md) dokumentiert. Das Projekt verwendet die [MuPiBox-NG-Lizenz](LICENSE) (siehe auch [NOTICE](NOTICE)); ein öffentliches Repository bedeutet nicht, dass die Software Open Source ist.
