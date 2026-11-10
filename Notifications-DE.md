# Benachrichtigungen

[English](Notifications) · **Deutsch**

[Startseite](Home-DE) · [Einkaufslisten](Shopping-Lists-DE) · [To-do-Listen](To-do-Lists-DE) · [Skript-Anbindung](Script-Connection-DE)

Benachrichtigungen bestehen aus einem wiederverwendbaren **Versandziel** und einer **Listenzuordnung**, die festlegt, wann diese Liste dorthin sendet. Ein Ziel kann mehreren Listen dienen. Die Einrichtung erfolgt als Administrator unter **HA List Manager → Benachrichtigungen**.

Normale angemeldete Benutzer können in einer eingerichteten Listenkarte über **Teilen** an zugeordnete, aktivierte manuelle Ziele senden. Die Karte zeigt die Zielnamen; Zieladressen und Versandkonfiguration bleiben verborgen. Ziele anzulegen oder Zuordnungen zu ändern benötigt einen Administrator. Siehe [Berechtigungen](Backend-Settings-DE#berechtigungen).

Zentrale Listenbenachrichtigungen unterstützen aktuell **lokale Einkaufslisten, Bring! und To-do-Listen**. Inventarlisten werden in dieser Zuordnungsseite nicht angeboten. Nutze für Buchungs-, Nachbestell- oder Scanner-Rückmeldungen eine [Skript-Anbindung](Script-Connection-DE) der Inventarliste.

Ab **1.0.0b10** können gespeicherte Einträge aus dem [Alexa-Eingang](Alexa-DE) wie andere Änderungen die eingerichteten Hinzufügen-/Anzahl-Benachrichtigungen der Ziel-Einkaufsliste auslösen. Alexa-Eingang und ausgehender Versand werden getrennt konfiguriert. Der Offline-Test für Alexa ändert die Liste nicht und löst keinen automatischen Versand aus.

## 1. Versandziel anlegen

Wähle unter **Versandziele** den Button **Versandziel anlegen**.

![Vollständiger deutscher Versandzieldialog mit einer persistenten HA-Benachrichtigung, Name, Format, Aktivierung und Aktionen](images/de/notification-destination.png)

*Das Beispiel Haushaltsmeldungen verwendet den HA-Benachrichtigungsbereich. Andere Anbieter zeigen ihre eigenen Zielfelder. Der Screenshot allein versendet keine Nachricht.*

| Feld | Bedeutung |
| --- | --- |
| Name | Lesbarer Zielname, zum Beispiel Haushaltsmeldungen. |
| Versandart | Wähle einen der Anbieter unten. |
| Ziel | Wähle je nach Versandart den eingerichteten Telegram-Chat, eine Notify-/Ntfy-Entität oder einen separaten Notify-Dienst. Der persistente HA-Anbieter benötigt kein Ziel. |
| Beim Antippen öffnen | Optionale URL bzw. Pfadangabe für ein passendes Companion-App-Ziel unter Notify-Entität. Nicht für beliebige Versandziele unterstützt. |
| Titel | Optionaler fester Titel. Ohne ihn nutzt der manuelle Listenversand den Listennamen. |
| Nachrichtenformat | Ein vom Anbieter angebotenes Format; Darstellung und Längenbegrenzung hängen vom Ziel ab. |
| Versandziel aktiviert | Deaktivierte Ziele bleiben gespeichert, werden aber nicht zum Versand verwendet. |

| Anbieter | Formate / Voraussetzung |
| --- | --- |
| Telegram | Text, HTML oder Markdown; wähle den Chat deines eingerichteten Telegram-Bots. |
| Notify-Entität (Geräte, Dienste) | Text; benötigt ein verfügbares Notify-Ziel außerhalb von Telegram. |
| HA-Benachrichtigungsbereich | Text oder Markdown. Die Meldung bleibt bis zum Schließen in HA. |
| Separater Notify-Dienst | Text, Markdown oder HTML; richte den klassischen Dienst zuvor in HA ein und prüfe dessen Formatunterstützung. Telegram, Mobile App, Ntfy und persistente Ziele haben eigene Versandarten. |
| Ntfy | Text oder Markdown; benötigt die Ntfy-Integration und ein Ziel. |

Wähle für eine Bot-Nachricht **Versandart → Telegram** und anschließend **Telegram-Chat**. Eingerichtete Telegram-Chat-Entitäten werden in dieser eigenen Auswahl angeboten, statt in der allgemeinen Notify-Entitäts- oder separaten Notify-Dienst-Auswahl. Telegram verwendet nicht das Companion-App-Feld **Beim Antippen öffnen**.

Neue Versandziele beginnen mit **Text**. Bei Telegram bietet **Nachrichtenformat** zusätzlich **HTML** und **Markdown** an. Das ausgewählte Format wird für dieses Versandziel ausdrücklich gesendet und **überschreibt die Formatvorgabe des Bots**. Es wird nicht aus der Bot-Konfiguration übernommen.

Speichere das Ziel. **Testen** an seiner Zeile sendet eine echte Testnachricht. Das ist kein Probelauf ohne Versand und legt noch keine Listenzuordnung an.

## 2. Einer Liste zuordnen

Öffne **Listen zuordnen**, klappe eine Liste auf und markiere das Ziel. Öffne dessen **Einstellungen**:

| Zuordnungsoption | Bedeutung |
| --- | --- |
| Beim manuellen Senden anbieten | Nimmt das Ziel in die Auswahl beim Teilen der Karte auf. |
| Automatischer Inhalt: Aus | Kein automatischer Versand; manuelles Senden kann trotzdem aktiviert sein. |
| Gesammelte Änderungen | Sendet eine Zusammenfassung gesammelter Änderungen. |
| Ganze Liste | Sendet nach einer passenden Änderung die aktuell offenen Einträge. |
| Änderungen und ganze Liste | Sendet beides. |
| Wartezeit | 0–86.400 Sekunden. Neue Zuordnungen starten bei 15 Sekunden; 0 sendet sofort. |
| Benachrichtigen bei | Hinzufügen, Bearbeiten, Erledigen, Wiederöffnen und Löschen; Einkauf/Bring! bieten außerdem Anzahl erhöhen/verringern. |

Klicke für die Liste auf **Zuordnung speichern**. Die Einstellungen gelten pro Liste **und** Ziel: Dasselbe Handy könnte Änderungen aus Einkauf erhalten, aus Aufgaben dagegen nur manuelle Nachrichten.

**Jetzt senden** sendet mit den gespeicherten Zuordnungen an die aktivierten manuellen Ziele der Liste. Aktiviere für die Karte zusätzlich ihren Teilen-Button; sie bietet dann die zugeordneten manuellen Ziele zur Auswahl an. Ein Ziel in einem ungespeicherten Einstellungsentwurf zu markieren ist nicht dasselbe wie eine gespeicherte Zuordnung.

## 3. Automatischen Versand verstehen

Die Wartezeit beginnt bei weiteren gespeicherten Änderungen erneut. Beispiel: Bei 15 Sekunden Wartezeit wird Milch hinzugefügt und fünf Sekunden später Brot. Daraus entsteht normalerweise 15 Sekunden nach der späteren Änderung eine gemeinsame Nachricht. Dies ist eine Verzögerung zum Sammeln von Änderungen, kein Tageszeitplan und keine Fälligkeitserinnerung.

Der Sammelauftrag behält Anfangs- und Endzustand eines Eintrags. Eine Rückkehr zum Anfangszustand kann dessen ausstehende Änderung entfernen. Sobald eine ausgewählte Änderungsart den Eintrag in den Auftrag aufgenommen hat, können spätere Änderungen dieses Eintrags seinen Endzustand aktualisieren, auch wenn diese späteren Änderungsarten nicht einzeln ausgewählt sind.

Wartende automatische Aufträge werden in der Datenbank gespeichert und beim Integrationsstart wieder eingeplant. Ein fehlgeschlagener automatischer Versand wird protokolliert und nach fünf Minuten erneut versucht. Das unterscheidet sich vom Skriptaufruf ohne dauerhafte Wiederholungswarteschlange. Die Zustellung hängt weiterhin von HA und dem externen Anbieter ab; es gibt keine Garantie für exakt einmalige externe Zustellung.

Nachrichten mit der ganzen Liste enthalten **nur offene Einträge**, nach Kategorie gruppiert. Sie sind unabhängig von der aktuellen Suche oder dem Filter einer Karte. Beim Einkauf enthalten sie Anzahl und Angebotsbedingung, bei Aufgaben Beschreibung, Termin und Intervall. PDF-Exporte haben eigene Inhaltsregeln und enthalten auch erledigte Einträge.

Automatische Benachrichtigungen reagieren auf **gespeicherte Eintragsänderungen**, nicht allein auf das Erreichen eines Fälligkeitszeitpunkts. Nutze für eine zeitgesteuerte Erinnerung eine eigene HA-Automation bzw. ein Skript; Warnfarben in der Karte planen keine Nachricht.

## 4. Kleines Einrichtungsbeispiel

1. Lege ein aktiviertes persistentes HA-Ziel namens Haushaltsmeldungen an.
2. Ordne es Einkauf zu und aktiviere manuelles Senden.
3. Wähle als automatischen Inhalt Gesammelte Änderungen, 15 Sekunden Wartezeit sowie Hinzugefügt und Anzahl erhöht. Speichere die Zuordnung.
4. Wenn du echte Zustellung testen möchtest, füge Milch hinzu und erhöhe ihre Anzahl. Warte auf die Nachricht und prüfe den Inhalt.
5. Nutze Teilen für einen bewussten manuellen Listenversand oder schalte den automatischen Inhalt aus, während manuelles Senden aktiviert bleibt.

Die Aktionen dieses Tests ändern weiterhin die echte Liste. Das optionale [Skript-Testbeispiel](Script-Connection-DE#3-benachrichtigungsbeispiel-ausprobieren) ist eine andere Funktion. Dieses Skript anzulegen konfiguriert keine Versandziele.

## Probleme prüfen

| Symptom | Prüfen |
| --- | --- |
| Teilen-Button fehlt | Kartenoption aktiv, Ziel aktiviert und gespeicherte manuelle Zuordnung vorhanden? |
| Test funktioniert, Änderungen melden sich nicht | Der Test prüft nur das Ziel. Listenzuordnung, Automatikmodus, Ereignisse und Wartezeit kontrollieren. |
| HTML erscheint als nicht unterstützter Inhalt | Ein tatsächlich vom Notify-Dienst unterstütztes Format wählen. |
| Link beim Antippen funktioniert nicht | Er benötigt den passenden Companion-App-Dienst; allgemeine Notify-Ziele unterstützen diese Option nicht. |
| Keine Meldung genau bei Fälligkeit | Automatischer Listenversand reagiert auf gespeicherte Änderungen, nicht auf einen Uhrzeit-Trigger. |

**Weiter:** [Skript-Anbindung](Script-Connection-DE) · [Backend-Einstellungen](Backend-Settings-DE) · [To-do-Listen](To-do-Lists-DE).
