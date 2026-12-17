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

## Getrennte Netzwerke (Bewohner-WLAN)
Viele Einrichtungen trennen das Mitarbeiternetz (Büro-PCs) vom Netz der Bewohner, damit Fremde
und Bewohner keine Angriffe auf das Mitarbeiternetz ausführen können. GpConnect Desktop
unterstützt das ohne die Trennung aufzuheben:

1. Am Teamserver: Einstellungen → Netzwerk → „Getrennte Netzwerke“ → **Bewohner-Zugang einschalten**.
2. Die IT erlaubt vom Bewohnernetz zum Teamserver **nur TCP 47822**. Alle anderen Ports
   (insbesondere TCP 47820) bleiben gesperrt.
3. Am Bewohner-Gerät: Anmeldeseite → Team-Anzeige → **„Mit Code verbinden“** → angezeigten
   Code `GPC-…` eingeben. Danach mit dem Bewohnerkonto anmelden.

Über den Bewohner-Zugang (TCP 47822) können sich **nur Bewohnerkonten** anmelden; Mitarbeiter- und
Verwaltungsfunktionen sind dort gesperrt. Der Code lässt sich jederzeit erneuern – bereits
verbundene Geräte müssen dann neu verbunden werden.

**Verbinden per Code (Mitarbeitende):** Geräte des Teams in einem anderen Subnetz oder per VPN
können sich mit dem Mitarbeiter-Code (Einstellungen → Netzwerk) über TCP 47820 verbinden.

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
| TCP 47822 | Bewohner-Zugang (nur bei getrennten Netzwerken, nur Bewohnerkonten) |

Windows fragt beim ersten Start nach dem Netzwerkzugriff – **„Zugriff zulassen“** für private
Netzwerke wählen. macOS fragt nach dem Zugriff auf das lokale Netzwerk – „Erlauben“.
In Netzen, die UDP-Broadcasts blockieren (manche Gast-WLANs), können sich Geräte nicht finden.

## Fehlerbehebung
| Problem | Lösung |
|---|---|
| Status bleibt „Team wird gesucht“ | Gleiches WLAN? Firewall-Freigabe erteilt? „Erneut suchen“ |
| „Teamserver nicht erreichbar“ | Läuft GpConnect Desktop am Teamserver (Symbol im Infobereich)? |
| Bewohner-Gerät findet das Team nicht | Bewohner-Zugang eingeschaltet? TCP 47822 freigegeben? „Mit Code verbinden“ |
| Zwei getrennte Teams entstanden | Am Gerät ohne eigene Daten: Anwendung beenden, Datenordner löschen, neu starten |
