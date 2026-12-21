# HA List Manager

[English](Home) · **Deutsch**

Einkaufslisten, Haushaltsinventar, Aufgabenlisten und Linklisten direkt in Home Assistant.

HA List Manager verbindet eine gemeinsame Produktdatenbank, eine Verwaltung und Dashboard-Karten. Halte fest, was du einkaufen möchtest, was noch vorrätig ist und welche Aufgaben anstehen. Für jeden Bereich gibt es einen eigenen Ablauf.

Dieses Wiki beschreibt **HA List Manager 1.1.0** und kennzeichnet Funktionen, die eine **1.2.0-Beta** voraussetzen. Folge der [Marketplace-Installationsanleitung](https://github.com/Nisbo/ha-list-manager/blob/main/README_DE.md#installation) und danach dem [Schnellstart](Quick-Start-DE).

## Listen im Überblick

![Vollständige Inventar-, Einkaufslisten- und To-do-Karte mit neutralen deutschen Beispieldaten](images/de/home-cards.png)

*Vorrat enthält die Bestände, Einkauf die gewünschten Einkäufe und Aufgaben die anstehenden Tätigkeiten. Die Beispiele verwenden Milch, Brot und Kühlschrank reinigen.*

- **Einkaufsliste:** Produkte oder freie Artikel hinzufügen, Kategorien und Labels auswählen, Mengen ändern und Einkäufe als erledigt markieren. Häufig benötigte Artikel kannst du in die Produktdatenbank übernehmen.
- **Inventar:** Bestand und Mindestbestand verwalten, einlagern und entnehmen, Fehlbuchungen rückgängig machen, austauschbare Produkte gruppieren und bei Bedarf Nachbestellungen an eine Einkaufsliste übertragen.
- **To-do:** Aufgaben, Kategorien, Labels, Termine und Wiederholungsintervalle verwalten. Aufgaben benötigen weder einen Produkteintrag noch einen Barcode.

- **Linklisten (1.2.0b3):** Webseiten und Home-Assistant-Ziele in einer Dashboard-Karte oder in der HA-Seitenleiste sammeln. Siehe [Linklisten](Link-Lists-DE).

Die Verwaltung enthält außerdem Scannerkonfiguration, listenbezogene Skript-Anbindungen, Benachrichtigungen und Datensicherungen. Bring! lässt sich als externe Einkaufsliste anbinden.

**Alexa-Listen:** **Alexa als Eingang – empfohlen** übernimmt neue Quellen und löscht sie nach Erfolg. **Verknüpfte Artikel abgleichen** synchronisiert Status/Löschung und optional Mengen; **Abgleich mit neuen lokalen Artikeln** sendet zusätzlich künftige neue lokale Artikel an Alexa. Aliasse ordnen mehrere vollständige Ausdrücke einem Produkt oder Ersatznamen zu. Status, Erkennungsregeln und lesender Test haben eigene Tabs. Siehe [Alexa](Alexa-DE) und die [Flowdiagramme](Alexa-Flow-DE).

**Freie Artikelnamen:** Eine optionale Backend-Listeneinstellung schreibt den ersten Buchstaben beim Anlegen oder Bearbeiten freier Einkaufs-/Aufgabennamen groß. Sie ist standardmäßig aus. Das Aktivieren benennt vorhandene Einträge nicht rückwirkend um und ändert keine verknüpften Produktnamen. Siehe [Listenoptionen](Shopping-Lists-DE#freie-namen-großschreiben).

**Label-Gruppierung:** Jede Listenkarte kann optional zwischen Kategorie- und Label-Abschnitten wechseln. Ein Eintrag erscheint unter mehreren Labels, während Menge, Erledigt-Status und Bearbeitungen gemeinsam bleiben. Siehe [Label-Anleitung](Labels-DE#nach-labels-gruppieren) und [durchgängiges Beispiel](Categories-and-Labels-Example-DE).

**Kategorie-/Labelauswahl und Meldungen:** Öffne direkt im Feld die Ausklappliste oder ein durchsuchbares Chip-Popup. Wähle eine Kategorie oder mehrere Labels und speichere anschließend das Formular. Kartenmeldungen lassen sich über ihr X schließen. Siehe [Kategorien](Categories-DE#eine-kategorie-beim-eintrag-auswählen), [Labels](Labels-DE#labels-zuweisen) und [Meldungen](Concepts-DE#eine-meldung-schließen).

**Entity-Verlauf:** Ein Langzeitarchiv für HA-Entitäten mit eigener Verlaufskarte, unabhängig von den Listenbereichen. Die Anleitungen zu [Entity-Verlauf](Entity-History-DE) und [Verlaufskarte](Entity-History-Card-DE) beschreiben die Funktionen und ihre Grenzen.

## Wer darf was bedienen?

**Normale angemeldete Home-Assistant-Benutzer können die Listenkarten bedienen**, einschließlich der alltäglichen Aktionen und Live-Aktualisierungen.

**Die gesamte Backend-Verwaltung ist ausschließlich für Administratoren zugänglich.** Admins legen Listen an, konfigurieren gemeinsame Definitionen, Scanner und Versandziele, ordnen Skripte zu und verwalten Datensicherungen. Die [Berechtigungsübersicht](Backend-Settings-DE) enthält die Einzelheiten.

Karten und Verwaltung verwenden dieselben Backend-Daten. Eine zweite Karte für Einkauf erstellt keine zweite Einkaufsliste. Milch als gekauft zu markieren bucht sie nicht automatisch in Vorrat ein. Das Löschen eines Einkaufsartikels entfernt auch nicht seinen Produkteintrag.

## Hier starten

| Seite | Inhalt |
| --- | --- |
| [Schnellstart](Quick-Start-DE) | Erste Listen anlegen, ein Inventarprodukt hinzufügen und Dashboard-Karten verbinden. |
| [Grundlagen](Concepts-DE) | Zusammenspiel von Produkten, Listen, Kategorien, Labels und dynamischen Kategorien. |
| [Produkte](Products-DE) | Produkte anlegen oder wiederverwenden, EAN-Abfragen und Trennung von Produktdaten und Bestand. |
| [Einkaufslisten](Shopping-Lists-DE) | Backend-Optionen, Einkäufe, Produktübernahme, Bring!, Teilen und PDF-Export. |
| [Alexa-Einkaufseingang](Alexa-DE) | Drei Modi, Aliasse, Anzahl/Einheiten, optionale Produkte, Status/Prüfung und lesender Test; [Flowdiagramme](Alexa-Flow-DE). |
| [Inventar](Inventory-DE) | Bestände buchen, Fehler rückgängig machen, Varianten gruppieren und Nachbestellungen konfigurieren. |
| [To-do-Listen](To-do-Lists-DE) | Aufgaben, Termine, Wiederholungen, Filter, Vorlagen und Backend-Optionen. |
| [Linklisten](Link-Lists-DE) | Webseiten und HA-Ziele speichern, Suchlinks anlegen sowie Seitenleiste und manuelle Prüfungen einstellen. |
| [Skript-Anbindung](Script-Connection-DE) | Ereignisse auswählen und Listendaten für Benachrichtigungen oder Sprachausgaben nutzen. |
| [Scanner](Scanners-DE) | Gerätezuordnung, QR-Moduswechsel, wartende Scans und Simulation. |
| [Benachrichtigungen](Notifications-DE) | Versandziele, manuelles Teilen, gesammelte Änderungen und Ausgabeformate. |
| [Chips, Gerichte und Rezepte](Chips-Dishes-and-Recipes-DE) | Schnelleingaben, Aufgabenvorlagen, Zutatenlisten und Tandoor-Rezepte. |
| [Backend-Einstellungen](Backend-Settings-DE) | Verwaltungsbereiche, Berechtigungen, zentrale Einstellungen, Favoriten und Statistiken. |
| [Entity-Verlauf](Entity-History-DE) | HA-Entitäten aufzeichnen, Altdaten importieren und Messungen bearbeiten, ausblenden oder löschen. |
| [Verlaufskarte](Entity-History-Card-DE) | Bis zu fünf Entitäten, Punktverbindungen, Referenzlinien, Filter und Legende konfigurieren. |
| [Watchlist](Watchlist-DE) | Filme und Serien verwalten, Streaming-Angebote finden und TV-Skripte ausführen. |
| [TV-Programm](TV-Guide-DE) | XMLTV-Quellen, Senderreihenfolge, Suche, Favoriten, TV-Ziele und Senderzuordnungen. |
| [TV-Fernbedienung](TV-Remote-DE) | Sender im Dashboard umschalten, Geräte ein- und ausschalten und Zusatzbuttons nutzen. |
| [Datensicherung](Backup-and-Restore-DE) | Sicherungen erstellen, hochladen und herunterladen; Wiederherstellung und HA-Backups verstehen. |
| [Datenübernahme aus der alten Karte](Data-Import-DE) | Einkauf, To-do oder Inventar in neue Listen kopieren, optional EAN-Produkte beim Inventar übernehmen und Kategorien, Chips und Importhinweise prüfen. |
| [Kategorien](Categories-DE) | Geltungsbereiche, Priorität und dauerhaftes Speichern dynamischer Kategorien. |
| [Labels](Labels-DE) | Zusätzliche Eigenschaften mit Geltungsbereich, Symbol und Farbe. |
| [Durchgängiges Beispiel](Categories-and-Labels-Example-DE) | Milch von den Produktvorgaben über Inventar und Einkauf bis zur dynamischen Kategorie begleiten. |

## Sprachen im Wiki

Alle Anleitungen gibt es auf **Deutsch und Englisch**. Die Sprachlinks oben führen zum gleichen Thema in der anderen Sprache. Screenshots sind lokalisiert, wenn beide Sprachversionen verfügbar sind.

**Weiter:** [Zum Schnellstart](Quick-Start-DE) oder zu den [Grundlagen](Concepts-DE).
