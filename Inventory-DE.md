# Inventar, Gruppen und Nachbestellung

[English](Inventory) · **Deutsch**

[Startseite](Home-DE) · [Schnellstart](Quick-Start-DE) · [Produkte](Products-DE) · [Kategorien](Categories-DE)

Das Inventar erfasst, **was du vorrätig hast**. Jede Inventarliste hat eigene Bestände, Mindestmengen, Gruppen und Nachbestellregeln. Die gemeinsame Produktdatenbank beschreibt die Produkte; Einkaufslisten halten fest, was du kaufen möchtest.

Diese Anleitung verwendet **Vorrat** als Inventar und **Einkauf** als Einkaufsliste. Die Screenshots zeigen die deutsche Oberfläche mit neutralen Beispieldaten. Lange Dialoge sind als ein zusammenhängendes Bild einschließlich ihrer unteren Aktionen abgebildet.

Lege als **Administrator** unter **Listen → Liste anlegen → Inventarliste** ein Inventar an. Seine Backend-Konfiguration enthält Name/Symbol, verfügbare globale und inventartypweite Kategorien und Labels sowie allgemeine und inventartypweite Artikel-Chips. Eigene Definitionen der Liste bleiben verfügbar. Diese Freigaben sind von den Nachbestellregeln und den Darstellungsoptionen einer Karte getrennt.

Normale angemeldete Benutzer können die Inventarkarte einschließlich Produkten, Bestandskorrekturen, Gruppen, Rückgängig, manueller Fehlbestandsübertragung und Sperrreset bedienen. Die Backend-Verwaltung und die listenweite Nachbestellkonfiguration bleiben Admins vorbehalten. Siehe [Berechtigungen](Backend-Settings-DE).

Ein vorhandenes Inventar der ursprünglichen Karte kannst du per [Datenübernahme](Data-Import-DE) übernehmen. Ab **1.0.0b5** lässt sich dabei optional die alte EAN-To-do-Datenbank in die zentrale Produktdatenbank kopieren und mit passenden Inventarbeständen verknüpfen. Ohne diese Option werden einfache Produkte ohne EAN angelegt. Gruppen, Mindestbestände und Nachbestellung richtest du weiterhin anschließend ein.

## Wo finde ich was?

| Aufgabe | Ort |
| --- | --- |
| Produkte hinzufügen, Bestand bearbeiten oder Gruppen verwalten | Inventarkarte für normale Benutzer und Admins; für Admins zusätzlich Verwaltung → Inventar. |
| Ziel-Einkaufsliste und Standardregel konfigurieren | Nur Admins: Verwaltung → Inventar → Liste auswählen → Nachbestellung. |
| Nachbestellregel für einen Artikel oder eine Gruppe abweichend festlegen | Den Inventarartikel oder die Gruppe in der Admin-Verwaltung bearbeiten. |
| Alltägliche Bestandsänderungen buchen | Inventarkarte einschließlich Plus-/Minus-Buttons. |
| Fehlbestand prüfen und manuell übertragen | Inventarkarte → Drei-Punkte-Menü Aktionen → Fehlbestand übertragen. |
| Einen gespeicherten Inventarartikel zu einer Einkaufsliste hinzufügen oder als Chip speichern | Artikel in der Karte öffnen → Drei-Punkte-Menü Artikelaktionen. |
| Zwischen Kategorie- und Label-Abschnitten wechseln (ab 1.0.0b4) | Karteneditor → Buttonleiste und Aktionen → Umschaltbare Label-Gruppierung. |
| Suchtreffer vorübergehend aufklappen (ab 1.0.0b5) | Karteneditor → Eingabe und Buchung → Gruppen bei Suche automatisch öffnen. Benötigt Artikel beim Tippen filtern. |

### Optionale Labelansicht

Ab **1.0.0b4** kannst du im Karteneditor **Buttonleiste und Aktionen → Umschaltbare Label-Gruppierung** auf **Aktiviert – zunächst Kategorien** oder **Aktiviert – zunächst Labels** stellen. Standard **Deaktiviert** erhält die bisherige Darstellung. Bei aktivierter Funktion erscheint ein Gruppierungsbutton in der Buttonleiste. Seine letzte Auswahl wird für diese Karte im aktuellen Browser gespeichert und hat Vorrang vor der Startansicht.

Das Inventar verwendet die in dieser Liste verfügbaren Produktlabels. Milch mit **Frühstück** und **Bio** kann unter beiden Label-Überschriften erscheinen, jeweils mit Symbol und Farbe des Labels. Beide Zeilen teilen denselben Bestandsdatensatz: Eine Buchung, Korrektur, Bearbeitung oder Entfernung aktualisiert alle Darstellungen. Gesamtzahl und Bestand werden nicht vervielfacht. Produkte ohne Labels erscheinen unter **Ohne Label**. Der gemeinsame Auf-/Zuklappbutton wirkt auf die aktive Gruppierung; Kategorie- und Label-Abschnitte haben getrennte gespeicherte Zustände.

Eine **Inventargruppe bleibt eine Einheit**. In der Labelansicht erscheint sie unter der vereinigten Label-Auswahl ihrer enthaltenen Produkte. Gemeinsamer Bestand, Mindestbestand und Nachbestellverhalten bleiben unverändert. Produktkategorien und die bisherige PDF-Ausgabe ändern sich ebenfalls nicht. Siehe [Label-Gruppierung](Labels-DE#nach-labels-gruppieren) und das [durchgängige Beispiel](Categories-and-Labels-Example-DE).

Auch die normale Kategorieansicht zeigt die Labels der Gruppenmitglieder, jedes Label nur einmal. Labelkennzeichnungen bleiben sichtbar, wenn Produktdetails ausgeblendet sind. Artikel und Gruppen werden innerhalb jedes Abschnitts gemeinsam alphabetisch nach ihrem angezeigten Namen sortiert. Die konfigurierte Reihenfolge der Kategorien bleibt erhalten.

Ab **1.0.0b5** erhalten farbige Kategorie- und Labelköpfe automatisch einen lesbaren hellen oder dunklen Vordergrund. Auch weiße Labels bleiben dadurch lesbar. Siehe [Kopffarben](Categories-DE#kopffarben-und-suchtreffer).

### In zugeklappten Gruppen suchen

Ab **1.0.0b5** ist **Eingabe und Buchung → Gruppen bei Suche automatisch öffnen** im nativen Karteneditor standardmäßig eingeschaltet. Die Option greift, wenn **Artikel beim Tippen filtern** die Listeneinträge filtert. Produktvorschläge oder das Filtern von Chips allein aktivieren sie nicht.

Suchst du zum Beispiel nach **Milch**, öffnet sich der zuvor zugeklappte Abschnitt **Getränke**, wenn er einen Treffer enthält. Das funktioniert in der Kategorie- und Labelansicht. Beim Leeren des Eingabefelds per X-Button oder Tastatur gilt wieder der vorherige Zustand: Zuvor geschlossene Abschnitte schließen sich wieder, zuvor offene bleiben offen. Die Suche verändert den gespeicherten Browserzustand nicht. Während der vorübergehenden Öffnung bleiben Treffergruppen offen; der gemeinsame Zuklappbutton ist nicht verfügbar.

Schalte **Gruppen bei Suche automatisch öffnen** aus, um Abschnitte auch bei der Suche in ihrem gespeicherten Zustand zu lassen. Der Listenfilter selbst bleibt dabei aktiviert.

## 1. Produkt und Bestand hinzufügen

Öffne in der Verwaltung **Inventar**, wähle Vorrat und dann **Produkt hinzufügen**. Suche nach Name, Marke oder EAN. Die Suche zeigt höchstens 100 Treffer; grenze sie bei Bedarf ein. Der Button im Feld öffnet die verfügbaren Einträge.

Fehlt das Produkt, wähle **Neues Produkt erfassen**. Speichere zuerst seine Daten und vervollständige danach die Inventarzuordnung. So entstehen ein wiederverwendbares Produkt und ein Bestandsdatensatz in Vorrat.

![Vollständiger deutscher Dialog zum Hinzufügen eines Produkts zum Inventar](images/de/backend-inventory-add-b7.jpg)

| Einstellung | Bedeutung | Beispiel |
| --- | --- | --- |
| Bestand | Anzahl der Produkteinheiten in dieser Inventarliste. | 3 Packungen Milch. |
| Mindestbestand | Schwellenwert für Fehlbestandsprüfungen und mindestbestandsbezogene automatische Regeln. Leer deaktiviert diesen Schwellenwert. | Mindestens 2 Packungen. |
| Nachbestellregel | Listenstandard übernehmen, eine eigene Regel wählen oder automatische Nachbestellung ausdrücklich deaktivieren. | Milch folgt dem Listenstandard. |
| Feste Nachbestellmenge | Erscheint, wenn der Artikel eine eigene Regel mit fester Menge verwendet. | Beim Unterschreiten 6 Packungen Milch bestellen. |
| Kategorie | Produktvorgabe verwenden oder nur für diese Inventarliste überschreiben. | Getränke. |

Bei **Milch, 1 l** bedeutet Bestand 3 drei Einheiten dieses Produkts. Die Packungsmenge bleibt 1 l; aus dem Produkt wird dadurch kein Drei-Liter-Produkt.

Ein Artikel liegt **unter Mindestbestand**, wenn sein Bestand streng kleiner als der Mindestbestand ist. Bestand 2 bei Minimum 2 ist noch kein Fehlbestand. Ein Mindestbestand allein bestellt nichts: Ziel-Einkaufsliste und wirksame Regel müssen ebenfalls konfiguriert sein.

### Ein Produkt über die Karte erfassen

Bei einem neuen Produkt öffnet der Modus **Erfassen** der Inventarkarte das Produkt-/Bestandsformular. Trage Produktangaben, Anfangsbestand und bei Bedarf einen Mindestbestand ein und speichere. Damit werden das wiederverwendbare Produkt und seine Zuordnung zur ausgewählten Inventarliste gespeichert. Produktdaten und Bestand behalten ihre getrennten Aufgaben.

![Vollständiges Neuproduktformular der Inventarkarte für Haferdrink mit Anfangsbestand 1 und ohne Mindestbestand](images/de/inventory-add-b7.jpg)

*Das ungespeicherte Beispiel erfasst Haferdrink mit Anfangsbestand 1 und lässt den Mindestbestand leer. Das Milchbeispiel im Backend-Formular weiter oben verwendet dagegen Bestand 3 und Mindestbestand 2.*

### Kategorien und Labels auswählen

Kategorie- und Labelsuchfelder bieten den **Tipp-/Handbutton** für die Ausklappliste und den **Rasterbutton** für ein durchsuchbares Chip-Popup. **Bestand korrigieren** enthält Labels zwischen Kategorie und Gruppenauswahl. Die Kategorie gehört zum Inventareintrag; die Labels gehören zum gemeinsamen Produkt.

Ordne hier beispielsweise Milch das Label **Frühstück** zu, ändert sich die Labelzuordnung dieses Produkts auch an anderer Stelle. Labels außerhalb der für dieses Inventar aktivierten Bereiche bleiben gespeichert, obwohl dieses Formular sie nicht anbietet. Einkaufs- und To-do-Einträge behalten ihre getrennten Labelzuordnungen.

![Vollständiger Bestandskorrekturdialog mit Schnellaktionen, getrennt einklappbarer Kategorie und Labels sowie Gruppenauswahl](images/de/inventory-editor-b9.jpg)

Ab **1.0.0b9** lassen sich **Kategorie** und **Labels** unabhängig auf- und zuklappen. Der Browser merkt sich ihre Zustände für Karte und Benutzer. Geschlossene Überschriften zeigen Kategorie und Labelanzahl. Die Schnellbuttons ändern beide Auswahlen auch ohne Aufklappen. Einklappen verwirft keine Änderungen und umgeht nicht die Änderungsüberwachung.

![Vollständiger aus dem Inventar geöffneter Produkteditor mit Rückweg](images/de/product-editor-b8.jpg)

**Produkt bearbeiten** öffnet die Produktangaben. **Zurück zum Inventarartikel** führt zum offenen Bestands-/Korrekturformular zurück; Bestand, Mindestbestand und weitere Entwurfsauswahlen bleiben erhalten. Auch das Speichern des Produkts aktualisiert das gemeinsame Produkt und führt zurück. Eine offene Bestandskorrektur wird dadurch nicht gespeichert: Speichere das übergeordnete Formular getrennt.

Die Symbolleiste im Korrekturformular öffnet Kategorie, Labels und Aktionen des gespeicherten Artikels direkt. Admins können zusätzlich eine Kategoriezuordnung anlegen. **Schnellleiste beim Bearbeiten anzeigen** im nativen Karteneditor ist standardmäßig eingeschaltet. Ohne sie bleiben die bisherigen Felder und das Menü Artikelaktionen erreichbar. Für die Symbole gelten dieselben Berechtigungen und Bestätigungen wie im Menü.

Geänderte Inventar- oder Produktangaben zeigen **Noch nicht gespeichert**. Schließen oder Abbrechen eines geänderten Formulars fragt nach dem Verwerfen; beim Abbrechen der Rückfrage bleibt der Entwurf erhalten. Produktbearbeitung und Bestandskorrektur bleiben getrennte Formulare.

Wähle eine Kategorie oder mehrere Labels mit **Auswahl übernehmen** und speichere anschließend das übergeordnete Formular. Wo angeboten, stellt **Produktvorgabe verwenden** die Kategorievererbung wieder her; der Bestand bleibt dabei unverändert. Das Abbrechen des Formulars verwirft diese Entwurfsänderungen. Siehe [Kategorien](Categories-DE#eine-kategorie-beim-eintrag-auswählen) und [Labels](Labels-DE#labels-zuweisen).

Der Inventareintragseditor in der nur für Admins zugänglichen Verwaltung bietet dieselben beiden Kategorieaktionen neben seinen Bestands- und Nachbestelleinstellungen.

![Vollständiger Backend-Editor eines Inventareintrags mit Ausklapp- und Popupbutton für Kategorien](images/de/backend-inventory-editor-b7.jpg)

Gemeinsame Änderungen an Kategorien, Labels und Chips erreichen geöffnete Karten weiterhin ohne Neuladen. Hintergrundaktualisierungen erhalten den offenen Entwurf, Fokus und Scrollposition.

## 2. Einlagern und entnehmen

Die Inventarkarte hat vier Modi. Du findest sie unter **Modus auswählen** im Aktionen-Menü; je nach Kartenkonfiguration können die Modusbuttons direkt sichtbar sein.

| Modus | Verhalten |
| --- | --- |
| Einlagern | Erhöht vorhandenen Bestand um die gewählte Anzahl. Bei einem neuen Inventarprodukt öffnet sich die Zuordnung. |
| Entnehmen | Verringert vorhandenen Bestand um die gewählte Anzahl. Erfolgreiche Entnahmen können automatische Nachbestellungen auslösen. |
| Erfassen | Öffnet den Produkt-/Inventardialog zur Prüfung vor dem Speichern. |
| Korrigieren | Öffnet einen vorhandenen Eintrag zum Festlegen des tatsächlichen Bestands, statt eine weitere Lieferung oder Entnahme zu buchen. |

Beispiel: Zwei Packungen einlagern verändert Milch **3 → 5**; eine entnehmen danach **5 → 4**. Verwende eine Korrektur, wenn du das Regal zählst und tatsächlich nur drei Packungen findest.

Findet **Korrigieren** noch keine Inventarzuordnung, bietet die Meldung **Erfassen** an. Damit öffnest du den vorhandenen Produkt-/Bestandsdialog mit Bestand 0 und kannst vor dem Speichern die tatsächliche Anzahl eintragen. Der Button allein bucht noch keinen Bestand.

Bestände werden nicht negativ. Beim Versuch, aus einem bereits leeren Artikel zu entnehmen, kann ein konfigurierter Nachbestellablauf fragen, ob eine weitere Einkaufsanforderung angelegt werden soll. Das braucht eine ausdrückliche Entscheidung. Scanneraufträge mit Rückfrage müssen in der Oberfläche bearbeitet werden.

Das Aktionen-Menü enthält außerdem **QR-Codes für Buchungsmodi**. Diese vier Codes wählen Inventarliste und Modus für einen passenden aktiven Scanner aus. Verwende die Codes deiner eigenen Inventarliste; es sind keine Produktbarcodes.

Geräteanmeldung, feste beziehungsweise aktive/Standard-Zuordnung und wartende Scans erklärt [Scanner](Scanners-DE). Fest zugeordnete Scanner ignorieren diese Moduscodes absichtlich.

### Fehlerhafte Buchung rückgängig machen

Die Karte bietet **Rückgängig** für **60 Sekunden** mit Countdown an. Beim Neuladen desselben Browser-Tabs bleibt die Restzeit erhalten; es beginnen keine neuen 60 Sekunden. Nach Ablauf verschwindet der Button. Ein HA-Backend-Neustart oder eine spätere widersprechende Änderung kann den Rückgängig-Vorgang ungültig machen.

Hat die Buchung zusätzlich eine Einkaufsanforderung erzeugt, kann der Dialog **nur Bestand** oder **Bestand und Bestellung** anbieten. Zum Zurücknehmen der Bestellung muss der betroffene Einkaufsartikel unverändert sein. Prüfe die angebotene Aktion vor der Bestätigung. Das ist eine schnelle Korrektur der letzten Buchung, kein dauerhaftes mehrstufiges Änderungsarchiv.

Status- und Fehlermeldungen lassen sich ab **1.0.0b7** über ihr **X rechts** schließen. Das macht die Buchung nicht rückgängig. Beim Schließen des Buchungstexts bleibt **Rückgängig** bis zum Ablauf der verbleibenden 60-Sekunden-Frist verfügbar. Siehe [Eine Meldung schließen](Concepts-DE#eine-meldung-schließen).

### Artikelaktionen

Öffne im Bestands- oder Produktbearbeitungsdialog eines vorhandenen Artikels das Drei-Punkte-Menü **Artikelaktionen**. **Zu anderer Liste hinzufügen …** ergänzt eine gewählte Anzahl auf einer anderen aktivierten lokalen Einkaufsliste, ohne Bestand zu entnehmen. Zum Beispiel kannst du eine Packung Milch zu Einkauf hinzufügen, während der Bestand in Vorrat unverändert bleibt. Übernommen wird der gespeicherte Artikel; speichere offene Änderungen vorher. Ab **1.0.0b9** wählt der Browser das zuletzt erfolgreich verwendete Ziel für diesen Benutzer und diese Quellliste vor, sofern es noch verfügbar ist. Die Erfolgsmeldung steht oben im Korrekturdialog unter den Schnellbuttons und hat ein **X** zum Ausblenden.

Dasselbe Menü bietet **Chip für diese Liste erstellen**. Administratoren können zusätzlich eine genaue Namensregel für diese Liste anlegen, wenn eine dauerhaft gespeicherte Kategorie ausgewählt ist. Siehe [Aktionsübersicht und Zielbeispiel](Shopping-Lists-DE#artikelaktionen), [Chips](Chips-Dishes-and-Recipes-DE#einen-chip-aus-einem-artikel-erstellen) und [Kategorieregeln](Categories-DE#eine-regel-aus-einem-artikel-erstellen). Diese Aktionen gibt es bei gespeicherten einzelnen Artikeln, nicht bei Gruppen, ungespeicherten neuen Produkten oder wartenden Scannerdialogen.

## 3. Austauschbare Produkte gruppieren

Eine Gruppe fasst Varianten zusammen, die denselben Bedarf decken können, etwa zwei Milchsorten. Die Produkte behalten ihre eigenen Bestände; der Gruppenbestand ist die **Summe aller Mitglieder**.

Wähle in der Verwaltung Vorrat und **Gruppe anlegen**. Gib einen Namen ein, lege bei Bedarf Mindestbestand und Kategorie fest, wähle die Nachbestellregel und mindestens zwei Mitglieder. Speichere die Gruppe.

![Vollständiger deutscher Gruppeneditor mit ausgewählten Mitgliedern, Entfernenbuttons und getrennter Kandidatensuche](images/de/backend-inventory-group-b7.jpg)

*Die neutrale Gruppe **Milchvorrat** enthält **Milch (3)** und **Haferdrink (2)**, zusammen also **5** Einheiten. Ihr Mindestbestand bezieht sich auf diesen gemeinsamen Bestand.*

### Beispiel: zwei Produkte für einen Bedarf

| Mitglied | Bestand |
| --- | --- |
| Milch | 3 |
| Haferdrink | 2 |
| **Milchvorrat gesamt** | **5** |

Gib der Gruppe einen Mindestbestand von **2**. Ihr Gesamtbestand kann von 5 auf 4, 3 und 2 fallen, ohne unter dem Minimum zu liegen. Eine weitere Entnahme hinterlässt **1**, also einen Fehlbestand.

Bei einer Gruppenbuchung in der Karte wählst du die tatsächlich entnommene oder eingelagerte Variante. Ein Produktbarcode bestimmt diese Variante direkt. Der Bestand bleibt am jeweiligen Produkt erhalten; du kannst weiterhin sehen, welches Produkt verfügbar ist.

### Gruppenregeln und Mitgliedschaft

- Eine Gruppe braucht mindestens **zwei Mitglieder**. Ein Inventarartikel kann nur **einer Gruppe** angehören.
- Der Editor zeigt aktuelle Mitglieder oberhalb von **Mitglieder hinzufügen**, unabhängig von der Suche. Die Suche zeigt bis zu 100 Kandidaten und blendet die Mitgliederübersicht nicht aus. Mit **×** entfernst du ein Mitglied aus dem Entwurf. Hinzufügen und Entfernen werden erst beim Speichern wirksam.
- Solange ein Artikel gruppiert ist, bestimmen **Nachbestellregel und Mindestbestand der Gruppe** die Nachbestellung. Individuelle Regeln bleiben gespeichert und gelten wieder nach dem Austritt.
- Um ein Mitglied aus einer anderen Gruppe zu übernehmen, aktiviere **Bereits gruppierte Artikel anzeigen**. Der Wechsel muss vor dem Speichern bestätigt werden.
- Bleiben einer Gruppe weniger als zwei Mitglieder, wird sie aufgelöst. Produkte und Bestände bleiben dabei erhalten.

### Was kommt auf der Einkaufsliste an?

Eine Gruppennachbestellung verwendet den **Gruppennamen**, etwa **Milch**. Die enthaltenen Produktvarianten erscheinen als Auswahlhilfe beim Einkaufen. Es wird nicht die gesamte Menge für jedes Mitglied separat bestellt, und die Einkaufsliste wird dadurch nicht zum Editor für Inventargruppen.

[Einkaufslisten](Shopping-Lists-DE) erklärt die Bearbeitung solcher Einträge, das Erledigen und das Speichern wiederverwendbarer Produkte.

## 4. Automatische Nachbestellung konfigurieren

Öffne **Verwaltung → Inventar → Vorrat → Nachbestellung**.

![Vollständiger deutscher Nachbestelldialog mit Ziel, Standardregel und optionaler Standardmenge](images/de/inventory-restock.png)

*Listenstandard und optionale Standardmenge sind von den Abweichungen einzelner Artikel oder Gruppen getrennt. Eine leere feste Standardmenge erfordert individuell konfigurierte Mengen.*

1. Aktiviere **Automatische Nachbestellung**.
2. Wähle die **Ziel-Einkaufsliste**. Aktuell bietet die Auswahl lokale Einkaufslisten aus HA List Manager an.
3. Wähle die **Standardregel für Artikel ohne eigene Einstellung**.
4. Bei fester Menge kannst du zusätzlich eine **Standardmenge** eintragen.
5. Speichere und prüfe anschließend individuelle Artikel- oder Gruppenregeln.

Der Listenstandard ist ein Rückfallwert, keine jedem Produkt aufgezwungene Regel. In Artikel- und Gruppendialogen nennt **Listenstandard verwenden** die aktuelle Regel. **Keine automatische Nachbestellung** schließt diesen Artikel oder diese Gruppe ausdrücklich aus. Das Abschalten der automatischen Nachbestellung auf Listenebene stoppt automatische Bestellungen der gesamten Liste einschließlich individueller Abweichungen; manuelle Fehlbestandsübertragung bleibt eine eigene Aktion.

### Regel auswählen

| Regel | Auslöser und Menge | Beispiel |
| --- | --- | --- |
| Keine Standardregel | Nur Artikel oder Gruppen mit eigener aktivierter Regel bestellen automatisch nach. | Jeden gewünschten Artikel einzeln konfigurieren. |
| Fehlbestand fortlaufend ausgleichen | Eine erfolgreiche Entnahme, nach der der Bestand unter Minimum liegt, sendet die entnommene Anzahl. Weitere Entnahmen darunter tun dasselbe. | Minimum 2: Milch 2 → 1 sendet 1; 1 → 0 sendet eine weitere 1. |
| Feste Menge beim Unterschreiten | Eine erfolgreiche Entnahme unter Minimum sendet einmal die konfigurierte feste Menge und setzt dann eine Sperre. Erfordert Minimum und feste Menge. | Milch Minimum 2, Menge 6: Bestand 2 → 1 sendet 6. |
| Jede Entnahme 1:1 | Sendet die tatsächlich entnommene Anzahl unabhängig vom Mindestbestand. | Auch bei hohem Bestand: 2 Packungen entnehmen sendet 2. |

Eine Entnahme mehrerer Einheiten ist für die fortlaufende Regel eine Buchung: Liegt ihr Ergebnis unter Minimum, wird die **gesamte entnommene Anzahl** gesendet. Das ist eine andere Berechnung als beim manuellen Fehlbestandsbutton.

### Beispiel: Listenstandard mit einer individuellen Abweichung

Setze den Standard von Vorrat auf **Jede Entnahme 1:1**. Ein Artikel mit Listenstandard sendet bei jeder Entnahme die entnommene Anzahl. Gib Milch eine eigene Regel **Feste Menge**, Minimum **2** und Menge **6**. Milch folgt nun dieser Regel statt dem Listenstandard. Gehört Milch zu einer Gruppe, konfigurierst du diese Werte an der **Gruppe**.

### Optionale feste Standardmenge

Bei einer festen Listenstandardregel ist eine gemeinsame Menge optional:

- **Standardmenge 6:** Artikel oder Gruppen mit Listenstandard übernehmen 6.
- **Standardmenge leer:** Die geerbte feste Regel allein sendet nichts. Konfiguriere für jeden gewünschten Artikel oder jede Gruppe eine eigene feste Regel mit Menge.
- Eine individuell festgelegte feste Menge hat Vorrang vor der Listenmenge.

Eine Regel zu speichern oder einen Bestand manuell zu korrigieren ist noch keine automatische Entnahmebuchung. Bei bereits vorhandenen Fehlbeständen hilft die folgende manuelle Vorschau.

## 5. Die Sperre für feste Nachbestellungen verstehen

Nach einer erfolgreichen festen Bestellung sind weitere automatische feste Bestellungen dieses Artikels oder dieser Gruppe gesperrt. Die Sperre gilt auch bei der **manuellen Fehlbestandsübertragung**.

Einlagern, eine manuelle Bestandsänderung oder **Sperre zurücksetzen** hebt sie auf. Reset-Buttons gibt es im Bearbeitungsdialog der Inventarverwaltung und im Fehlbestandspopup der Karte. Optional zeigt die Karte ein kleines Flaggensymbol.

**Zurücksetzen sendet noch nichts.** Es löscht weder den Einkaufsauftrag noch die gespeicherten letzten Übertragungen. Eine spätere passende Entnahme kann wieder bestellen; manuelles Übertragen braucht weiterhin den Übertragenbutton.

Einlagern setzt die Sperre auch zurück, wenn der neue Bestand weiterhin unter dem Minimum bleibt. Beachte das bei Teillieferungen: Eine weitere Entnahme darunter kann schon die nächste feste Bestellung auslösen.

## 6. Fehlbestände prüfen und manuell übertragen

Öffne in der Inventarkarte **Aktionen → Fehlbestand übertragen**. Das Öffnen der Vorschau bestellt noch nichts.

Die manuelle Menge ist für Artikel und Gruppen unter Minimum immer:

**Fehlbestand = Mindestbestand − aktueller Bestand**

| Situation | Manuelles Ergebnis |
| --- | --- |
| Bestand 5, Minimum 6, automatische feste Menge 6, keine Sperre | **1** senden, nicht 6. |
| Gleiche Werte mit aktiver Sperre | Artikel bis zum Zurücksetzen überspringen. |
| Bestand 0, Minimum 2, bereits 1 auf der Einkaufsliste, keine Sperre | **2** senden. Die vorhandene 1 ist nur eine Information. |

Vorhandene Einkaufsmengen werden **nie abgezogen**: Jemand könnte Milch bereits für einen anderen Zweck aufgeschrieben haben. Prüfe diese Information vor einer weiteren Bestellung.

![Vollständige deutsche Fehlbestandsvorschau mit gesperrter Milch und Reset-Button](images/de/inventory-shortage.png)

*Milch liegt unter Minimum und ist nach einer festen Bestellung gesperrt. Sie wird bis zum Reset nicht übertragen. Der Reset ist eine eigene Aktion und sendet keine neue Bestellung.*

Das Popup zeigt Zielliste, Bestand, Minimum, Fehlbestand und bereits vorhandene Einkaufsmenge. **Erklärung zur Übertragung** öffnet die allgemeinen Regeln; **Details anzeigen** ergänzt die Informationen zum einzelnen Artikel.

Die letzten **manuellen** und **automatischen** Übertragungen werden getrennt mit Zeitpunkt, Anzahl und Ziel gespeichert. Sie bleiben nach dem Sperrreset erhalten. Übertragungen vor Einführung der Aufzeichnung lassen sich nicht nachträglich rekonstruieren; eine fehlende Historie beweist daher keine ausgebliebene frühere Bestellung.

Übertrage nach der Prüfung die angezeigten **nicht gesperrten** Mengen. Bei einer Quelle mit fester Regel setzt auch eine erfolgreiche manuelle Übertragung die Sperre, obwohl ihre Menge aus dem Fehlbestand berechnet wurde. Ohne solche Sperre kann ein Fehlbestand erneut übertragen werden: Das Wiederöffnen des Popups ist keine allgemeine Dublettenvermeidung.

## Häufige Fragen

**Welche Einstellungen gehören zur Karte?** Der Karteneditor bestimmt Startmodus und optionalen Inaktivitätsreset, Kamerabutton, Eingabe-/Mengensteuerung, Filter, ausgeblendete Artikel und Details, Gruppierung, Chips, Sperrflagge, PDF-Button und normale/große Darstellung. Diese Optionen ersetzen weder Listenstandards noch individuelle Nachbestellregeln im Backend. Der Abstand über und unter Trennlinien ist standardmäßig jeweils 10 und funktioniert auch bei ausgeblendeter Linie.

**Kann ich das Inventar exportieren?** Aktiviere PDF-Export im Karteneditor und nutze die PDF-Aktion. Das erzeugt ein Dokument des Inventars, keine Datenbanksicherung. Wiederherstellbare Sicherungen erklärt [Datensicherung](Backup-and-Restore-DE).

**Warum wurde nichts bestellt?** Prüfe Automatikschalter, Ziel, wirksame Artikel-/Gruppenregel, Minimum, feste Menge und Sperre. Gleichheit mit dem Minimum ist kein Unterschreiten. Ein gruppiertes Produkt folgt seiner Gruppe. Eine geerbte feste Regel mit leerer Listenmenge braucht eine eigene konfigurierte Menge.

**Erhöht Einkaufen den Bestand?** Nein. Buche die Waren beim Einräumen ins Inventar.

**Löscht das Entfernen eines Inventareintrags das Produkt?** Nein. Der wiederverwendbare Produkteintrag bleibt erhalten. Auch das Auflösen einer Gruppe behält Mitglieder und Bestände.

**Kann ich Kategorien und Labels verwenden?** Ja. Inventarkategorien können Produktvorgaben übernehmen oder nur in dieser Liste abweichen. Labels liefern weitere Eigenschaften. Siehe [Kategorien](Categories-DE), [Labels](Labels-DE) und das [Beispiel](Categories-and-Labels-Example-DE).

**Können Buchungen, Scans und Nachbestellungen mein Skript aufrufen?** Ja. [Skript-Anbindung](Script-Connection-DE) erklärt die Listenzuordnung, Ereignisse, Variablen sowie Benachrichtigungs- und Sprachausgabebeispiele.

**Warum fehlt das Inventar unter Benachrichtigungen → Listen zuordnen?** Zentrale Listenbenachrichtigungen unterstützen derzeit Einkauf, Bring! und To-do, nicht Inventar. Verwende die Skript-Anbindung für Bestands-/Scannerfeedback. [Entity-Verlauf](Entity-History-DE) ist wiederum ein eigener Bereich und kein Produktbestand.
