# Schnellstart

[English](Quick-Start) · **Deutsch**

[Startseite](Home-DE) · [Grundlagen](Concepts-DE)

Diese Anleitung beginnt nach der Installation von **HA List Manager**. Folge der [Marketplace-Installationsanleitung](https://github.com/Nisbo/ha-list-manager/blob/main/README_DE.md#installation) und starte Home Assistant nach der Installation neu. Füge danach **HA List Manager** unter **Einstellungen → Geräte & Dienste → Integration hinzufügen** hinzu.

Für die folgenden Verwaltungsschritte brauchst du einen **Administrator**. Nach der Einrichtung können normale angemeldete HA-Benutzer die Listenkarten bedienen. Für das Bearbeiten des Dashboards gelten weiterhin die Dashboard-Berechtigungen von Home Assistant. Siehe [Berechtigungen](Backend-Settings-DE).

Die Screenshots zeigen die **deutsche Oberfläche** mit neutralen Beispieldaten: **Einkauf**, **Vorrat** und **Aufgaben**.

Wenn du bereits die ursprüngliche Einkaufslistenkarte nutzt, kann ein Administrator [Einkauf, To-do oder Inventar übernehmen](Data-Import-DE), statt mit leeren Listen zu beginnen. Beim Inventar lässt sich optional die alte EAN-To-do-Datenbank in die zentrale Produktdatenbank kopieren. Ohne Listeneinträge werden Kategorien und konfigurierte Chips kopiert, während die neue Liste leer bleibt. Der optionale EAN-Katalog kann trotzdem übernommen werden.

## 1. Listen anlegen

Öffne in der Verwaltung **HA List Manager → Listen → Liste anlegen**. Gib **Einkauf** ein, wähle den Typ Einkaufsliste, prüfe die angebotenen gemeinsamen Inhalte und speichere das Formular.

![Vollständiges deutsches Formular zum Anlegen der Einkaufsliste Einkauf mit unteren Aktionen](images/de/list-capitalization-b11.jpg)

Wiederhole den Ablauf für **Vorrat** als Inventarliste und **Aufgaben** als Aufgabenliste. Der Listentyp bestimmt die verfügbaren Abläufe und lässt sich nach dem Anlegen nicht ändern.

Das Listenformular bietet außerdem **Ersten Buchstaben freier Einträge großschreiben**, standardmäßig aus. Die Option gilt beim Anlegen oder Bearbeiten freier Namen: `milch` kann zu **Milch** werden. Das Aktivieren benennt vorhandene Einträge nicht rückwirkend um. Verknüpfte Produktnamen bleiben unverändert; die Vorgabe gilt auch für Aufgaben und Alexa-Eingänge.

Du kannst zunächst ohne Kategorien oder Labels starten. Lege bei Bedarf später in der Verwaltung eine Kategorie wie **Getränke** und ein Label wie **Frühstück** an und aktiviere die passenden Geltungsbereiche in den Listen. Die [Grundlagen](Concepts-DE) erklären ihre Priorität und den Unterschied zu dynamischen Kategorien.

## 2. Milch zum Vorrat hinzufügen

Öffne **Inventar**, wähle **Vorrat** und klicke auf **Produkt hinzufügen**.

Suche **Milch** über Name, Marke oder EAN. Der Button im Feld öffnet die Auswahl; angezeigt werden höchstens **100 Treffer**. Grenze die Suche bei Bedarf ein. Fehlt das Produkt, wähle **Neues Produkt erfassen**, speichere seine Daten und vervollständige danach die Inventarzuordnung. Eine EAN ist optional; unser Beispiel ist Milch mit einer Packungsmenge von **1 l**.

![Vollständiges deutsches Inventarformular für Milch mit Bestand 3 und Mindestbestand 2](images/de/backend-inventory-add-b7.jpg)

- Setze **Bestand** auf **3** und **Mindestbestand** auf **2**. Gemeint sind Produkteinheiten: drei Ein-Liter-Packungen, kein Drei-Liter-Produkt.
- Wähle für dieses erste Beispiel **Keine automatische Nachbestellung**. Ein Mindestbestand allein löst keine Bestellung aus. Lass den Mindestbestand leer, wenn du keinen Schwellenwert möchtest.
- Behalte **Produktvorgabe verwenden** bei oder wähle eine Kategorie für diesen Inventareintrag. Der Hinweis unter dem Feld erklärt die wirksame Kategorie.
- Speichere die Zuordnung.

Das Produkt ist jetzt in der gemeinsamen Produktdatenbank gespeichert. Sein Bestand gehört zur Liste Vorrat. Durch diesen Schritt wurde noch nichts zur Einkaufsliste hinzugefügt.

## 3. Dashboard-Karten verbinden

Bearbeite ein Home-Assistant-Dashboard und öffne die Kartenauswahl. Suche nach **HA List Manager** und wähle die Karte für den jeweiligen Bereich:

| Karte | Backend-Liste |
| --- | --- |
| HA List Manager – Inventar | Vorrat |
| HA List Manager – Einkaufsliste | Einkauf |
| HA List Manager – To-do-Liste | Aufgaben |

Wähle in jedem Karteneditor die vorhandene Liste anhand ihres lesbaren Namens im Entitätsfeld aus und speichere. Home Assistant legt diese Listenentität automatisch an; du musst keine interne ID eingeben. Das folgende Beispiel zeigt die Listenauswahl und Einstellungen der Inventarkarte; bei den anderen beiden Karten funktioniert die Zuordnung entsprechend.

![Deutscher Inventarkarteneditor mit ausgewählter Liste Vorrat und vollständig sichtbaren Optionsgruppen](images/de/card-editor.png)

Eine weitere Karte für Vorrat zeigt denselben Bestand an und erzeugt kein separates Inventar. Darstellungsoptionen gehören zur Karte; die gemeinsame Listenkonfiguration bleibt in der Verwaltung.

## 4. Den Alltag ausprobieren

Diese Aktionen stehen **normalen angemeldeten Benutzern und Administratoren** zur Verfügung.

![Vollständige deutsche Karten für Vorrat, Einkauf und Aufgaben](images/de/home-cards.png)

**Einkauf:** Füge **Milch** oder **Brot** zur Einkaufsliste hinzu. Wähle ein bekanntes Produkt oder nutze einen freien Artikel, stelle die Anzahl ein und füge ihn hinzu. Markiere den Artikel nach dem Einkauf als erledigt. Späteres Löschen entfernt nicht seinen Produkteintrag.

**Inventar:** Lagere Milch über die Buchungsmodi oder Mengenbuttons ein oder entnimm sie. Eine Fehlbuchung lässt sich **60 Sekunden** lang rückgängig machen; ein Countdown zeigt die verbleibende Zeit. Beim Neuladen desselben Browser-Tabs bleibt die Restzeit erhalten. Danach verschwindet der Button.

**To-do:** Lege **Kühlschrank reinigen** in Aufgaben an. Aufgaben können Kategorien, Labels und Termine erhalten, ohne dass Produkte entstehen.

Milch zu kaufen und sie einzulagern sind getrennte Vorgänge. Erledige den Einkauf in der Einkaufsliste und buche anschließend den tatsächlichen Bestand im Vorrat.

## Danach weiter

Die folgenden vertiefenden Anleitungen sind ebenfalls auf Deutsch und Englisch verfügbar:

- [Produkte](Products-DE), [Kategorien](Categories-DE), [Labels](Labels-DE) und das [durchgängige Beispiel](Categories-and-Labels-Example-DE) erklären gemeinsame Datensätze und ihre Organisation.
- [Einkaufslisten](Shopping-Lists-DE), [Inventar](Inventory-DE) und [To-do-Listen](To-do-Lists-DE) beschreiben die vollständigen Abläufe und Backend-Optionen.
- [Scanner](Scanners-DE) erklärt Gerätezuordnung und wartende Vorgänge. Die Simulation führt echte Buchungen aus; prüfe zuerst das Ziel.
- [Skript-Anbindung](Script-Connection-DE) und [Benachrichtigungen](Notifications-DE) behandeln optionale Sprachausgaben und den Listenversand. Admins konfigurieren diese getrennt.
- [Alexa](Alexa-DE) verbindet eine vorhandene Alexa-Devices-Liste mit einer lokalen Einkaufsliste. Starte mit **Alexa als Eingang – empfohlen**. Die zwei Abgleichmodi synchronisieren optional verknüpfte Artikel oder senden zusätzlich künftige neue lokale Artikel. Aliasse wählen ein Produkt oder ersetzen einen vollständigen Namen. Der Testtab liest nur und benötigt keine Amazon-Verbindung; die [Flowdiagramme](Alexa-Flow-DE) zeigen die Ergebnisse.
- [Backend-Einstellungen](Backend-Settings-DE) bietet eine Übersicht der Verwaltung. Lies [Datensicherung](Backup-and-Restore-DE), bevor du Wiederherstellung oder größere Datenänderungen ausprobierst.

## Optionale Linklisten

Für Webseiten und HA-Ziele findest du seit **1.2.0b3** unter **Listen → Linklisten** einen eigenen Listentyp. Richte eine Dashboard-Karte oder den Eintrag in der Seitenleiste ein. Siehe [Linklisten](Link-Lists-DE).

## Optional: Langzeitverlauf für Entitäten

Der Entity-Verlauf hat eine **eigene Dashboard-Karte**. Als Administrator kannst du im **Entity-Inventar** HA-Entitäten zur Aufzeichnung hinzufügen und verwalten, ältere Daten importieren und Messungen prüfen. Das ist unabhängig von Produktbeständen und den drei Listenkarten oben. Siehe [Entity-Verlauf](Entity-History-DE) und [Verlaufskarte](Entity-History-Card-DE).

**Sprachen:** Alle Anleitungen gibt es auf Deutsch und Englisch. Die Sprachlinks oben wechseln zum gleichen Thema; die Screenshots zeigen jeweils die passende Oberfläche.
