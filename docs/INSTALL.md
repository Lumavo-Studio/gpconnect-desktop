# GpConnect Desktop – Installation

GpConnect Desktop läuft unter **Windows 10/11 (64 und 32 Bit)** und **macOS 10.15+ (Apple Silicon
und Intel)**. Es muss nichts zusätzlich installiert und kein Befehl eingegeben werden – der
lokale Dienst ist in der Anwendung enthalten und startet automatisch mit ihr.

Downloads: [Releases](https://github.com/Lumavo-Studio/gpconnect-desktop/releases/latest)

| Datei | System |
|---|---|
| `GpConnect-Desktop_1.4.0_Windows_x64_Setup.exe` | Windows 64 Bit, Installation |
| `GpConnect-Desktop_1.4.0_Windows_x86_Setup.exe` | Windows 32 Bit, Installation |
| `GpConnect-Desktop_1.4.0_Windows_x64_Portable.zip` | Windows 64 Bit, ohne Installation |
| `GpConnect-Desktop_1.4.0_Windows_x86_Portable.zip` | Windows 32 Bit, ohne Installation |
| `GpConnect-Desktop_1.4.0_macOS_arm64.dmg` | Mac mit Apple-Chip (M1–M4) |
| `GpConnect-Desktop_1.4.0_macOS_x64.dmg` | Mac mit Intel-Prozessor |

Welche Windows-Version? Einstellungen → System → Info → „Systemtyp“. Im Zweifel 64 Bit.

## Windows

### Portabel – ohne Installation
1. ZIP entpacken (z. B. auf den Desktop oder einen USB-Stick).
2. `GpConnect Desktop Portable.exe` doppelklicken – fertig. Keine Administratorrechte nötig.
3. Fehlt die Microsoft Edge WebView2-Laufzeit (sehr selten), wird sie automatisch im
   Hintergrund nachgeladen (Internet nötig).

Die Daten liegen im Ordner **`GpConnect Desktop Daten`** neben der EXE (Anzeige unter
Einstellungen → Über).

### Installation
1. `…_Setup.exe` starten, Sprache wählen, Ordner bestätigen (Standard `%LOCALAPPDATA%\GpConnect Desktop`).
2. Startmenü-Eintrag wird angelegt; Desktop-Verknüpfung optional.

SmartScreen-Warnung (Datei nicht signiert): „Weitere Informationen“ → „Trotzdem ausführen“.

**Firewall:** Beim ersten Start fragt Windows ggf. nach dem Netzwerkzugriff für
„gpconnect-backend“. Bitte **„Zugriff zulassen“** (private Netzwerke) wählen – sonst können sich
die Geräte nicht finden.

## macOS
1. Passendes DMG öffnen und **GpConnect Desktop** in **Programme** ziehen.
   (Apple-Menü → „Über diesen Mac“: „Chip Apple …“ = arm64, „Prozessor Intel …“ = x64)
2. Erster Start: Die App ist nicht von Apple notarisiert.
   **Rechtsklick** auf die App → **Öffnen** → **Öffnen** (oder Systemeinstellungen →
   Datenschutz & Sicherheit → „Dennoch öffnen“).
3. Die Frage nach dem Zugriff auf das **lokale Netzwerk** mit „Erlauben“ beantworten.

## Erster Start
- Der Startbildschirm prüft den Dienst und die Datenbank und sucht das Team im Netzwerk.
- Anmeldung mit den Zugangsdaten Ihrer Administration. Neue Installation, Testzugang:
  **Lennox / 56964** (Administrator). Bitte danach ein eigenes Administratorkonto anlegen und
  das Testkonto sperren oder das Passwort ändern.
- Mehrere Geräte: einfach überall starten – siehe [NETZWERK.md](NETZWERK.md).

## Hintergrundbetrieb
Das Fenster schließen beendet GpConnect Desktop **nicht**: Die Anwendung läuft im Infobereich
(Windows, neben der Uhr) bzw. in der Menüleiste/im Dock (macOS) weiter, damit das Team jederzeit
erreichbar ist. Öffnen per Klick auf das Symbol, **Beenden** über dessen Menü oder unter
Einstellungen → Netzwerk. Dort lässt sich auch „Mit dem System starten“ abschalten.

## Datenablage
| System | Ordner |
|---|---|
| Windows (installiert) | `%APPDATA%\de.lumavostudios.gpconnect-desktop\` |
| Windows (portabel) | `GpConnect Desktop Daten\` neben der EXE |
| macOS | `~/Library/Application Support/de.lumavostudios.gpconnect-desktop/` |

Darin: `gpconnect.db` (Datenbank), `backups/`, `logs/`, `network.json`/`tls/` (Team).
Auf Mitgliedsgeräten liegen die Fachdaten ausschließlich auf dem Teamserver.

## Datensicherung
- Automatische tägliche Sicherung (Einstellungen → System), manuell „Jetzt sichern“ –
  bitte auf dem **Teamserver** durchführen.
- Wiederherstellen: Anwendung beenden, `gpconnect.db` (und ggf. `-wal`/`-shm`) umbenennen,
  gewünschte Sicherung aus `backups/` als `gpconnect.db` kopieren, starten.

## Deinstallation
- **Windows**: Einstellungen → Apps → GpConnect Desktop → Deinstallieren. Portabel: Ordner löschen.
- **macOS**: App aus „Programme“ in den Papierkorb; Daten ggf. im oben genannten Ordner löschen.
