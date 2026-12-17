# GpConnect Desktop – Teambetrieb im WLAN/LAN

GpConnect Desktop arbeitet **immer im Team**. Es gibt nichts einzurichten: Alle Geräte im selben
WLAN oder LAN finden sich automatisch, und jede Person meldet sich mit ihren eigenen
Benutzerdaten an. Ein Bericht, den Person A schreibt, erscheint sofort bei Person B.

## So funktioniert es
1. GpConnect Desktop auf allen Geräten starten – alle im selben WLAN/LAN.
2. Das **erste Gerät** wird automatisch **Teamserver** und hält die Daten.
3. Jedes weitere Gerät findet den Teamserver (UDP-Suche) und verbindet sich selbstständig.
4. Anmelden mit den Benutzerdaten des Teams – fertig.

Die Statusanzeige oben rechts im Anmeldebildschirm zeigt das Team; per Klick gibt es Details
und „Erneut suchen“. In den Einstellungen → Netzwerk sieht der Administrator am Teamserver den
Teamnamen, wer gerade online ist, die Adressen und das Zertifikat.

## Regeln der automatischen Rollenwahl
- Ein Gerät mit **eigenen Daten** bleibt immer Teamserver bzw. Mitglied seines Teams.
- Ein **neues, leeres** Gerät tritt einem gefundenen Team bei. Gibt es mehrere, wird das Team
  mit Daten und dann das ältere bevorzugt.
- Starten zwei leere Geräte gleichzeitig, einigen sie sich automatisch auf eines.
- Ist der Teamserver kurz weg (Neustart, WLAN), zeigen die Mitglieder „nicht erreichbar“ und
  verbinden sich danach von selbst wieder – auch bei geänderter IP-Adresse.
- Ändert sich die Rolle eines Geräts, kehrt es zur Anmeldung zurück.

## Empfehlung
Teamserver sollte ein Gerät sein, das möglichst immer läuft (z. B. der Büro-PC). Dafür läuft
GpConnect Desktop nach dem Schließen des Fensters im Hintergrund weiter und startet mit dem
System. Datensicherungen werden auf dem Teamserver erstellt.

## Sicherheit
- Die Verbindung ist mit **TLS** verschlüsselt. Der Teamserver erzeugt ein eigenes Zertifikat.
- Beim ersten Beitritt speichert das Gerät den Fingerabdruck dieses Zertifikats und prüft ihn
  danach bei jeder Verbindung (Vertrauen beim ersten Kontakt, „TOFU“). Der Fingerabdruck ist am
  Teamserver unter Einstellungen → Netzwerk einsehbar.
- Jede Anfrage trägt die Team-Kennung; der Teamserver weist fremde Anfragen ab.
- Anmeldung, Berechtigungen und Sperren werden ausschließlich auf dem Teamserver geprüft.
- Bitte nur in vertrauenswürdigen (privaten) Netzwerken verwenden, nicht in öffentlichen WLANs.

## Firewall und Ports
| Port | Zweck |
|---|---|
| TCP 47820 | Teamserver (HTTPS) |
| UDP 47821 | Automatische Teamsuche |

Windows fragt beim ersten Start nach dem Netzwerkzugriff – **„Zugriff zulassen“** für private
Netzwerke wählen. macOS fragt nach dem Zugriff auf das lokale Netzwerk – „Erlauben“.
In Netzen, die UDP-Broadcasts blockieren (manche Gast-WLANs), können sich Geräte nicht finden.

## Fehlerbehebung
| Problem | Lösung |
|---|---|
| Status bleibt „Team wird gesucht“ | Gleiches WLAN? Firewall-Freigabe erteilt? „Erneut suchen“ |
| „Teamserver nicht erreichbar“ | Läuft GpConnect Desktop am Teamserver (Symbol im Infobereich)? |
| Zwei getrennte Teams entstanden | Am Gerät ohne eigene Daten: Anwendung beenden, Datenordner löschen, neu starten |
