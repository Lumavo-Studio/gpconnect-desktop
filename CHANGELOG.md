# Änderungsprotokoll – GpConnect Desktop

## 1.4.0 – 17.12.2026

### Neu
- **Dienstpläne**: Monat auswählen, Dienstplan erstellen (optional mit Vorlage aus dem Vormonat),
  per Klick oder Tastatur bearbeiten (F, S, N, T, B, FB, U, K, X), Notizen je Dienst, Stunden je
  Person, Besetzung je Tag, Wochenenden und Feiertage (inkl. Niedersachsen) markiert.
  Entwurf/Veröffentlichen, Druck im A4-Querformat. Erstellen und Bearbeiten nur durch die
  Administration; Betreuerinnen und Betreuer sehen veröffentlichte Pläne und können drucken.
  „Mein Dienst“ auf der Übersicht.
- **Bewohner-Zugang für getrennte Netzwerke**: eigener, verschlüsselter Zugang (TCP 47822) auf dem
  Teamserver nur für Bewohnerkonten – Bewohner-Geräte im Bewohner-WLAN sehen ihre Termine,
  Nachrichten usw., ohne Zugriff auf das Mitarbeiternetz. Verbindungscode erneuerbar.
- **Verbinden per Code** für Geräte, die das Team nicht automatisch finden (anderes Subnetz, VPN).
- **Benutzerwechsel im Sperrbildschirm**: Unten links stehen alle Benutzer, die sich an diesem
  Gerät angemeldet haben – anklicken, Passwort eingeben, fertig.
- **Übergabebuch**: Datumsfeld beim Eintragen und Bearbeiten.
- Betreuerinnen und Betreuer dürfen Termine erstellen, bearbeiten und löschen sowie die Notizen
  der Bewohnerakte hinzufügen und bearbeiten.
- Drucken über den systemeigenen Druckdialog (Windows und macOS).

## 1.3.0 – 17.12.2026

### Neu
- **Teambetrieb immer aktiv – ohne Einrichtung**: Alle Geräte im selben WLAN/LAN finden sich
  automatisch. Das erste Gerät wird Teamserver, alle weiteren verbinden sich selbstständig.
  Kein Verbindungscode, keine Befehle, keine Modusauswahl mehr. Anmeldung einfach mit den
  Benutzerdaten des Teams. Fällt der Teamserver aus, verbindet sich das Gerät automatisch wieder.
- **Hintergrundbetrieb**: Schließen des Fensters beendet die Anwendung nicht mehr – sie läuft
  mit dem Dienst im Infobereich (macOS: Menüleiste/Dock) weiter. Beenden über das Menü des
  Symbols oder in den Einstellungen. Start mit dem System (Autostart) standardmäßig an,
  abschaltbar unter Einstellungen → Netzwerk.
- **Windows 32 Bit (x86)** zusätzlich zu 64 Bit – jeweils als Installer und portable Version.
- Team-Statusanzeige im Anmeldebildschirm mit Details und „Erneut suchen“.
- Neue Teamübersicht in den Einstellungen (animierte Verbindung, Teamname, Online-Liste,
  Adressen, Zertifikat, Firewall-Hinweis).
- Neue Animationen: Lichtkegel unter dem Mauszeiger auf Karten, Fortschrittsleiste beim
  Seitenwechsel, gestaffelter Einstieg im Anmeldebildschirm, Signal- und Wellenanimationen
  des Teamstatus, Live-Puls bei Änderungen anderer.
- Testzugang: **Lennox / 56964** (Administrator) bei neuen Installationen.

### Geändert
- Anmeldebildschirm ohne Werbezeilen („Live im Team …“, „Lokal & verschlüsselt …“).
- Unterstützte Systeme: Windows 10/11 (x64, x86) und macOS (Apple Silicon, Intel).
  Linux-Pakete werden nicht mehr erstellt.

### Behoben
- **Ruckelnde Startanimation**: Der Startbildschirm verwendet nur noch GPU-beschleunigte
  Eigenschaften (keine animierten Weichzeichner/Schatten, Fortschritt per `transform`),
  der Netzwerk-Hintergrund zeichnet gebündelt und pausiert im Hintergrund.

### Technik
- Neue Module `backend/network/team.js` (Rollenwahl, Wiederverbindung, Teamwechsel) und
  `fresh.js`; UDP-Ankündigung `GPC_DISCOVER_2` mit Team-ID, Alter und Zertifikats-Fingerabdruck.
- Vertrauen beim ersten Kontakt (TOFU): Das Zertifikat des Teamservers wird beim Beitritt
  gespeichert und danach geprüft.
- Endpunkte `/api/network/status|rescan|config|name`; `connect/disconnect/host/regenerate` entfallen.
- Argon2id-Fallback über `@noble/hashes` für Windows x86 (Node 22, ohne `crypto.argon2`).
- Tauri: Infobereichssymbol, Autostart-Plugin, `NSLocalNetworkUsageDescription` für macOS.

## 1.2.0 – 16.12.2026

### Neu
- **Netzwerkbetrieb mit Live-Synchronisierung**: Ein Rechner wird „Server“, weitere Rechner im
  selben Netzwerk verbinden sich per Verbindungscode. Berichte, Übergaben und alle anderen Daten
  erscheinen sofort auf allen Rechnern (Server-Sent Events), inkl. „Wer ist online“, Live-Status
  in der Kopfleiste und Hinweisen mit „Öffnen“. Automatische Serversuche im Netzwerk (UDP),
  TLS-Verschlüsselung mit Zertifikats-Pinning, Netzwerkschlüssel, Code erneuern.
  Siehe [docs/NETZWERK.md](docs/NETZWERK.md).
- **macOS** (Apple Silicon und Intel, ab macOS 10.15) und **Linux** (x64: AppImage, .deb, .rpm).
- **Übergabebuch**: Schichtübergaben in Früh-, Spät- und Nachtdienst, Markierung „Wichtig“,
  Bezug zu Bewohnern, Lesebestätigungen („Gelesen von …“), Tagesnavigation, Drucken,
  Zähler für ungelesene Übergaben in der Navigation.
- **Bewohnerakten**: Kartenübersicht mit Zimmer, Alter, Bezugsbetreuer/in, wichtigen Hinweisen
  (Allergien, Medikation, Auflagen), Notfallkontakt; Detailansicht mit Berichten und Übergaben;
  Status „Ausgezogen“.
- **Berichte**: Zuordnung zu Bewohnern, Filter nach Bewohner, **Vorlagen** je Kategorie
  (Tagesbericht, Gespräch, Vorkommnis …).
- Dashboard: Kennzahlen und Widget für ungelesene Übergaben und Bewohner.
- Befehlspalette und Suche finden Bewohner; Benachrichtigungen für Übergaben.

### Geändert
- **Neues Logo**: Haus mit Betreuer/in und Kind – passend für Wohngruppen.
- Tastenkürzel werden überall als **„Ctrl“** angezeigt (statt „Strg“). Ctrl+1…9 für alle Bereiche.
- Texte und Anmeldebildschirm auf den Einsatz in Wohngruppen ausgerichtet.

### Technik
- Neue Endpunkte `/api/events`, `/api/presence`, `/api/network/*`, `/api/residents`,
  `/api/handover`; Datenbank-Migration 3. 39 API-Tests + 12 Netzwerktests.
- Backend-Build für Windows, Linux und macOS (`--target`), GitHub-Actions-Workflow für macOS.

## 1.1.0 – 16.12.2026

### Neu
- **Portable Version ohne Installation**: `GpConnect Desktop Portable.exe` ist eine einzige Datei.
  Der lokale Dienst ist eingebettet und wird automatisch entpackt. Fehlt die WebView2-Laufzeit,
  wird sie still im Hintergrund nachinstalliert. Optional Datenordner neben der EXE (USB-Stick).
- **Persönliche Notizen**: farbige Karten, Anheften, Erledigt-Status, Suche, Ctrl+N.
- **Befehlspalette & globale Suche** (Ctrl+K): Seiten, Aktionen und Suche über Notizen, Berichte,
  Termine, Aufgaben und Nachrichten (nur, was der Benutzer sehen darf).
- **Benachrichtigungszentrale** (Glocke): ungelesene Nachrichten, Mitteilungen, überfällige und heute
  fällige Aufgaben, heutige Termine.
- **Bildschirmsperre** (Ctrl+L) mit Uhr, Entsperren per Passwort, Abmeldung nach 5 Fehlversuchen.
- **Tastenkürzel** (F1): Ctrl+1…7 Bereiche, Ctrl+, Einstellungen, Ctrl+B Seitenleiste,
  Ctrl+Shift+D Hell/Dunkel.
- **Kopfleiste** mit Seitentitel, Suche, Uhr, Benachrichtigungen, Design-Schalter und Sperre.
- **Darstellung**: Design „System“, fünf Akzentfarben, Animationsstufe (Voll / Reduziert / Aus).
- Anmeldung: „Benutzernamen merken“, Hinweis bei aktiver Feststelltaste.
- Einstellungen → Über zeigt Laufmodus (portabel/installiert) und Datenablage.

### Geändert
- Name überall einheitlich **„GpConnect Desktop“**.
- **Passwortregel**: mindestens 3 Zeichen (Buchstaben, Ziffern oder beides). Beim Passwortwechsel,
  in den Einstellungen und beim Anlegen von Benutzern zeigt eine animierte **Stärkeanzeige**
  Bewertung, geschätzte Knackzeit und Empfehlungen; die Wiederholung wird live geprüft.
- Neuer animierter **Splashscreen** (Logo zeichnet sich auf, Fortschritt in Prozent),
  **Begrüßungs-/Ladebildschirm** nach der Anmeldung, Login mit animiertem Netzwerk-Hintergrund.
- Animationen: Seitenübergänge, gestaffeltes Einblenden, gleitender Navigationsindikator,
  Ripple-Effekt, Feder-Dialoge, Toasts mit Fortschrittsbalken, Skelett-Ladeanzeigen,
  hochzählende Kennzahlen, Konfetti bei erledigten Aufgaben, kreisförmiger Designwechsel.
- Dashboard: Kennzahl „Offene Notizen“ und Widget „Angeheftete Notizen“.

### Technik
- Datenbank-Migration 2 (Tabelle `notes`), neue Endpunkte `/api/notes`, `/api/search`,
  `/api/notifications`, `/api/auth/verify`. 39 API-Tests.
