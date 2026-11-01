# HA List Manager

[English](Home) · **Deutsch**

Einkaufslisten, Haushaltsinventar und Aufgabenlisten direkt in Home Assistant.

HA List Manager verbindet eine gemeinsame Produktdatenbank, eine Verwaltung und Dashboard-Karten. Halte fest, was du einkaufen möchtest, was noch vorrätig ist und welche Aufgaben anstehen. Für jeden Bereich gibt es einen eigenen Ablauf.

> **Entwicklungsvorschau:** Dieses Wiki beschreibt den aktuellen Entwicklungsstand. Das Code-Repository ist absichtlich noch leer; ein öffentliches Installationspaket gibt es noch nicht. Screenshots und Anleitungen können sich bis zur Veröffentlichung ändern.

## Eine Verwaltung, drei Abläufe

![Vollständige Inventar-, Einkaufslisten- und To-do-Karte mit neutralen deutschen Beispieldaten](images/de/home-cards.png)

*Vorrat enthält die Bestände, Einkauf die gewünschten Einkäufe und Aufgaben die anstehenden Tätigkeiten. Die Beispiele verwenden Milch, Brot und Kühlschrank reinigen.*

- **Einkaufsliste:** Produkte oder freie Artikel hinzufügen, Kategorien und Labels auswählen, Mengen ändern und Einkäufe als erledigt markieren. Häufig benötigte Artikel kannst du in die Produktdatenbank übernehmen.
- **Inventar:** Bestand und Mindestbestand verwalten, einlagern und entnehmen, Fehlbuchungen rückgängig machen, austauschbare Produkte gruppieren und bei Bedarf Nachbestellungen an eine Einkaufsliste übertragen.
- **To-do:** Aufgaben, Kategorien, Labels, Termine und Wiederholungsintervalle verwalten. Aufgaben benötigen weder einen Produkteintrag noch einen Barcode.

Die Verwaltung enthält außerdem Scannerkonfiguration, listenbezogene Skript-Anbindungen, Benachrichtigungen und Datensicherungen. Bring! lässt sich als externe Einkaufsliste anbinden.

**Ebenfalls in Entwicklung:** Ein Langzeitarchiv für HA-Entitäten mit eigener Verlaufskarte, unabhängig von den drei Listenbereichen. Die Anleitungen zu [Entity-Verlauf](Entity-History) und [Verlaufskarte](Entity-History-Card) beschreiben den aktuellen Stand und seine Grenzen auf Englisch.

## Wer darf was bedienen?

**Normale angemeldete Home-Assistant-Benutzer können alle drei Listenkarten bedienen**, einschließlich der alltäglichen Aktionen und Live-Aktualisierungen.

**Die gesamte Backend-Verwaltung ist ausschließlich für Administratoren zugänglich.** Admins legen Listen an, konfigurieren gemeinsame Definitionen, Scanner und Versandziele, ordnen Skripte zu und verwalten Datensicherungen. Die [Berechtigungsübersicht](Backend-Settings#permissions) enthält die Einzelheiten auf Englisch.

Karten und Verwaltung verwenden dieselben Backend-Daten. Eine zweite Karte für Einkauf erstellt keine zweite Einkaufsliste. Milch als gekauft zu markieren bucht sie nicht automatisch in Vorrat ein. Das Löschen eines Einkaufsartikels entfernt auch nicht seinen Produkteintrag.

## Hier starten

| Seite | Inhalt |
| --- | --- |
| [Schnellstart](Quick-Start-DE) | Erste Listen anlegen, ein Inventarprodukt hinzufügen und Dashboard-Karten verbinden. |
| [Grundlagen](Concepts) | Zusammenspiel von Produkten, Listen, Kategorien, Labels und dynamischen Kategorien. |
| [Produkte](Products) | Produkte anlegen oder wiederverwenden, EAN-Abfragen und Trennung von Produktdaten und Bestand. |
| [Einkaufslisten](Shopping-Lists) | Backend-Optionen, Einkäufe, Produktübernahme, Bring!, Teilen und PDF-Export. |
| [Inventar](Inventory) | Bestände buchen, Fehler rückgängig machen, Varianten gruppieren und Nachbestellungen konfigurieren. |
| [To-do-Listen](To-do-Lists) | Aufgaben, Termine, Wiederholungen, Filter, Vorlagen und Backend-Optionen. |
| [Skript-Anbindung](Script-Connection) | Ereignisse auswählen und Listendaten für Benachrichtigungen oder Sprachausgaben nutzen. |
| [Scanner](Scanners) | Gerätezuordnung, QR-Moduswechsel, wartende Scans und Simulation. |
| [Benachrichtigungen](Notifications) | Versandziele, manuelles Teilen, gesammelte Änderungen und Ausgabeformate. |
| [Chips, Gerichte und Rezepte](Chips-Dishes-and-Recipes) | Schnelleingaben, Aufgabenvorlagen, Zutatenlisten und Tandoor-Rezepte. |
| [Backend-Einstellungen](Backend-Settings) | Verwaltungsbereiche, Berechtigungen, zentrale Einstellungen, Favoriten und Statistiken. |
| [Entity-Verlauf – Vorschau](Entity-History) | HA-Entitäten aufzeichnen, Altdaten importieren und Messungen bearbeiten, ausblenden oder löschen. |
| [Verlaufskarte – Vorschau](Entity-History-Card) | Bis zu fünf Entitäten, Punktverbindungen, Referenzlinien, Filter und Legende konfigurieren. |
| [Datensicherung](Backup-and-Restore) | Sicherungen erstellen, hochladen und herunterladen; Wiederherstellung und HA-Backups verstehen. |
| [Kategorien](Categories) | Geltungsbereiche, Priorität und dauerhaftes Speichern dynamischer Kategorien. |
| [Labels](Labels) | Zusätzliche Eigenschaften mit Geltungsbereich, Symbol und Farbe. |
| [Durchgängiges Beispiel](Categories-and-Labels-Example) | Milch von den Produktvorgaben über Inventar und Einkauf bis zur dynamischen Kategorie begleiten. |

## Sprachen im Wiki

**Startseite** und **Schnellstart** gibt es auf Deutsch und Englisch, jeweils mit Screenshots aus der passenden Oberflächensprache. Die Sprachlinks oben führen zum gleichen Thema in der anderen Sprache.

Die weiteren Anleitungen sind derzeit auf Englisch; einige enthalten noch deutsche Screenshots. Sie werden gesondert übersetzt. Listen- und Produktnamen sind Beispieldaten und keine automatisch übersetzten Oberflächentexte.

**Weiter:** [Zum Schnellstart](Quick-Start-DE) oder zu den [Grundlagen auf Englisch](Concepts).
