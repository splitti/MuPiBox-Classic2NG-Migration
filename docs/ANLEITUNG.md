# Classic auf NG umstellen – Schritt für Schritt

[Startseite](../README.md) | [English](GUIDE.en.md)

**Testversion, keine Produktivfreigabe.** Die Original-SD-Karte bleibt unangetastet. Arbeite mit einer Kopie und behalte die Originalkarte als Rückfallmöglichkeit. Das Script startet die Box nicht automatisch neu und löscht deine alte Installation nicht vor deiner Funktionsprüfung.

## 1. Vorbereiten und sichern

Du brauchst:

- Einen Raspberry Pi mit Classic 5.0/5.1, 64-Bit-System (ARM64) und DietPi ab 10.7.
- Eine zweite SD-Karte, einen Kartenleser sowie einen PC für die Sicherung.
- Einen separaten USB-Datenträger mit einem Linux-Dateisystem (z. B. ext4), das root-Eigentümer und private Dateirechte unterstützt. FAT/exFAT sind für die private Migrationssicherung nicht geeignet.
- Genügend freien Platz für das vollständige Abbild, die zusätzliche Datensicherung, das NG-Paket und später die Classic-Programmdateien. Auf der Testkarte wird zusätzlich Platz für NG und eine zweite Kopie der lokalen Medien benötigt.
- Eine stabile Stromversorgung, Internet und möglichst eine lokale Konsole oder kabelgebundene SSH-Verbindung.

Schalte die Classic sauber aus. Erstelle am PC mit einem geeigneten Datenträger-Imaging-Programm ein vollständiges, unkomprimiertes Abbild der **gesamten** Originalkarte (nicht nur eine Partition oder ein Classic-ZIP). Speichere es als `classic.img`. Schreibe dieses Abbild auf die zweite Karte; achte darauf, dass du nicht versehentlich einen anderen Datenträger überschreibst. Teste, ob diese Kopie startet und deine Classic-Daten enthält. Bewahre die Originalkarte sicher auf. Kopiere das Abbild auf den externen Sicherungsdatenträger.

Schließe den externen Datenträger an die laufende Classic-Testbox an und stelle sicher, dass er eingebunden ist. In dieser Anleitung verwenden wir beispielhaft `/mnt/backup`; der tatsächliche Pfad kann anders lauten. Prüfe ihn:

```bash
lsblk -o NAME,SIZE,FSTYPE,MOUNTPOINTS
findmnt -T /mnt/backup
ls -lh /mnt/backup/classic.img
df -h / /mnt/backup
```

`findmnt` muss für den Backup-Pfad ein anderes Dateisystem als die Systemkarte anzeigen. Die Datei `classic.img` muss auf genau diesem externen Datenträger liegen. **Das Script erstellt das vollständige SD-Abbild nicht selbst.** Es prüft später dessen Format und Prüfsumme, nicht die tatsächliche Bootfähigkeit.

## 2. Script herunterladen und prüfen

Melde dich im Terminal der Classic-Testbox an und führe diese Befehle als normaler Benutzer aus:

```bash
mkdir -p ~/classic2ng
cd ~/classic2ng
wget -O migrate-classic-to-ng.sh https://github.com/splitti/MuPiBox-Classic2NG-Migration/releases/download/v1.1.0-migration-rc.2-tools.1/migrate-classic-to-ng.sh
wget -O SCRIPT-SHA256SUMS https://github.com/splitti/MuPiBox-Classic2NG-Migration/releases/download/v1.1.0-migration-rc.2-tools.1/SCRIPT-SHA256SUMS
sha256sum -c SCRIPT-SHA256SUMS
```

Erwartet: `migrate-classic-to-ng.sh: OK`. Bei einer Fehlermeldung nicht fortfahren. Der Hash schützt vor beschädigten oder abweichenden Downloads, ersetzt aber keine Prüfung der Vertrauenswürdigkeit der Quelle. Verwende nur die offiziellen Projekt-Releases. Du kannst das Script vor der Ausführung beispielsweise mit `less migrate-classic-to-ng.sh` ansehen.

```bash
sudo bash migrate-classic-to-ng.sh --check
```

Die Vorprüfung zeigt Architektur, DietPi-Version, Classic-Dateien, belegte Ports und gegebenenfalls den Speicherbedarf. Sie ändert keine Dienste oder Daten. Behebe jede Meldung `BLOCKED`, bevor du fortfährst.

## 3. Migration starten

```bash
sudo bash migrate-classic-to-ng.sh
```

Gib bei den englischsprachigen Abfragen die Pfade zu deinem externen Backup-Ordner und dem vollständigen SD-Abbild an, z. B. `/mnt/backup` und `/mnt/backup/classic.img`. Das Script lädt das passende NG-Paket automatisch von GitHub auf den externen Datenträger und vergleicht es mit einem fest hinterlegten SHA256-Hash.

Alternativ kannst du die Pfade direkt übergeben:

```bash
sudo bash migrate-classic-to-ng.sh --download /mnt/backup /mnt/backup/classic.img
```

Standardmäßig werden lokale Medien kopiert und das Hardwareprofil `generic` verwendet. Bei Bedarf kann `--no-media` (Medien nicht kopieren) oder ein unterstütztes Displayprofil `waveshare-5-dsi` bzw. `waveshare-4.3-dsi` am Ende ergänzt werden. Mit `--no-media` müssen lokale Medien bei Bedarf später separat in NG bereitgestellt werden. Die Originaldateien bleiben erhalten. Bei NAS-Medien wird kein eingebundenes Fremddateisystem kopiert.

### Diese Bestätigungen erscheinen

| Eingabe | Bedeutung |
| --- | --- |
| `MIGRATE` | Du bestätigst das geprüfte externe Abbild und akzeptierst, dass nicht alle Daten übertragen werden können. |
| Neues Admin-Passwort | Mindestens 12 ASCII-Zeichen, Buchstaben und Ziffern, höchstens 128 Zeichen. Zweimal eingeben; es wird nicht angezeigt. |
| `MULTIUSER` | Nur bei mehreren erkannten Profilen: Du akzeptierst, dass individuelle Bibliotheken und Jugendschutz nicht vollständig getrennt übernommen werden. |
| `INSTALL` | Nach Anzeige des Migrationsberichts akzeptierst du die tatsächliche Installation von NG. |

Bestätigungswörter müssen exakt und in Großbuchstaben eingegeben werden. Wenn der Bericht nicht deinen Erwartungen entspricht, bestätige `INSTALL` nicht. Vor Beginn der Installation versucht das Script, geänderte Classic-Dienste und Cronjobs wiederherzustellen. Ein Abbruch nach Installationsbeginn kann dagegen eine vollständige Wiederherstellung erfordern.

Während des Vorgangs: Box nicht ausschalten, Netzwerk und Backup-Datenträger nicht trennen. Der Vorgang kann abhängig von der Medienmenge lange dauern. Das Script legt einen privaten Unterordner `mupibox-classic-XXXXXXXX` auf dem externen Datenträger an und zeigt dessen Pfad am Ende an.

## 4. NG testen – noch nichts löschen

Nach der Erfolgsmeldung `NG installed and data imported` starte die Box manuell neu:

```bash
sudo reboot
```

Öffne nach dem Neustart NG am Display und die Admin-Oberfläche über die IP-Adresse der Box im Browser. Melde dich mit deinem neuen Admin-Passwort an. Prüfe Display, Touch, Ton, Lautstärke, Netzwerk, Bedienknöpfe, Standby, Medien, Kategorien, Benutzerprofile, Hörstände und NFC/RFID. Verbinde die Musikdienste erneut und kontrolliere deren Wiedergabe. Überprüfe insbesondere PINs und Jugendschutz, bevor Kinder die Box benutzen. Die automatisch geprüfte Backend-Gesundheit allein reicht nicht aus.

| Daten | Was ist zu erwarten? |
| --- | --- |
| Lokale Medien | Unterstützte Dateien werden bei Standardmigration kopiert; Originale bleiben erhalten. |
| Kategorien und Referenzen | Unterstützte Einträge für lokale Medien, Spotify, Radio, Podcasts, Audible, Jellyfin und TIDAL; Wiedergabe ist abhängig von NG-Unterstützung und Anmeldung. |
| Profile und Hörstände | Profile und eindeutig zuordenbare lokale Hörstände; nicht alle individuellen Einstellungen und Inhalte werden aktiv übernommen. |
| NFC und Einstellungen | Eindeutige Zuordnungen und ausgewählte Lautstärke-, Timeout- und Zeitlimit-Einstellungen; Reader und Hardware prüfen. |
| Nicht vollständig migriert | Anbieter-Zugangsdaten, PINs, individuelle Bibliotheken/Jugendschutzregeln, NAS-Verbindungen, Themes und Hardware-Einstellungen. Spotify-Hörstände können teilweise später zugeordnet werden. |

Bei mehreren Classic-Benutzern wird die aktive Bibliothek zur gemeinsamen NG-Bibliothek; weitere Bibliotheken werden privat gesichert. Einzelne Benutzerexporte liegen im Backup. Sie sind kein Nachweis einer vollständigen Übernahme aller Benutzerregeln. Mehr dazu in der [technischen Dokumentation](classic-ng-migration-development.md).

## 5. Die Classic-Installation entfernen

Erst wenn du alle Funktionen geprüft hast und NG zufriedenstellend funktioniert, melde dich erneut im Terminal mit demselben Benutzer an:

```bash
cd ~/classic2ng
sudo bash migrate-classic-to-ng.sh --finalize
```

Bestätige mit `CLEANUP`. Der Schritt erfordert einen echten Neustart seit der Migration und laufende NG-Dienste. Bekannte Classic-Programmverzeichnisse (auch 5.0), alte Controller, die Classic-Tidal-Umgebung, Classic-systemd-Einheiten und Cronjobs werden aus der aktiven Installation entfernt bzw. deaktiviert oder maskiert. Programmdateien werden zunächst in eine private Quarantäne auf der Systemkarte verschoben. Gemeinsam genutzte Dienste wie PM2 und Lighttpd werden bei der Migration deaktiviert, nicht pauschal deinstalliert.

Wenn der ursprüngliche externe Datenträger weiterhin eingebunden ist und du auch die lokale Quarantäne loswerden möchtest:

```bash
sudo bash migrate-classic-to-ng.sh --purge-classic
```

Bestätige mit `REMOVE-CLASSIC`. Der Schritt prüft das SD-Abbild und das Classic-ZIP erneut, erstellt und prüft ein externes Archiv `classic-quarantine.tar` und löscht erst dann die lokale Quarantäne. Es werden keine separat gespeicherten persönlichen Medien oder Datenverzeichnisse automatisch gelöscht. Lösche die externen Sicherungen nicht.

### Unnötige Softwarepakete

```bash
sudo bash migrate-classic-to-ng.sh --cleanup-plan
```

Dieser Befehl zeigt installierte Kandidaten und simuliert deren Entfernung. Er löscht nichts. Wenn du sicher bist, dass ein angezeigtes Paket nicht mehr benötigt wird, kannst du es gezielt entfernen. Beispiel **nur wenn Chromium tatsächlich entbehrlich ist**:

```bash
sudo bash migrate-classic-to-ng.sh --purge-packages chromium
```

Das Script zeigt erneut die APT-Simulation und verlangt `PURGE`. Zusätzliche Paketentfernungen und Installationen werden abgelehnt. Kein automatisches `autoremove` und kein pauschales Löschen von Node.js, npm oder gemeinsam genutzten Diensten.

## 6. Fehler oder Abbruch – was tun?

```bash
cd ~/classic2ng
sudo bash migrate-classic-to-ng.sh --status
```

| Status / Meldung | Was tun? |
| --- | --- |
| Kein Migrationsstatus / `BLOCKED` | Vorbedingungen prüfen; bei einem fehlenden Status wurde noch kein Statusverzeichnis angelegt. |
| `preparing`, `stopping-classic`, `backup` | Nicht parallel neu starten. Bei gestoppter Migration in `stopping-classic` oder `backup` kann `--rollback` mit `ROLLBACK` die alten Dienste wiederherzustellen versuchen. |
| `cancelled`, `recovery-needed` | Wiederherstellung kontrollieren; nicht blind erneut starten. Bei Problemen Originalkarte verwenden. |
| `installing`, `importing` | NG-Installation wurde begonnen. Kein sicherer Live-Rollback; externe Sicherung bzw. Originalkarte verwenden. |
| `awaiting-boot` | Neustart und Funktionsprüfung erforderlich. |
| `finalizing` | Bereinigung wurde unterbrochen; Zustand und Backup prüfen, keine Dateien manuell löschen. |
| `finalized` | Classic-Bereinigung abgeschlossen; lokale Quarantäne kann noch vorhanden sein. |

Der einfachste Rückweg ist: Box sauber ausschalten, Testkarte entnehmen, unveränderte Originalkarte einsetzen und starten. Alternativ das vollständige SD-Abbild auf einer separaten Karte mit einem PC wiederherstellen. Der mitgelieferte Linux-Recovery-Helfer ist für erfahrene Anwender; siehe [technische Dokumentation](classic-ng-migration-development.md#failure-handling-and-remaining-release-blockers). Er überschreibt das ausgewählte Zielmedium vollständig. Niemals das laufende Systemlaufwerk verwenden.

Bei Problemen im [Issue-Tracker](https://github.com/splitti/MuPiBox-Classic2NG-Migration/issues) Classic-Version, DietPi-Version, Pi-Modell, Script-Version, Status und bereinigte Fehlermeldungen angeben. Keine vollständigen Backups, Zugangsdaten, PINs, privaten Medien oder unbereinigten Protokolle veröffentlichen.

## 7. Nur Daten übernehmen, wenn NG bereits installiert ist

Dann ist die In-place-Migration nicht nötig. Ein kompatibler NG-Build kann ein Classic-ZIP über Admin → Wartung → Wiederherstellung importieren. Vorher auch NG sichern: der Import kann portable Inhalte ersetzen und gleichnamige Medien überschreiben. Die portable Wiederherstellung übernimmt weniger Einstellungen als die In-place-Migration. Leere Bibliotheken werden dort abgelehnt. Siehe [technische Dokumentation](classic-ng-migration-development.md#restore-on-an-existing-ng-installation).

## Befehle auf einen Blick

| Befehl (`sudo bash migrate-classic-to-ng.sh …`) | Funktion |
| --- | --- |
| `--check` | Vorprüfung ohne Änderungen |
| Ohne Argumente / `--download` | Interaktiver Download und Migration |
| `--status` | Aktuelle Migrationsphase anzeigen |
| `--rollback` | Vor Installationsbeginn Classic-Dienste wiederherzustellen versuchen |
| `--finalize` | Nach Neustart und Prüfung Classic aus aktiven Pfaden entfernen |
| `--purge-classic` | Quarantäne extern archivieren, prüfen und lokal löschen |
| `--cleanup-plan` | Paketentfernung simulieren |
| `--purge-packages PAKET` | Geprüfte, ausgewählte Pakete entfernen |
| `--help` | Alle Optionen anzeigen |

Aktueller Stand: Standalone-Script `v1.1.0-migration-rc.2-tools.1`, NG-Paket `1.1.0-migration-rc.2`. Beide bleiben Testversionen. Die [Hardware-Testcheckliste](HARDWARE-TEST.md) zeigt die noch ausstehenden Prüfungen.
