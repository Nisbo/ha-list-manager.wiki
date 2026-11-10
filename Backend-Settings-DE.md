# Backend-Einstellungen und Navigation

[English](Backend-Settings) · **Deutsch**

[Startseite](Home-DE) · [Schnellstart](Quick-Start-DE) · [Produkte](Products-DE) · [Scanner](Scanners-DE)

Die Verwaltung pflegt gemeinsame Daten. Die Dashboard-Karteneditoren steuern Darstellung und Bedienoptionen der jeweiligen Karte. Einen Kartentitel zu ändern oder Labels auszublenden ist etwas anderes, als die gemeinsame Liste oder ihre verfügbaren Definitionen zu ändern.

## Berechtigungen

Normale angemeldete Home-Assistant-Benutzer können die drei Listenkarten verwenden. **Jeder Bereich der HA-List-Manager-Verwaltung benötigt Administratorrechte**, auch reine Verwaltungsübersichten. Das Backend prüft Verwaltungsaufrufe ebenfalls; der Schutz besteht nicht nur aus ausgeblendeten Menüpunkten.

| Aktion | Normaler angemeldeter Benutzer | Administrator |
| --- | --- | --- |
| Einkaufslisten- und To-do-Karte bedienen: Einträge hinzufügen, bearbeiten, erledigen, wieder öffnen und entfernen | Ja | Ja |
| Inventarkarte bedienen: Produkte hinzufügen, Bestand buchen/korrigieren, rückgängig machen, Gruppen verwalten, Fehlbestand übertragen und Nachbestellsperren zurücksetzen | Ja | Ja |
| Ein Produkt über die Einkaufslisten- oder Inventarkarte speichern bzw. bearbeiten | Ja; das ändert den gemeinsamen Produkteintrag | Ja |
| Verfügbare Kategorien und Labels auswählen oder eine dynamische Kategorie in einer Liste eingeben | Ja | Ja |
| Eingerichtete Chips, Aufgabenvorlagen, Gerichte und Rezepte verwenden; Schnelleingabe/Vorlage für die aktuelle Liste speichern | Ja | Ja |
| Gespeicherten Einkaufs-/Inventarartikel per Artikelaktionen zu einer anderen lokalen Einkaufsliste hinzufügen | Ja; Quelleintrag und Bestand bleiben unverändert | Ja |
| Genaue Kategorie-Namensregel per Artikelaktionen erstellen | Nein | Ja; nur gespeicherte Kategorien, Regel gehört zur aktuellen Liste |
| Eine Vorlage für alle To-do-Listen speichern oder gemeinsame Schnelleingabe-Definitionen verwalten | Nein | Ja |
| Eine Liste manuell an ihre zugeordneten, aktivierten Versandziele senden | Ja; die Auswahl zeigt Namen, aber keine Zieladressen oder Konfiguration | Ja |
| Eine Inventarkarte als Scannerziel aktivieren, ihren Modus wechseln und dort angebotene Scans bearbeiten oder wartende Scans nach Bestätigung verwerfen | Ja | Ja |
| Verwaltung öffnen; Listen anlegen, konfigurieren oder löschen; gespeicherte Kategorie-/Labeldefinitionen verwalten | Nein | Ja |
| Scanner, Listenstandard für Nachbestellungen, Skripte, Versandziele/-zuordnungen und zentrale Einstellungen konfigurieren | Nein | Ja |
| Alexa-Eingang konfigurieren, vorhandene Alexa-Einträge prüfen, Regeln nachschlagen oder Offline-Test verwenden | Nein | Ja |
| Datenbanksicherungen anzeigen/verwalten, Daten wiederherstellen oder aus der ursprünglichen Karte übernehmen | Nein | Ja |

Ein Administrator richtet die gemeinsame Umgebung ein. Andere Benutzer können danach in den Karten arbeiten, ohne die Verwaltung zu öffnen. Änderungen erscheinen per Live-Aktualisierung in weiteren geöffneten Karten. Für das Bearbeiten des Dashboards oder seiner Kartenkonfiguration gelten weiterhin die Dashboard-Berechtigungen von Home Assistant.

Diese Übersicht bezieht sich auf die **drei Listenkarten**. Der separate Entity-Verlauf folgt seinen [eigenen Zugriffsregeln](Entity-History-DE).

## Verwaltungsbereiche finden

| Bereich | Zweck und Anleitung |
| --- | --- |
| Übersicht | Gespeicherte Navigationsfavoriten deines HA-Benutzers. |
| Listen | Listen konfigurieren, verfügbare Inhalte und Einträge verwalten, Skripte zuordnen. [Einkauf](Shopping-Lists-DE), [To-do](To-do-Lists-DE), [Inventar](Inventory-DE). |
| Produkte | Gemeinsame Produktidentität, EAN, Name, Packungsmenge, Kategorien und Labels. [Produkte](Products-DE). |
| Kategorien | Definitionen, dynamische Namen, automatische Namensregeln, feste Produktzuordnungen und Reihenfolge. [Kategorien](Categories-DE). |
| Labels | Zusätzliche gespeicherte Eigenschaften mit Geltungsbereich, Farbe und Symbol. [Labels](Labels-DE). |
| Chips & Vorlagen | Produkt-/Freitext-Schnelleingaben und getrennte Aufgabenvorlagen. [Chips, Gerichte und Rezepte](Chips-Dishes-and-Recipes-DE). |
| Gerichte | Zentrale Zutatenlisten für lokale Einkaufslisten. [Chips, Gerichte und Rezepte](Chips-Dishes-and-Recipes-DE). |
| Inventar | Produktzuordnungen, Bestand, Gruppen mit getrennter Mitgliederübersicht/-suche und Nachbestellung. [Inventar](Inventory-DE). |
| Entity-Inventar | HA-Entitäten hinzufügen/verwalten, Altdaten auffüllen und Messwerte bearbeiten, ausblenden oder löschen. [Entity-Verlauf](Entity-History-DE) und eigene [Verlaufskarte](Entity-History-Card-DE). |
| Scanner | Geräte, wartende Vorgänge, Verlauf und Simulation. [Scanner](Scanners-DE). |
| Benachrichtigungen | Versandziele und listenbezogener manueller/automatischer Versand. [Benachrichtigungen](Notifications-DE). |
| Alexa | Empfohlenes One Way oder experimentelle Kopplung mit einer festen lokalen Einkaufsliste, optionale Anzahl-/Einheitenerkennung, Produktabgleich und lesender Test. [Alexa-Einkaufseingang](Alexa-DE). |
| Einstellungen | Vorgaben für neue Produktnamen, Scanner-Standardziel und zentrale Tandoor-Verbindung; siehe unten. |
| Datensicherung | Tab Sicherungen: Archiv, Downloads und bestätigte Wiederherstellung. Tab Alte Karte importieren: Einkauf, To-do oder Inventar in neue Listen kopieren, beim Inventar optional mit EAN-Produkten. [Datensicherung](Backup-and-Restore-DE) · [Datenübernahme](Data-Import-DE). |
| Statistiken | Aktuelle Datenbankanzahlen; siehe unten. |

## Kategorie- und Labelfelder

Ab **1.0.0b7** enthalten die entsprechenden Kategorie- und Labelsuchfelder zwei Buttons: Das **Tipp-/Handsymbol** öffnet die normale Ausklappliste, das **Rastersymbol** ein durchsuchbares Chip-Popup. Sie stehen in den jeweiligen Formularen für Produkte, Listeneinträge, Inventareinträge, Gruppen und Aufgabenvorlagen zur Verfügung.

Eine Kategorie ist eine Einzelauswahl. Label-Chips unterstützen Mehrfachauswahl mit anschließendem **Auswahl übernehmen**. **Abbrechen** behält die vorherige Auswahl im Formular; das übergeordnete Formular muss weiterhin **gespeichert** werden. Die Felder behalten ihre jeweiligen Bereiche und Auswahlmöglichkeiten: Das globale Kategoriefeld eines Produkts bietet globale Kategorien an; beim Inventareintrag kann **Produktvorgabe verwenden** angeboten werden. Diese Bedienhilfen ändern weder Berechtigungen noch legen sie Kategorie-/Labeldefinitionen an.

![Vollständiger Produkteditor mit Kategoriezuordnung und Labelsuche sowie beiden Feldbuttons](images/de/backend-product-editor-b7.jpg)

Die Popup-Beispiele, Priorität und Regeln für dynamische Kategorien erklären [Kategorien](Categories-DE#eine-kategorie-beim-eintrag-auswählen) und [Labels](Labels-DE#labels-zuweisen).

## Zentrale Einstellungen

Öffne Einstellungen, prüfe die Bereiche und klicke unten auf **Einstellungen speichern**. Ein Feld auszufüllen oder eine Verbindung zu testen speichert die Einstellungen noch nicht.

![Vollständige deutsche Einstellungen mit Produktnamenvorgaben, Scanner-Standardziel, Tandoor-Verbindung und Speichern](images/de/backend-settings.png)

*Die Rezeptadresse ist ein nicht gespeichertes Dokumentationsbeispiel und kein nutzbarer Dienst. Ein bereits gespeicherter API-Token wird nicht im Klartext angezeigt. Für diese Aufnahme wurden keine Einstellungen gespeichert.*

### Vorgaben für Produktnamen

| Option | Verhalten |
| --- | --- |
| Marke anhängen | Wählt beim Namen eines neuen Open-Food-Facts-Produkts das Anhängen des separaten Markenfelds vor, sofern die Marke nicht schon im Namen vorkommt. |
| Packungsmenge anhängen | Wählt das Anhängen der Packungsgröße vor, zum Beispiel 1,25 l. |

Dies sind Vorgaben für neue Abfrageergebnisse und keine Sammelumbenennung vorhandener Produkte. Die Buttons Marke/Menge im Produktdialog können die individuelle Auswahl ändern. Die separaten Anzeigeoptionen einer Karte steuern deren Darstellung; sie entfernen keine Wörter aus einem bereits gespeicherten Produktnamen.

### Scanner-Standardziel

Wähle **Standard-Inventarliste** und **Standardaktion**. Dieser Rückfall gilt, wenn kein gemeinsames aktives Inventarziel ausgewählt ist. Fest zugeordnete Geräte ignorieren ihn. Siehe [Scannerzuordnung](Scanners-DE).

Das Deaktivieren eines Kartenziels deaktiviert weder dieses Standardziel noch den physischen Scanner. Prüfe vor einem Scan dessen Zuordnung.

### Tandoor-Verbindung

Gib deine Tandoor-Adresse und den API-Token ein. Ein leeres Tokenfeld behält einen bereits gespeicherten Token bei; es löscht ihn nicht. **Verbindung testen** kontaktiert den Rezeptserver mit den eingegebenen/gespeicherten Zugangsdaten, ersetzt aber nicht Einstellungen speichern.

Aktiviere Tandoor nach dem Speichern getrennt für jede gewünschte **lokale Einkaufsliste**. Deren Optionen steuern Trefferlimit, anfängliche Zutatensuche und zunächst nicht ausgewählte kleine/eigene Einheiten. Rezepte wählst du in der Karte aus. Siehe [Tandoor-Rezepte](Chips-Dishes-and-Recipes-DE).

Die zentrale Tandoor-Adresse samt Token und das Scanner-Standardziel sind Integrationsoptionen in Home Assistant. Sichere diese mit einer HA-Konfigurationssicherung. Die separate [Datenbanksicherung](Backup-and-Restore-DE) erfasst die Integrationsdatenbank, nicht die gesamte HA-Konfiguration.

## Freie Namen pro Liste formatieren

Ab **1.0.0b11** bietet **Listen → Liste anlegen / Liste bearbeiten** für Einkaufs-, To-do- und Bring!-Listen **Ersten Buchstaben freier Einträge großschreiben**, standardmäßig aus. Das gilt beim Anlegen oder Bearbeiten freier Namen, auch im Backend/Alexa-Ablauf ohne geöffnete Karte. Das Aktivieren benennt vorhandene Einträge nicht rückwirkend um; verknüpfte Produktnamen bleiben unverändert. Die Einstellung ist von den Open-Food-Facts-Vorgaben oben getrennt. Siehe [Einkaufslistenoptionen](Shopping-Lists-DE#freie-namen-großschreiben) und [To-do-Listen](To-do-Lists-DE).

## Einstellungen für den Alexa-Eingang

Ab **1.0.0b10** besitzt **Alexa** einen eigenen Verwaltungsbereich mit **Verbindung**, **Mengen**, **Einheiten** und **Test**. Er ist von den zentralen Einstellungen und ausgehenden Benachrichtigungszielen getrennt. Konfiguriere eine Alexa-Devices-Quelle und eine aktive lokale Einkaufsliste als Ziel. Das Backend übernimmt neue Einträge auch ohne geöffnete Karte.

Ab **1.0.0b11** ist **One Way – empfohlen** mit **Löschen – Standard, empfohlen** der einfache Eingang. Behalten oder Abhaken ist für eine zusätzliche anderweitige Nutzung von Alexa verfügbar. **Listen gekoppelt – experimentell** bietet ausdrückliche Regeln für das Abhaken bei Alexa, zwei nach Ausgangspunkt getrennte Ablauftabellen und einen separat abschaltbaren Mengenabgleich, bei einer neuen Kopplung standardmäßig ein. Der Modus betrifft nur verknüpfte Artikel und kann bei gleichzeitigen Änderungen oder Cloudproblemen fehleranfällig sein.

Speichere jeden geänderten Konfigurationstab getrennt. Ablaufbeispiele und Test verwenden den aktuellen gemeinsamen Entwurf und zeigen ungespeicherte Änderungen; sie speichern keine Einstellung. Der Test zeigt aktive/wirksame Optionen und kontaktiert Amazon nicht. Produkte lassen sich ohne Ziel erkennen; zum tatsächlichen Hinzufügen oder Erhöhen wird eine Zielliste benötigt. [Alexa-Einkaufseingang](Alexa-DE) erklärt Vorgaben, Bereinigung, Regelauswahl und Beispiele.

## Übersichts-Favoriten und Dashboard-Verwendung

Mit dem **Stern** auf einer Backend-Seite fügst du einen Schnellzugriff hinzu oder entfernst ihn. Die Übersicht zeigt gespeicherte Seiten, Tabs und unterstützte Listen-/Kategoriedetails. Favoriten gehören zum angemeldeten **Administrator**, nicht nur zum aktuellen Browser. Einen Favoriten zu entfernen löscht seine Zieldaten nicht. Nicht mehr vorhandene Ziele lassen sich in der Favoritenübersicht entfernen.

**Verwendet auf** in einer Liste zeigt der Integration bekannte Dashboard-Verwendungen. Das hilft, Karten mit dieser Liste zu finden; eine weitere Karte erstellt keine weitere Backend-Liste.

Das Löschen einer lokalen Backend-Liste entfernt deren Einträge/Bestandszuordnungen, nicht die gemeinsame Produktdatenbank. Das Entfernen einer Bring!-Verknüpfung entfernt die lokale Verbindung und ihre Metadaten, nicht die entfernte Bring!-Liste. Nutze die jeweilige Bestätigung und lies die [Sicherungsanleitung](Backup-and-Restore-DE), bevor du möglicherweise noch benötigte Daten löschst.

## Entity-Inventar: Aufzeichnung und Anzeige

Das **Entity-Inventar** hat zwei Tabs: **Hinzufügen** wählt eine Quelle aus, **Verwalten** durchsucht und pflegt vorhandene Archive. Beim Start der Aufzeichnung stehen **Komplett / Auswahl / Nein** für ältere Daten zur Wahl. **Auffüllen** an einer Zeile öffnet die Importeinstellungen als Popup, statt dauerhaft ein Formular unter der Liste einzublenden.

**unknown und unavailable nicht aufzeichnen** ist je Quelle standardmäßig aktiv und gilt für neue Live-Meldungen und Historienimporte. Bereits gespeicherte Werte werden dadurch nicht ausgeblendet. Nutze dafür unter **Messwerte** die Aktion **Vorhandene unknown-/unavailable-Werte ausblenden** und bestätige; der Button erscheint bei passenden sichtbaren Werten. Der HA-Start selbst erzeugt keine Punkte, während getrennte echte Meldungen mit gleichem Wert getrennte Messungen bleiben.

**Messwerte** öffnet gespeicherte Punkte zum Prüfen und Bearbeiten. Originale aus HA/Recorder/Statistiken können ausgeblendet und wieder angezeigt werden; manuell ergänzte Punkte lassen sich nach Bestätigung dauerhaft löschen. Ausgeblendete Originale bleiben auch beim erneuten Import ihres Zeitstempels ausgeschlossen. Pausieren behält das Archiv; ein ganzes Archiv zu löschen entfernt nicht die HA-Entität.

Die Aufzeichnung ist unabhängig von Dashboard-Karten. Diagramm-/Listenansicht, Verbindungen pro Entität, Referenzlinien und Legende richtest du im [Verlaufskarteneditor](Entity-History-Card-DE) ein. Den vollständigen Backend-Ablauf und seine Grenzen beschreibt [Entity-Verlauf](Entity-History-DE).

## Statistiken und Langzeitverlauf

Statistiken zeigt aktuelle Datenbank-Summen: Listen je Typ, offene/erledigte Einträge, Inventareinträge und Gesamtbestand, Artikel unter Minimum, Produkte mit/ohne EAN, Zuordnungen, gespeicherte/dynamische Kategorien, Labels, Scanner, wartende/vergangene Scans und Benachrichtigungsziele/-zuordnungen.

Das sind aktuelle Zusammenfassungen und keine Zeitreihe oder das separate [Entity-Archiv](Entity-History-DE). Ein addierter Bestand zählt Produkteinheiten; er rechnet verschiedene Packungen nicht in ein gemeinsames Gewicht oder Volumen um.

## Grenzen des Entwicklungsstands

**HA List Manager befindet sich aktuell in der Beta-Phase**, vor der stabilen Version 1.0.0. Die [README beschreibt die HACS-Installation](https://github.com/Nisbo/ha-list-manager#install-with-hacs). Eine bestimmte verfügbare Beta wählst du im HACS-Downloaddialog. Bewahre eine Sicherung wichtiger Daten auf. Die [Datenübernahme aus der ursprünglichen Karte](Data-Import-DE) unterstützt Einkauf, To-do und Inventar. Ab **1.0.0b5** kann beim Inventar optional die alte EAN-Produktdatenbank übernommen werden. Native HA-Aktionen für Automationen und interaktiver Offline-Export bleiben zurückgestellt; ihre Verfügbarkeit lässt sich nicht aus der vorhandenen WebSocket-Schnittstelle oder Skript-Anbindung ableiten.

Die Oberfläche nutzt native HA-Übersetzungen für Deutsch und Englisch. Vom Backend erzeugte Skriptmeldungen folgen der HA-Systemsprache, unabhängig von der Profilsprache eines einzelnen Benutzers. Die [Startseite](Home-DE) enthält die aktuelle Funktionsübersicht.
