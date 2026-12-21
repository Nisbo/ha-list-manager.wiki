# TV-Programm

[English](TV-Guide) · **Deutsch**

**Ab HA List Manager 1.1.0.**

Die TV-Programm-Karte zeigt die Sendungen deiner ausgewählten Sender als Zeitraster. Du kannst das geladene Programm durchsuchen, Sendungen als persönliche Favoriten speichern und mit **Live öffnen** auf einem eingerichteten [TV-Ziel](#tv-ziele-einrichten) umschalten. Für die direkte Senderwahl im Dashboard gibt es die [TV-Fernbedienung](TV-Remote-DE).

## Programmquellen und Sender einrichten

1. Öffne als Administrator **HA List Manager → TV-Programm → Quellen**. Wähle ein Land und eine Open-EPG-Quelle und klicke auf **Programm hinzufügen**.
2. Für einen anderen Anbieter öffnest du **Eigene XMLTV-Quelle hinzufügen**. Gib einen Namen und die direkte URL zu einer XMLTV-Datei an. Die Adresse kann auf unkomprimiertes XML oder eine mit gzip komprimierte Datei zeigen. Das Land ist optional.
3. Wähle die gewünschten Sender und speichere die Einstellungen. Du kannst mehrere Quellen gleichzeitig verwenden. Über **Im TV-Programm anzeigen** lässt sich eine Quelle ausblenden, während ihre Senderauswahl gespeichert bleibt.
4. Füge im Dashboard die Karte **TV-Programm** hinzu.

Unter **Uhrzeit für die tägliche Aktualisierung** stellst du den Abruf für alle eingeblendeten Quellen ein. Standard ist 20:30 Uhr in der Zeitzone aus den Systemeinstellungen von Home Assistant. Die gespeicherte URL einer eigenen Quelle kannst du unter **Eigene Quelle bearbeiten** ansehen, kopieren und ändern. Mit **Jetzt aktualisieren** kannst du den Abruf manuell starten. Der angezeigte Zeitraum hängt von der Quelle ab. Beim Aktualisieren ersetzt die Integration den gespeicherten Programmstand der Quelle. Sendungen aus der Vergangenheit stehen zur Suche, solange sie im geladenen Programm enthalten sind.

Die Verwaltung bestätigt die Senderauswahl, sobald sie gespeichert ist. Home Assistant lädt die Programmdaten neu ausgewählter Sender im Hintergrund und behält die vorhandenen Daten der weiterhin ausgewählten Sender. Beim Abwählen ist kein neuer Abruf nötig. Du kannst die Seite während des Ladens verlassen. Wenn du auf der Seite bleibst, wechselt die Meldung, sobald die Aktualisierung abgeschlossen ist.

### Anzeigenamen pro Quelle wählen

Seit **1.2.0b3** kannst du unter **TV-Programm → Quellen** über der Senderauswahl den **Anzeigenamen** wählen. Die Formate folgen der Reihenfolge, die die XMLTV-Quelle liefert. Eine Quelle kann zum Beispiel `DE • ZDF`, `ZDF` und `DE - ZDF` in dieser Reihenfolge liefern. Die Senderauswahl zeigt das gewählte Format direkt neben den Logos. Fehlt bei einem Sender ein Name an dieser Position, wird **Format 1** verwendet. Der gewählte Name erscheint im TV-Programm und in der TV-Fernbedienung. Senderauswahl und gespeicherte Zuordnungen bleiben erhalten.

## Sender beim Umschalten erkennen

Öffne unter **TV-Programm → Quellen** die gewünschte Quelle, wähle **Sender erkennen** und stelle den Media Player ein, auf dem du gerade fernsiehst.

1. Schalte mit deiner Fernbedienung um. Solange das Fenster geöffnet ist, aktualisiert sich die Trefferliste, wenn der Media Player eine Änderung meldet.
2. Wähle die gewünschten Sender an oder ab. In der Liste stehen auch noch nicht ausgewählte Sender. Bei parallelen Ausstrahlungen oder SD- und HD-Varianten können mehrere Treffer erscheinen.
3. Schließe das Fenster, um die Erkennung zu stoppen. Deine Änderungen bleiben in der Senderauswahl. Übernimm sie mit **Einstellungen speichern**.

Die Erkennung gleicht den vom Media Player gemeldeten Titel mit den gerade laufenden Sendungen der gewählten Quelle ab. Bei jedem Treffer stehen die Sendezeiten aus dieser Quelle. Parallele Ausstrahlungen und zeitversetztes Fernsehen können die eindeutige Zuordnung erschweren.

## Senderreihenfolge festlegen

Unter **TV-Programm → Senderreihenfolge** stehen die ausgewählten Sender aller eingeblendeten Quellen in einer gemeinsamen Liste. Verschiebe sie am Rechner oder Handy am Griff. Du kannst auch die Auf- und Ab-Buttons verwenden oder die gewünschte Positionsnummer eingeben. Für die Tastatur fokussierst du zuerst den Griff und drückst ↑ oder ↓. Jede Änderung wird automatisch gespeichert und gilt für TV-Programm und TV-Fernbedienung.

## Karte bedienen

![TV-Programm mit laufenden Sendungen und markierten Favoriten](images/en/tv-guide-overview.png)

- Beim Öffnen springt die Zeitachse zu **Jetzt**. Mit dem Datum wechselst du den Tag. Die Lupen mit Plus und Minus ändern den Maßstab der Zeitachse. Die Karte speichert Schriftgröße und Einklappzustand im Browser. In einer Home-Assistant-**Panelansicht** füllt sie die Seitenbreite. Der Vollbildbutton nutzt den ganzen Bildschirm. Die Titelzeile lässt sich im Karteneditor für Panel und Vollbild ausblenden.
- **Heute Abend** springt eine Stunde vor den eingestellten Primetime-Beginn. Ohne eingetragenen Beginn springt die Karte auf 19:00 Uhr. Ein Beginn allein ergibt eine gestrichelte senkrechte Markierung. Mit einer Endzeit erscheint ein Balken über dem Zeitraum. Die Farbe lässt sich im Karteneditor einstellen.
- Öffne eine Sendung für Beschreibung und Laufzeitinformationen. Vorschau, Produktionsjahr, Genres und Produktionsländer erscheinen, wenn der Feed sie liefert.
- Die Lupe in der Bedienleiste durchsucht das geladene Programm. Die Lupe neben dem Sendungstitel sucht nach weiteren Ausstrahlungen dieses Titels. Mit **Auch Beschreibungen durchsuchen** beziehst du die Beschreibung ein. Die Ergebnisliste springt zur laufenden oder nächsten passenden Sendung, wenn es eine gibt. Über **Frühere Treffer** erreichst du ältere Ausstrahlungen. Der Pfeil **Im Programm zeigen** springt zum ausgewählten Termin.
- Wenn [TMDB-Token und Streaming-Land in der Watchlist](Watchlist-DE#einrichtung) hinterlegt sind, öffne eine Sendung und wähle **In TMDB suchen**. Du kannst nach allen Titeln, Filmen oder Serien suchen. Öffne den passenden Treffer für **Wo ansehen?** oder füge ihn zur Watchlist hinzu. Bei gleichnamigen Treffern kann das Produktionsjahr aus dem EPG die Sortierung beeinflussen.

## Zuletzt gewählten Sender markieren

Wähle im Karteneditor unter **Zielauswahl** die Option **Festes Ziel** und stelle ein unter **TV-Ziele** eingerichtetes Ziel ein. Aktiviere **Zuletzt gewählten Sender markieren**. Der Rahmen folgt dem letzten Senderbefehl aus TV-Programm oder TV-Fernbedienung für dieses Ziel. Home Assistant merkt sich die Auswahl auch nach dem Neuladen des Dashboards. Umschalten mit einer Hardware-Fernbedienung wird von dieser Markierung nicht erfasst.

Die Option ist standardmäßig aus. Als **Rahmenfarbe für den zuletzt gewählten Sender** ist ein dezentes Grün voreingestellt. Beide Optionen sind im Karteneditor sichtbar. Der Rahmen wirkt nur bei einem fest zugeordneten TV-Ziel.

## TV-Favoriten

Mit dem Stern in den Sendungsdetails speicherst du einen Favoriten für dein Home-Assistant-Konto. Bei einem Titel mit Doppelpunkt kannst du den Teil davor für weitere Folgen oder den vollständigen Titel auswählen.

- **Übersicht** zeigt je Favorit die laufende oder nächste Ausstrahlung. Ein gespeicherter Favorit bleibt auch ohne anstehende Ausstrahlung sichtbar.
- **Timeline** zeigt laufende und kommende Ausstrahlungen einzeln in zeitlicher Reihenfolge. Vor jedem Sendetag steht eine Überschrift. Für den aktuellen Tag steht dort **Heute**. Über **Weitere Ausstrahlungen** lädst du die nächsten Einträge.

Ein Klick auf den Sendungsnamen öffnet die Details. Die Lupe sucht weitere Ausstrahlungen, der Pfeil springt ins Zeitraster und der Stern entfernt den Favoriten nach einer Bestätigung.

Favoriten haben einen gelben Stern hinter dem Titel im Zeitraster und in der Suche. Im Karteneditor ist **Favoriten im Programm farblich markieren** standardmäßig aktiv. Du kannst die Farbe für Rahmen und dezenten Hintergrund ändern. Bei laufenden Favoriten bleibt die „Jetzt“-Hintergrundfarbe sichtbar.

## TV-Ziele einrichten

Öffne **TV-Programm → TV-Ziele → Neues TV-Ziel**. Jedes Ziel hat einen eigenen Namen, eine Home-Assistant-Entität und optional eine Zuordnungsliste. Zum Bearbeiten gehst du über den Stift in der Übersicht auf die Seite des Ziels.

- **URL an Media Player senden** ruft `media_player.play_media` auf. Setze `{sender}` an die passende Stelle im Pfad, in der Abfrage oder im Fragment einer HTTP- oder HTTPS-URL. Ein Beispiel für MagentaTV ist `https://www.magenta.tv/streamen-tv/{sender}`. Mit dem Zuordnungswert `rtl` wird daraus `https://www.magenta.tv/streamen-tv/rtl`. Ob ein Link den Sender direkt öffnet, hängt vom Player und der App ab.
- **Skript** ruft die gewählte Skript-Entität auf und übergibt die unten beschriebenen Variablen. Ein konfigurierter Zuordnungswert kommt als `station_value` mit.
- Unter **App oder Quelle ohne Zuordnung (optional)** kannst du für einen Media Player beispielsweise `MagentaTV` angeben. **Live öffnen** kann so bei fehlendem Zuordnungswert die App öffnen. Die TV-Fernbedienung zeigt für das Ziel nur Sender mit Zuordnungswert.

Pro Ziel kannst du [Ein/Aus und Zusatzbuttons](TV-Remote-DE#einaus-und-zusatzbuttons) sowie das [Einschalten beim Umschalten](TV-Remote-DE#einschalten-beim-umschalten) einrichten. Die Startlogik gilt für TV-Programm und TV-Fernbedienung.

## Zielauswahl und Sendungsdetails

Im Karteneditor legst du unter **Zielauswahl** fest, was bei **Live öffnen** passiert.

- **Vorausgewähltes Ziel** (Standard) öffnet den Auswahldialog. Das eingestellte **TV-Ziel** ist vorausgewählt und kann gewechselt werden. Ohne eingestelltes Ziel ist das zuletzt verwendete Ziel oder das einzige verfügbare Ziel vorausgewählt.
- **Festes Ziel** sendet den Befehl direkt an das eingestellte **TV-Ziel**. Ist das Ziel nicht verfügbar, zeigt die Karte einen Fehler für dieses Ziel an.

Der Zielpicker enthält die unter **TV-Ziele** eingerichteten Geräte und Skripte sowie die bisherigen Ziele aus dem Reiter **Skript**. Bei gleichem Namen hat das unter **TV-Ziele** eingerichtete Ziel Vorrang, auch wenn es gerade nicht verfügbar ist.

Unter **Sendungsdetails schließen** wählst du, wann das Fenster nach **Live öffnen** geschlossen wird.

| Einstellung | Verhalten |
| --- | --- |
| **Nie** (Standard) | Die Sendungsdetails bleiben offen. |
| **Nur nach Senderbefehl** | Das Fenster schließt, wenn Home Assistant den direkten Umschaltbefehl erfolgreich gesendet hat. |
| **Nach erfolgreichem Befehl** | Das Fenster schließt auch nach einem App-Start oder einem Skriptaufruf. |

Ein Skriptaufruf zählt für diese Einstellung als eigener Befehl, auch wenn das Skript intern den Sender wechselt. Bei einem Fehler bleiben die Sendungsdetails offen. Die rote Fehlermeldung nennt das Ziel und den verfügbaren Grund. Details zu fehlgeschlagenen Home-Assistant-Aktionen findest du im Protokoll. Die Bestätigung für einen Senderbefehl oder App-Start zeigt an, dass Home Assistant den Auftrag ausgeführt hat. Ob die Wiedergabe am Fernseher gestartet ist, hängt vom Player ab.

Die Startwartezeit läuft in Home Assistant weiter, sobald du das Einschalten bestätigt hast oder der automatische Start begonnen hat. Du kannst das Handy sperren oder die Sendungsdetails schließen. Bei geöffneten Sendungsdetails erscheint ein Fehler weiterhin im Fenster. Ist es bereits geschlossen, findest du fehlgeschlagene Wiedergabeaktionen im Home-Assistant-Protokoll. [Startwartezeit und Abbrechen](TV-Remote-DE#einschalten-beim-umschalten)

## Senderzuordnungen erstellen und testen

1. Öffne **TV-Programm → Senderzuordnungen** und lege eine Liste an. Benenne sie nach der App oder dem Gerät, etwa **MagentaTV** oder **Sat-Receiver**.
2. Trage neben dem EPG-Sender den Wert ein, den dein Gerät erwartet. Eine Liste kann von mehreren TV-Zielen verwendet werden. Speichere die Liste und wähle sie bei den gewünschten Zielen aus.
3. Wähle oberhalb der Tabelle ein **Testziel** oder klicke in einer Zeile auf **Testen** und wähle das Ziel im Dialog. Der Test sendet den aktuell eingetragenen Wert der Zeile ans Gerät oder Skript. Du kannst damit einen Wert ausprobieren, bevor du die Liste speicherst.

Die Tabelle übernimmt die unter **Quellen** ausgewählten Sender. Gleichnamige Sender mehrerer Quellen teilen sich normalerweise eine Zeile und einen gemeinsamen Wert. Die Quellen stehen unter dem Namen. Wenn du je Quelle einen anderen Wert brauchst, kannst du die Textform `Quelle | Sender=Wert` verwenden. Bei abgewählten Sendern bleiben gespeicherte Werte sichtbar und als inaktiv oder nicht gefunden gekennzeichnet. Um eine Zuordnung zu löschen, leere das Wertefeld und speichere die Liste. Leere Eingabefelder für ausgewählte Sender haben einen dezenten roten Rahmen.

Unter **Als Text anzeigen** kannst du Zuordnungen kopieren und teilen. Füge erhaltenen Text dort ein, wähle **In Tabelle übernehmen**, prüfe die Zeilen und speichere. Ein Beispiel für MagentaTV:

```text
Das Erste=das-erste
RTLZWEI=rtl2
Kabel Eins=kabel-1
ZDFneo=zdf-neo
MTV=mtv-hd
```

## Mit „Live öffnen“ ein Skript starten

1. Öffne **Einstellungen → Automatisierungen & Szenen → Skripte → Skript erstellen → Neues Skript erstellen**.
2. Öffne oben rechts das Drei-Punkte-Menü und wähle **In YAML bearbeiten**. Ersetze den Inhalt durch das [kopierfertige EPG-Demo-Skript](https://raw.githubusercontent.com/wiki/Nisbo/ha-list-manager/examples/tv-guide-live-notification-de.yaml). Füge den ganzen Block ab `alias:` ein und speichere ihn.
3. Lege unter **TV-Programm → TV-Ziele** ein Ziel mit Wiedergabeart **Skript** an und wähle **HA List Manager · TV Guide Live Demo**. Wenn du bereits ein gemeinsames Skript mit Zielnamen pro Zeile nutzt, findest du diese Einrichtung weiterhin im Tab **Skript**.
4. Öffne eine Sendung und wähle **Live öffnen**. Wähle das Ziel und klicke auf **Sender öffnen**. Mit einem **festen Ziel** entfällt die Zielauswahl. Siehe [Zielauswahl und Sendungsdetails](#zielauswahl-und-sendungsdetails).

Das Demo-Skript zeigt die empfangenen Werte in einer persistenten Home-Assistant-Benachrichtigung. Dein eigenes Skript kann anhand des Senders und Ziels eine App öffnen, umschalten oder andere Aktionen auslösen. Für Sendernummern oder App-spezifische Werte kannst du dem Ziel eine Zuordnungsliste zuweisen.

Bei mehreren Quellen kannst du die Quellkennung und Senderkennung zusammen für die Zuordnung verwenden. Jede Quelle vergibt ihre eigenen Senderkennungen.

| Skriptvariablen | Inhalt |
| --- | --- |
| `action`, `player` | Aktion `tune` und gewähltes Ziel |
| `station_name`, `station_id` | Anzeigename und XMLTV-Kennung des Senders |
| `feed_name`, `feed_id` | Anzeigename und Kennung der Quelle |
| `station_value` | Zuordnungswert bei einem Skriptziel. Ohne passenden Wert bleibt das Feld leer. Bei der gemeinsamen Skripteinrichtung entfällt es. |
| `test` | `true` beim Test aus der Zuordnungstabelle. Dieser Aufruf enthält keine Sendungsdaten. |
| `title`, `subtitle`, `episode`, `description` | Sendungsname und verfügbare Folgen- und Beschreibungstexte |
| `start`, `end` | Sendezeiten als ISO-8601-Zeitstempel mit Zeitzonenoffset |
| `is_live`, `airing_status` | Wahrheitswert für „läuft gerade“ und Status `past`, `live` oder `future` |
| `year`, `genres`, `countries`, `image_url` | Verfügbare Produktions- und Bilddaten aus dem Feed |

## Datensicherung

Die EPG-Einstellungen, Programmdaten, TV-Favoriten, TV-Ziele und Senderzuordnungen liegen in Home Assistants Konfigurationsspeicher. Sie gehören zu einer Home-Assistant-Sicherung, die die Konfiguration einschließt. Die [Datenbanksicherung von HA List Manager](Backup-and-Restore-DE) umfasst die SQLite-Datenbank der Integration.
