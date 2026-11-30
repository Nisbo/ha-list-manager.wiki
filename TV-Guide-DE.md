# TV-Programm

[English](TV-Guide) · **Deutsch**

**Vorschau auf HA List Manager 1.1.0 Beta 8.**

Die TV-Programm-Karte zeigt die Sendungen deiner ausgewählten Sender als Zeitraster. Du kannst das geladene Programm durchsuchen, Sendungen als persönliche Favoriten speichern und ein Home-Assistant-Skript zum Umschalten aufrufen.

## Programmquellen und Sender einrichten

1. Öffne als Administrator **HA List Manager → TV-Programm**. Wähle ein Land und eine Open-EPG-Quelle und klicke auf **Programm hinzufügen**.
2. Für einen anderen Anbieter öffnest du **Eigene XMLTV-Quelle**. Gib einen Namen und die direkte URL zu einer XMLTV-Datei an. Die Adresse kann auf unkomprimiertes XML oder eine mit gzip komprimierte Datei zeigen. Das Land ist optional.
3. Wähle die gewünschten Sender und speichere die Einstellungen. Du kannst mehrere Quellen gleichzeitig verwenden. Über **Im TV-Programm anzeigen** lässt sich eine Quelle ausblenden, während ihre Senderauswahl gespeichert bleibt.
4. Füge im Dashboard die Karte **TV-Programm** hinzu.

Die Integration lädt sichtbare Quellen täglich gegen 20:30 Uhr deutscher Zeit. Mit **Jetzt aktualisieren** kannst du den Abruf manuell starten. Der angezeigte Zeitraum hängt von der Quelle ab. Beim Aktualisieren ersetzt die Integration den gespeicherten Programmstand der Quelle. Sendungen aus der Vergangenheit stehen zur Suche, solange sie im geladenen Programm enthalten sind.

## Karte bedienen

- Beim Öffnen springt die Zeitachse zu **Jetzt**. Mit dem Datum wechselst du den Tag. Die Lupen mit Plus und Minus ändern den Maßstab der Zeitachse. Die Schriftgröße speichert die Karte im Browser. In einer Home-Assistant-**Panelansicht** füllt sie die Seitenbreite. Der Vollbildbutton nutzt den ganzen Bildschirm. Die Titelzeile lässt sich im Karteneditor für Panel und Vollbild ausblenden.
- **Heute Abend** springt eine Stunde vor den eingestellten Primetime-Beginn. Ohne eingetragenen Beginn springt die Karte auf 19:00 Uhr. Ein Beginn allein ergibt eine gestrichelte senkrechte Markierung. Mit einer Endzeit erscheint ein Balken über dem Zeitraum. Die Farbe lässt sich im Karteneditor einstellen.
- Öffne eine Sendung für Beschreibung und Laufzeitinformationen. Vorschau, Produktionsjahr, Genres und Produktionsländer erscheinen, wenn der Feed sie liefert.
- Die Lupe in der Bedienleiste durchsucht das geladene Programm. Die Lupe neben dem Sendungstitel sucht nach weiteren Ausstrahlungen dieses Titels. Mit **Auch Beschreibungen durchsuchen** beziehst du die Beschreibung ein. Die Ergebnisliste springt zur laufenden oder nächsten passenden Sendung, wenn es eine gibt. Über **Frühere Treffer** erreichst du ältere Ausstrahlungen. Der Pfeil **Im Programm zeigen** springt zum ausgewählten Termin.
- Wenn [TMDB-Token und Streaming-Land in der Watchlist](Watchlist-DE#einrichtung) hinterlegt sind, öffne eine Sendung und wähle **In TMDB suchen**. Du kannst nach allen Titeln, Filmen oder Serien suchen. Öffne den passenden Treffer für **Wo ansehen?** oder füge ihn zur Watchlist hinzu. Bei gleichnamigen Treffern kann das Produktionsjahr aus dem EPG die Sortierung beeinflussen.

## TV-Favoriten

Mit dem Stern in den Sendungsdetails speicherst du einen Favoriten für dein Home-Assistant-Konto. Bei einem Titel mit Doppelpunkt kannst du den Teil davor für weitere Folgen oder den vollständigen Titel auswählen.

- **Übersicht** zeigt je Favorit den nächsten Termin. Ein gespeicherter Favorit bleibt auch ohne anstehende Ausstrahlung sichtbar.
- **Timeline** zeigt kommende Ausstrahlungen einzeln in zeitlicher Reihenfolge. Vor jedem Sendetag steht eine Überschrift. Für den aktuellen Tag steht dort **Heute**. Über **Weitere Ausstrahlungen** lädst du die nächsten Einträge.

Ein Klick auf den Sendungsnamen öffnet die Details. Die Lupe sucht weitere Ausstrahlungen, der Pfeil springt ins Zeitraster und der Stern entfernt den Favoriten nach einer Bestätigung.

## Mit „Live öffnen“ ein Skript starten

1. Öffne **Einstellungen → Automatisierungen & Szenen → Skripte → Skript erstellen → Neues Skript erstellen**.
2. Öffne oben rechts das Drei-Punkte-Menü und wähle **In YAML bearbeiten**. Ersetze den Inhalt durch das [kopierfertige EPG-Demo-Skript](https://raw.githubusercontent.com/wiki/Nisbo/ha-list-manager/examples/tv-guide-live-notification.yaml). Füge den ganzen Block ab `alias:` ein und speichere ihn.
3. Wähle unter **HA List Manager → TV-Programm → Live öffnen** das Skript **HA List Manager · TV Guide Live Demo**. Trage die Zielnamen ein, beispielsweise `Wohnzimmer` und `Schlafzimmer`, jeweils in einer eigenen Zeile. Speichere die Einstellungen.
4. Öffne eine Sendung und wähle **Live öffnen**. Wähle das Ziel und klicke auf **Sender öffnen**. Im Karteneditor kannst du ein festes Ziel vorauswählen.

Das Demo-Skript zeigt die empfangenen Werte in einer persistenten Home-Assistant-Benachrichtigung. In deinem eigenen Skript ordnest du die Sender und Ziele deiner Hardware oder App zu.

Bei mehreren Quellen kannst du die Quellkennung und Senderkennung zusammen für die Zuordnung verwenden. Jede Quelle vergibt ihre eigenen Senderkennungen.

| Skriptvariablen | Inhalt |
| --- | --- |
| `action`, `player` | Aktion `tune` und gewähltes Ziel |
| `station_name`, `station_id` | Anzeigename und XMLTV-Kennung des Senders |
| `feed_name`, `feed_id` | Anzeigename und Kennung der Quelle |
| `title`, `subtitle`, `episode`, `description` | Sendungsname und verfügbare Folgen- und Beschreibungstexte |
| `start`, `end` | Sendezeiten als ISO-8601-Zeitstempel mit Zeitzonenoffset |
| `is_live`, `airing_status` | Wahrheitswert für „läuft gerade“ und Status `past`, `live` oder `future` |
| `year`, `genres`, `countries`, `image_url` | Verfügbare Produktions- und Bilddaten aus dem Feed |

## Datensicherung

Die EPG-Einstellungen, Programmdaten und TV-Favoriten liegen in Home Assistants Konfigurationsspeicher. Sie gehören zu einer Home-Assistant-Sicherung, die die Konfiguration einschließt. Die [Datenbanksicherung von HA List Manager](Backup-and-Restore-DE) umfasst die SQLite-Datenbank der Integration.
