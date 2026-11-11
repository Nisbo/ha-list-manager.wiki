# HA List Manager

[English](Home) · **Deutsch**

Einkaufslisten, Haushaltsinventar und Aufgabenlisten direkt in Home Assistant.

HA List Manager verbindet eine gemeinsame Produktdatenbank, eine Verwaltung und Dashboard-Karten. Halte fest, was du einkaufen möchtest, was noch vorrätig ist und welche Aufgaben anstehen. Für jeden Bereich gibt es einen eigenen Ablauf.

> **Beta:** HA List Manager steht vor der stabilen Version 1.0.0 zum Testen bereit. Folge der [HACS-Installationsanleitung](https://github.com/Nisbo/ha-list-manager#install-with-hacs). Eine bestimmte Beta wählst du über die Versionsauswahl in HACS. Sichere Home Assistant und wichtige Daten vor dem Test. Mit einer Versionsnummer gekennzeichnete Funktionen gelten ab dieser Version; Screenshots und Anleitungen können sich während der Beta ändern.

## Eine Verwaltung, drei Abläufe

![Vollständige Inventar-, Einkaufslisten- und To-do-Karte mit neutralen deutschen Beispieldaten](images/de/home-cards.png)

*Vorrat enthält die Bestände, Einkauf die gewünschten Einkäufe und Aufgaben die anstehenden Tätigkeiten. Die Beispiele verwenden Milch, Brot und Kühlschrank reinigen.*

- **Einkaufsliste:** Produkte oder freie Artikel hinzufügen, Kategorien und Labels auswählen, Mengen ändern und Einkäufe als erledigt markieren. Häufig benötigte Artikel kannst du in die Produktdatenbank übernehmen.
- **Inventar:** Bestand und Mindestbestand verwalten, einlagern und entnehmen, Fehlbuchungen rückgängig machen, austauschbare Produkte gruppieren und bei Bedarf Nachbestellungen an eine Einkaufsliste übertragen.
- **To-do:** Aufgaben, Kategorien, Labels, Termine und Wiederholungsintervalle verwalten. Aufgaben benötigen weder einen Produkteintrag noch einen Barcode.

Die Verwaltung enthält außerdem Scannerkonfiguration, listenbezogene Skript-Anbindungen, Benachrichtigungen und Datensicherungen. Bring! lässt sich als externe Einkaufsliste anbinden.

**Alexa-Listen (erweitert in 1.0.0b12):** **Alexa als Eingang – empfohlen** übernimmt neue Quellen und löscht sie nach Erfolg. **Verknüpfte Artikel abgleichen** synchronisiert Status/Löschung und optional Mengen; **Abgleich mit neuen lokalen Artikeln** sendet zusätzlich künftige neue lokale Artikel an Alexa. Aliasse ordnen mehrere vollständige Ausdrücke einem Produkt oder Ersatznamen zu. Status, Erkennungsregeln und lesender Test haben eigene Tabs. Siehe [Alexa](Alexa-DE) und die [Flowdiagramme](Alexa-Flow-DE).

**Freie Artikelnamen (ab 1.0.0b11):** Eine optionale Backend-Listeneinstellung schreibt den ersten Buchstaben beim Anlegen oder Bearbeiten freier Einkaufs-/Aufgabennamen groß. Sie ist standardmäßig aus. Das Aktivieren benennt vorhandene Einträge nicht rückwirkend um und ändert keine verknüpften Produktnamen. Siehe [Listenoptionen](Shopping-Lists-DE#freie-namen-großschreiben).

**Label-Gruppierung (ab 1.0.0b4):** Jede Listenkarte kann optional zwischen Kategorie- und Label-Abschnitten wechseln. Ein Eintrag erscheint unter mehreren Labels, während Menge, Erledigt-Status und Bearbeitungen gemeinsam bleiben. Siehe [Label-Anleitung](Labels-DE#nach-labels-gruppieren) und [durchgängiges Beispiel](Categories-and-Labels-Example-DE).

**Kategorie-/Labelauswahl und Meldungen (ab 1.0.0b7):** Öffne direkt im Feld die Ausklappliste oder ein durchsuchbares Chip-Popup. Wähle eine Kategorie oder mehrere Labels und speichere anschließend das Formular. Kartenmeldungen lassen sich über ihr X schließen. Siehe [Kategorien](Categories-DE#eine-kategorie-beim-eintrag-auswählen), [Labels](Labels-DE#labels-zuweisen) und [Meldungen](Concepts-DE#eine-meldung-schließen).

**Entity-Verlauf:** Ein Langzeitarchiv für HA-Entitäten mit eigener Verlaufskarte, unabhängig von den drei Listenbereichen. Die Anleitungen zu [Entity-Verlauf](Entity-History-DE) und [Verlaufskarte](Entity-History-Card-DE) beschreiben die Funktionen und ihre Grenzen.

## Wer darf was bedienen?

**Normale angemeldete Home-Assistant-Benutzer können alle drei Listenkarten bedienen**, einschließlich der alltäglichen Aktionen und Live-Aktualisierungen.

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
| [Skript-Anbindung](Script-Connection-DE) | Ereignisse auswählen und Listendaten für Benachrichtigungen oder Sprachausgaben nutzen. |
| [Scanner](Scanners-DE) | Gerätezuordnung, QR-Moduswechsel, wartende Scans und Simulation. |
| [Benachrichtigungen](Notifications-DE) | Versandziele, manuelles Teilen, gesammelte Änderungen und Ausgabeformate. |
| [Chips, Gerichte und Rezepte](Chips-Dishes-and-Recipes-DE) | Schnelleingaben, Aufgabenvorlagen, Zutatenlisten und Tandoor-Rezepte. |
| [Backend-Einstellungen](Backend-Settings-DE) | Verwaltungsbereiche, Berechtigungen, zentrale Einstellungen, Favoriten und Statistiken. |
| [Entity-Verlauf](Entity-History-DE) | HA-Entitäten aufzeichnen, Altdaten importieren und Messungen bearbeiten, ausblenden oder löschen. |
| [Verlaufskarte](Entity-History-Card-DE) | Bis zu fünf Entitäten, Punktverbindungen, Referenzlinien, Filter und Legende konfigurieren. |
| [Datensicherung](Backup-and-Restore-DE) | Sicherungen erstellen, hochladen und herunterladen; Wiederherstellung und HA-Backups verstehen. |
| [Datenübernahme aus der alten Karte](Data-Import-DE) | Einkauf, To-do oder Inventar in neue Listen kopieren, optional EAN-Produkte beim Inventar übernehmen und Kategorien, Chips und Importhinweise prüfen. |
| [Kategorien](Categories-DE) | Geltungsbereiche, Priorität und dauerhaftes Speichern dynamischer Kategorien. |
| [Labels](Labels-DE) | Zusätzliche Eigenschaften mit Geltungsbereich, Symbol und Farbe. |
| [Durchgängiges Beispiel](Categories-and-Labels-Example-DE) | Milch von den Produktvorgaben über Inventar und Einkauf bis zur dynamischen Kategorie begleiten. |

## Sprachen im Wiki

Alle Anleitungen gibt es auf **Deutsch und Englisch**, jeweils mit Screenshots aus der passenden Oberflächensprache. Die Sprachlinks oben führen zum gleichen Thema in der anderen Sprache. Listen- und Produktnamen sind neutrale Beispieldaten und werden nicht automatisch übersetzt.

**Weiter:** [Zum Schnellstart](Quick-Start-DE) oder zu den [Grundlagen](Concepts-DE).
