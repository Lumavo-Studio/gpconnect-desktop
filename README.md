# GpConnect Desktop

Professionelle Arbeitsplattform für **Wohngruppen**: Dienstpläne, Berichte, Übergabebuch,
Bewohnerakten, Termine, Nachrichten, Mitteilungen und Aufgaben – **live für das ganze Team im WLAN/LAN**.

Entwickelt von **Lumavo Studios** · Support: support.lumavostudio@proton.me

## Download

**[Neueste Version herunterladen](https://github.com/Lumavo-Studio/gpconnect-desktop/releases/latest)**

| System | Installation | Ohne Installation (portabel) |
|---|---|---|
| Windows 10/11 – 64 Bit | `…_Windows_x64_Setup.exe` | `…_Windows_x64_Portable.zip` |
| Windows 10/11 – 32 Bit | `…_Windows_x86_Setup.exe` | `…_Windows_x86_Portable.zip` |
| macOS – Apple Silicon (M1–M4) | `…_macOS_arm64.dmg` | – |
| macOS – Intel | `…_macOS_x64.dmg` | – |

Es muss nichts zusätzlich installiert und kein Befehl eingegeben werden. Ausführliche Hinweise:
[Installation](docs/INSTALL.md).

![Anmeldung](screenshots/anmeldung.png)

## Im Team arbeiten – ohne Einrichtung

1. GpConnect Desktop auf allen Geräten starten – alle im **selben WLAN oder LAN**.
2. Das erste Gerät wird automatisch Teamserver, alle weiteren verbinden sich selbstständig.
3. Mit den eigenen Benutzerdaten anmelden. Schreibt Person A einen Bericht, sieht Person B ihn sofort.

Beim Schließen des Fensters läuft GpConnect Desktop im Hintergrund weiter (Infobereich bzw.
Menüleiste), damit das Team immer erreichbar ist. Details: [Teambetrieb](docs/NETZWERK.md).

### Getrennte Netzwerke (Bewohner-WLAN)

In vielen Einrichtungen nutzen Mitarbeitende und Bewohner getrennte Netzwerke. Damit Bewohner
trotzdem ihre Termine, Nachrichten und Mitteilungen sehen, bietet der Teamserver einen eigenen
**Bewohner-Zugang** (Einstellungen → Netzwerk → „Getrennte Netzwerke“):

1. Bewohner-Zugang einschalten – es wird ein Verbindungscode (`GPC-…`) angezeigt.
2. Die IT gibt **nur TCP 47822** vom Bewohnernetz zum Teamserver frei. Port 47820 bleibt gesperrt.
3. Auf dem Bewohner-Gerät: Anmeldeseite → Team-Anzeige → **„Mit Code verbinden“** → Code eingeben.

Über diesen Zugang können sich ausschließlich Bewohnerkonten anmelden; Verwaltungsfunktionen sind
gesperrt. Details: [Teambetrieb](docs/NETZWERK.md#getrennte-netzwerke-bewohner-wlan).

![Übergabebuch](screenshots/uebergabebuch.png)

## Funktionen

- **Dienstpläne** pro Monat: erstellen, bearbeiten, veröffentlichen und drucken (A4 quer) –
  durch die Administration; Betreuer sehen veröffentlichte Pläne und „Mein Dienst“
- **Übergabebuch** für Früh-, Spät- und Nachtdienst mit „Wichtig“-Markierung und Lesebestätigung und Datumsfeld
- **Bewohnerakten** mit wichtigen Hinweisen (Allergien, Medikation, Auflagen) und Verlauf
- **Berichte** mit Vorlagen, Versionsverlauf und Archiv
- **Termine**, **Nachrichten**, **Mitteilungen** der Leitung und **Aufgaben**
- **Live-Synchronisierung** und „Wer ist online“
- Rollen Administrator / Betreuer / Bewohner, keine öffentliche Registrierung
- Automatische Abmeldung, Bildschirmsperre (Ctrl+L) mit Benutzerwechsel wie bei Windows, Schutz vor Brute-Force-Angriffen
- Tägliche Datensicherung, Aktivitätsprotokoll
- Befehlspalette (Ctrl+K), Tastenkürzel, helles/dunkles Design, Deutsch und Englisch

![Bewohner](screenshots/bewohner.png)

## Erste Anmeldung

Bei einer neuen Installation: Benutzer **Lennox**, Passwort **56964** (Administrator).
Bitte danach ein eigenes Administratorkonto anlegen und das Testkonto sperren oder das Passwort ändern.

![Team](screenshots/team.png)

## Hinweise

- Die Dateien sind nicht digital signiert. Windows SmartScreen: „Weitere Informationen“ →
  „Trotzdem ausführen“. macOS: Rechtsklick auf die App → „Öffnen“.
- Windows fragt beim ersten Start nach dem Netzwerkzugriff – bitte **„Zugriff zulassen“** wählen.
- Alle Daten bleiben im eigenen Netzwerk; es gibt keine Cloud.

Änderungen: [CHANGELOG.md](CHANGELOG.md) · Lizenz: [LICENSE](LICENSE)

© 2026 Lumavo Studios. Alle Rechte vorbehalten. Dieses Repository enthält ausschließlich
Programmdateien (Releases), Dokumentation und Screenshots – keinen Quellcode.
