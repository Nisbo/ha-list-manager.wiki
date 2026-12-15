# Chips, Gerichte und Rezepte

[English](Chips-Dishes-and-Recipes) · **Deutsch**

[Startseite](Home-DE) · [Einkaufslisten](Shopping-Lists-DE) · [Inventar](Inventory-DE) · [To-do-Listen](To-do-Lists-DE)

Diese Abkürzungen erfüllen unterschiedliche Aufgaben: **Chips** fügen häufig verwendete Artikel hinzu, **Aufgabenvorlagen** legen Aufgaben an und **Gerichte/Rezepte** können mehrere Einkaufszutaten ergänzen. Sie buchen den Einkauf nicht automatisch ins Inventar.

Normale angemeldete Benutzer können diese Abkürzungen in den Karten verwenden und Chips beziehungsweise Vorlagen für die **aktuelle Liste** speichern. Admins verwalten gemeinsame Definitionen und konfigurieren, welche Inhalte eine Liste anbietet. Siehe [Berechtigungen](Backend-Settings-DE).

## Artikel-Chips

Öffne als Administrator **Chips & Vorlagen**. Wähle allgemeine Artikel, Einkauf, Inventar oder Spezifisch und lege einen Chip an.

| Backend-Option | Bedeutung |
| --- | --- |
| Name | Der feste sichtbare Name des Chips. |
| Produktverknüpfung | Optional. Suche das genaue Produkt nach Name, Marke/Packungsmenge/EAN und wähle es aus. Entferne die Verknüpfung für einen freien Artikelnamen. |
| Bereich | Allgemeine Artikel für Einkauf und Inventar, ein Einkaufs-/Inventartyp oder eine einzelne Liste. |
| Farbe | Optional; Standardfarbe verwenden entfernt die eigene Farbvorgabe. |

Zum Beispiel kann **Milch fürs Mittagessen** das genaue Produkt Milch verknüpfen, auch wenn andere Produkte ähnlich heißen. Ohne Produktverknüpfung wird der Chip-Name als freier Text ergänzt. Verknüpfte Produkte liefern ihre aktuellen Produkt- und Kategorieangaben; freie Namen verwenden verfügbare automatische Kategorieregeln.

Listen steuern, ob allgemeine und typbezogene Chips verfügbar sind. Gleichnamige Chips verwenden **Allgemein → Listentyp → Diese Liste**, mit steigender Priorität nach rechts. Führt eine Bereichsänderung zu einem Konflikt mit einem vorhandenen Chip, wird eine Entscheidung zum Ersetzen angeboten. Beim Ersetzen wird die Definition im Zielbereich gelöscht; prüfe dies vor dem Bestätigen.

Die Kartenoptionen steuern Sichtbarkeit, Position, Filter, Auswahlfenster, Kategoriegruppierung und optionale Bestätigungen. In der Inventarkarte zählt der aktuelle Buchungsmodus: Ein Chip bedeutet nicht immer Einlagern. Die Markierung Wichtig kann listenspezifisch sein, ohne die zugrunde liegende gemeinsame Definition zu verändern.

**Browser-Schnelleingaben sind etwas anderes.** Manche Karten merken sich lokal eingegebene Namen als Browser-Chips; Backend-Definitionen sind dagegen gemeinsame Daten. Ein Browser-Chip ist weder ein dauerhaftes Produkt noch eine Backend-Definition. Die Einkaufskarte kann zusätzlich Browser-Chips für Datenbankprodukte erzeugen. Diese ersetzen die Produktdatenbank nicht.

### Chip-Darstellung und eingeklappte Bereiche

Seit **1.1.0** gilt die **Chip-Schriftgröße** auch im Auswahlpopup. Bereits gelistete Chips oder Vorlagen lassen sich anzeigen, abblenden oder ausblenden. Abgeblendete Chips bleiben bedienbar. In der Einkaufsliste und bei Aufgaben zählen offene Einträge. Im Inventar zählt auch ein Eintrag mit Bestand null. Produktchips werden an ihrer Produktverknüpfung erkannt, Freitextchips und Vorlagen am vollständigen Namen.

Seit **1.1.0** klappst du Schnellbereiche getrennt über ihre Überschrift ein und aus. Der Browser merkt sich den Zustand. Die Suche öffnet Bereiche mit Treffern vorübergehend und findet gespeicherte Schnellfilter auch nach Namen.

![Diagramm zu Chip-Quellen und Kartenoptionen für einfache und kategorisierte Schnelleingaben](images/de/schnelleingaben-chips.png)

[Bearbeitbare SVG-Vorlage](https://raw.githubusercontent.com/wiki/Nisbo/ha-list-manager/images/de/schnelleingaben-chips.svg)

### Kategorieregeln als Schnelleingaben

Ab **1.2.0b1** bietet die Einkaufskarte beim Tippen exakte Namen aus den Kategorieregeln der Liste an, wenn **Tippvorschläge anzeigen** aktiv ist. Wähle einen Vorschlag aus einer Regel, um den Namen mit der passenden Kategorie hinzuzufügen. Das funktioniert auch mit Regeln, die aus der ursprünglichen Karte übernommen wurden.

Wähle im Karteneditor unter **Darstellung der Kategoriechips** eine gruppierte Darstellung und aktiviere **Namen aus Kategorieregeln als Chips anzeigen**. Die Chip-Option ist standardmäßig aus. Eine exakte Regel wie `Pizza` kann an beiden Stellen erscheinen. Platzhalterregeln wie `Pizza*` werden beim Abgleich von Artikelnamen angewendet. Über **Als wichtig markieren** kannst du den Regelchip für diese Liste in die Gruppe **Wichtig** aufnehmen. [Automatische Namensregeln](Categories-DE#automatische-namensregeln)

![Diagramm zu Produktvorschlägen und konkreten Regelnamen im Artikelfeld](images/de/tippvorschlaege-artikelfeld.png)

[Bearbeitbare SVG-Vorlage](https://raw.githubusercontent.com/wiki/Nisbo/ha-list-manager/images/de/tippvorschlaege-artikelfeld.svg)

### Einkaufschips per Langklick verwalten

Ab **1.2.0b1** zeigt ein Langklick auf einen Chip in der Einkaufskarte oder im Auswahlfenster seine Herkunft und die verfügbaren Aktionen. Das Menü funktioniert auch für verknüpfte Bring!-Listen.

| Herkunft | Bearbeitung |
| --- | --- |
| Gespeicherter Chip | Admins öffnen den vorhandenen Chip-Editor für Name, Farbe, Produktverknüpfung und Geltungsbereich. |
| Produkt-Kategoriezuordnung | Admins können die Produktkategorie für diese Liste ändern oder die Schnelleingabe als Produktchip mit eigenem Namen speichern. Der Kategoriedialog zeigt die Herkunft der aktuellen Zuordnung und eine Vorschau, sobald du **Standardzuordnung verwenden** auswählst. |
| Kategorieregel | Admins können den Regeltext bearbeiten oder den Regelnamen als eigenen Chip speichern. Ein Sternchen im Regeltext löst einen Hinweis aus, dass der automatische Chip beim Speichern der Regel verschwindet. |
| Browserchip | Angemeldete Benutzer können den Chip im aktuellen Browser umbenennen. |

Beim Übernehmen eines automatischen Chips ist die aktuelle Liste im vorhandenen Editor vorausgewählt. Ein gespeicherter Chip mit derselben Produktverknüpfung hat Vorrang vor dem automatischen Produktchip. Bei gleichem Namen übernimmt ein gespeicherter Regelchip den Platz des automatischen Chips. Die Regel ordnet passende Namen weiterhin der Kategorie zu.

Automatische Produktchips zeigen den Produktnamen in der ersten Zeile. Marke und Packungsmenge stehen im Chip und in seinen Dialogen kleiner darunter, wenn die jeweiligen Kartenoptionen aktiv sind.

### Einkaufschips für eine Liste aus- und wiedereinblenden

Ab **1.2.0b1** können Admins für gespeicherte Chips und automatische Produkt- oder Regelchips im Langklick-Menü **Chip ausblenden** wählen. Prüfe in der Bestätigung den Chipnamen und die Liste. Der Chip verschwindet für diese Liste geräteübergreifend aus den Schnelleingaben und dem Auswahlfenster. Seine ID ist mit der Liste gespeichert, sodass die Ausblendung auch nach einer Umbenennung gilt.

Öffne zum Wiedereinblenden **Schnelleingaben und To-do-Vorlagen → Spezifisch**, wähle die Liste und gehe zu **Ausgeblendete Chips**. Wähle **Wiedereinblenden** und bestätige. Browserchips haben im Langklick-Menü ihre eigene Aktion **Chip löschen**.

### Einen Chip aus einem Artikel erstellen

Öffne in der Einkaufslisten- oder Inventarkarte einen vorhandenen Artikel und wähle im Drei-Punkte-Menü **Artikelaktionen → Chip für diese Liste erstellen**. Bestätige Name und Liste. Der Chip gehört zu **dieser Liste**, ist für deren Benutzer gemeinsam verfügbar und behält einen vorhandenen Produktbezug. Gibt es in dieser Liste bereits einen gleichnamigen Chip, bleibt dieser erhalten; es entsteht keine Dublette.

Die Abkürzung ist für normale Benutzer und Admins verfügbar. Sie ergänzt keinen weiteren Artikel, legt kein Produkt an und bucht keinen Bestand. Verwende den neuen Chip später bei Bedarf. Siehe das [Beispiel zu Artikelaktionen](Shopping-Lists-DE#artikelaktionen). Farbe, gemeinsame Bereiche und weitere Definitionseinstellungen bearbeitest du im Verwaltungseditor.

## Aufgabenvorlagen

To-do-Vorlagen sind eine eigene Art. Sie gelten für alle To-do-Listen oder für eine einzelne Aufgabenliste. Allgemeine Artikel-Chips werden bei To-do nicht angezeigt. Eine Vorlage lässt sich nicht in den Bereich der Einkaufs-/Inventar-Chips verschieben.

Normale Benutzer können eine vorhandene Aufgabe nur für die aktuelle Liste als Vorlage speichern. Administratoren können Vorlagen auch für alle To-do-Listen anlegen.

Der nur für Admins zugängliche Backend-Editor unterstützt Aufgabenname, Beschreibung, Kategorie, Labels, relative erste Fälligkeit, Intervall, Symbol/Farbe sowie direktes Hinzufügen oder vorherige Prüfung. Siehe die vollständige Anleitung zu [To-do-Vorlagen](To-do-Lists-DE) und den gesamten Dialog dort.

![Vollständige Rauchmelder-Vorlage mit Fälligkeit am Tag des Anklickens, Sechs-Monats-Intervall und vorherigem Bearbeiten](images/de/backend-todo-template-b7.jpg)

Seit **1.1.0** kannst du beim Umbenennen eines Produkts auch verknüpfte Chips umbenennen, die noch den alten Produktnamen tragen. Die Rückfrage beim Speichern bietet das Umbenennen, das Speichern nur des Produkts und die Rückkehr zur Bearbeitung. Eigene Chipnamen bleiben erhalten.

## Gerichte

Öffne als Administrator **Gerichte** und lege eine benannte Zutatenliste an. Wähle optional eine Farbe. Ergänze Zutaten als genaue Produktverknüpfungen oder freie Artikel. Stelle die **Anzahl** je Zutat ein: Gemeint sind ganze Produkteinheiten, kein Packungsgewicht.

![Vollständiger Gerichtseditor mit neutralem Zutatenbeispiel](images/de/dish-editor.png)

| Bedienelement | Wirkung |
| --- | --- |
| Produkt hinzufügen | Öffnet die Produktsuche. Die Zutat behält ihren Produktbezug und verwendet beim Hinzufügen die aktuelle Produktidentität und Kategorie. |
| Freien Artikel hinzufügen | Ergänzt einen bearbeitbaren Zutatennamen und eine Anzahl. Normale Namensregeln können die Kategorie zuweisen. |
| Zutat entfernen | Entfernt die Zeile aus dem Gerichtsentwurf. |
| Mehrere freie Zutaten eingeben | Eine pro Zeile, optional mit Anzahl in Klammern, zum Beispiel `Tomaten (2)`. Übernimm die Zeilen oder speichere, um noch nicht übernommene Zeilen mit einzubeziehen. |
| Speichern | Speichert die gemeinsame Gerichtsdefinition; es werden noch keine Einkaufsartikel ergänzt. |

Aktiviere Gerichte getrennt für jede gewünschte **lokale Einkaufsliste**. Beim Verwenden eines Gerichts öffnet die Einkaufskarte normalerweise eine Zutatenprüfung. Dort kannst du Zutaten wählen, Anzahlen ändern und Kategorien prüfen. Passende vorhandene Einträge können unter Beibehaltung ihrer aktuellen Kategorie erhöht werden. Die Kategorieauswahl solcher Zeilen kann deshalb gesperrt sein.

Die Kartenkonfiguration kann die Bestätigung ausschalten und alle Zutaten direkt hinzufügen. Ein Gericht erneut zu verwenden kann vorhandene Einkaufsmengen erhöhen. Der Vorgang stellt nicht lediglich sicher, dass jede Zutat einmal existiert.

Beispiel für mehrere Zutaten:

```text
Tomaten (2)
Zwiebeln
Knoblauch
```

Das bedeutet zwei Einheiten Tomaten sowie jeweils eine Einheit Zwiebeln und Knoblauch. Daraus werden keine Packungsgrößen abgeleitet. Speichere das Gericht, aktiviere es für Einkauf und verwende es anschließend bewusst, um die ausgewählten Zutaten hinzuzufügen.

Ein bearbeitbares Zutaten-Kategoriefeld bietet den bisherigen Ausklappbutton und einen Rasterbutton für das [Kategorie-Chip-Popup](Categories-DE#eine-kategorie-beim-eintrag-auswählen). Die Kategorieauswahl ändert nur die aktuelle Zutatenprüfung; sie fügt die Zutaten noch nicht hinzu und verändert keine Anzahl. Gesperrte Kategorien bleiben gesperrt. Dieselben Bedienelemente stehen in der Tandoor-Zutatenprüfung zur Verfügung.

## Tandoor-Rezepte

Tandoor ist eine externe Rezeptquelle und getrennt von den gemeinsamen Gerichtsdefinitionen. Konfiguriere als Administrator Adresse und API-Token unter [Backend-Einstellungen](Backend-Settings-DE), teste die Verbindung und speichere. Aktiviere die Funktion danach je gewünschter **lokaler Einkaufsliste**.

| Listenoption | Was voreingestellt wird |
| --- | --- |
| Tandoor verwenden | Aktiviert den Rezeptablauf für diese Liste. |
| Zutaten standardmäßig durchsuchen | Anfangszustand der entsprechenden Checkbox in der Rezeptsuche. |
| Treffergrenze | 10, 25, 50 oder 100 Rezepte je Suche. |
| Kleine Rezeptmengen nicht vorauswählen | Anfängliche Auswahlhilfe für Zutaten mit kleinen Einheiten; die Zutaten werden nicht gelöscht. |
| Weitere ausgeschlossene Einheiten | Durch Kommas getrennte Ergänzungen zu den eingebauten kleinen Einheiten, unabhängig von Groß-/Kleinschreibung. |

Wähle in der Karte ein Kochbuch oder suche nach verfügbaren Rezepten. Öffne ein Rezept und prüfe seine Zutaten. Liefert das Rezept eine Portionszahl, kann die Karte Mengen für die ausgewählten Portionen skalieren. Prüfe vorgeschlagene Produktbezüge, Umrechnungen von Menge und Anzahl sowie Kategorien vor dem Hinzufügen.

Eine freie Zutat mit Mengenangabe kann als ein Eintrag mit Messangaben ergänzt werden. Bei einem ausgewählten Produkt mit erkennbarer Packungsgröße kann eine Packungsanzahl berechnet werden. Fehlende oder unvereinbare Angaben rechtfertigen keine erfundene Packungsgröße. Prüfe das Ergebnis besonders bei loser Ware und eigenen Einheiten.

Nur die ausgewählten Zutaten werden übertragen. Dadurch ändert sich die Einkaufsliste, nicht der Vorratsbestand. Die Änderungen können Benachrichtigungen und Skripte auslösen. Ein Rezept verspricht nicht, dass jede seiner Zutaten bereits in der Produktdatenbank existiert.

Gerichte und Tandoor werden derzeit nicht bei Bring!-Verknüpfungen oder To-do-Listen angeboten. Artikel-Chips im Inventar funktionieren unabhängig von diesen Rezeptabkürzungen.

### Tandoor-Kochbuchkarte

![Tandoor-Übersicht mit Kochbüchern und Rezepten](images/en/tandoor-overview.png)

Seit **1.1.0** kannst du deine verknüpften Kochbücher in der Dashboard-Karte **Tandoor** öffnen. Die Kochmütze vergrößert die Karte im Dashboard, der Titel klappt sie ein und der Vollbildbutton nutzt den ganzen Bildschirm. Eine Home-Assistant-**Panelansicht** gibt der Karte die volle Seitenbreite.

Suche nach Rezeptnamen und beziehe bei Bedarf Zutaten oder Zubereitungstexte ein. Im Rezept kannst du die Portionenzahl ändern, Zutaten und Schritte abhaken oder ausgewählte Zutaten an eine lokale Einkaufsliste mit aktivierter Tandoor-Funktion senden. Zum Lesen und Kochen kannst du die Karte auch ohne Einkaufsliste verwenden.

**Lesestand in diesem Browser merken** speichert Kochbuch, Suche, geöffnetes Rezept, Portionen, Häkchen und die Scrollposition in der Übersicht und im geöffneten Rezept. Für unabhängige Positionen mehrerer Tandoor-Karten kannst du eigene **Karten-IDs** vergeben.

**Weiter:** [Einkaufslisten](Shopping-Lists-DE) · [Backend-Einstellungen](Backend-Settings-DE) · [Kategorien](Categories-DE).
