# Einkaufslisten

[English](Shopping-Lists) · **Deutsch**

[Startseite](Home-DE) · [Schnellstart](Quick-Start-DE) · [Produkte](Products-DE) · [Inventar](Inventory-DE)

Eine Einkaufsliste erfasst, **was du kaufen möchtest**. Sie enthält wiederverwendbare Produkte und freie Artikel. Ihre Einkaufsmengen sind vom Inventarbestand unabhängig: Milch als gekauft zu markieren lagert sie nicht in Vorrat ein.

Diese Anleitung verwendet **Einkauf** als Beispiel. Die Screenshots zeigen die deutsche Oberfläche mit neutralen Beispieldaten. Die Bananen-Formulare veranschaulichen Artikel, deren Einkaufsmenge unabhängig vom Inventarbestand gepflegt wird.

Einträge, Kategorien und konfigurierte Chips der ursprünglichen Karte kannst du per [Datenübernahme](Data-Import-DE) behalten. Dabei entsteht eine neue lokale Einkaufsliste, ohne automatisch Produkte anzulegen.

## 1. Backend-Liste anlegen und konfigurieren

Öffne in der Verwaltung **HA List Manager → Listen → Liste anlegen**. Diese Einrichtung braucht einen Administrator. Normale angemeldete Benutzer können Einkäufe in der Karte hinzufügen, bearbeiten und erledigen, Produkte über die Karte speichern oder bearbeiten und ihre weiteren Alltagsaktionen nutzen. Siehe [Berechtigungen](Backend-Settings-DE).

Wähle für eine lokale Liste den Typ **Einkaufsliste**. **Bring!** ist für die Verknüpfung einer vorhandenen Liste aus der offiziellen Bring!-Integration von Home Assistant gedacht; dazu später mehr.

![Vollständiges deutsches Einkaufslistenformular mit Kategorien, Labels, Chips, Gerichten, Rezeptoptionen und unteren Aktionen](images/de/list-capitalization-b11.jpg)

*Das vollständige Formular enthält auch die unteren Aktionen. Beim Bearbeiten gibt es die entsprechenden Einstellungen; der bereits festgelegte Listentyp lässt sich nicht mehr ändern.*

### Optionen der Backend-Liste

| Option | Wirkung |
| --- | --- |
| Name | Gemeinsamer Listenname. Eine Karte kann einen eigenen Anzeigetitel verwenden. |
| Listentyp | Lokale Einkaufsliste oder Bring!, beim Anlegen festgelegt und danach unveränderlich. |
| Symbol | Optionales Listensymbol; ohne Vorgabe gilt das passende Standardsymbol des Listentyps. |
| Ersten Buchstaben freier Einträge großschreiben | Standardmäßig aus. Schreibt einen freien Namen beim Anlegen oder Bearbeiten groß. Das Aktivieren benennt vorhandene Einträge nicht rückwirkend um; verknüpfte Produktnamen bleiben unverändert. |
| Globale Kategorien | Bietet gespeicherte globale Kategorien in dieser Liste an. |
| Kategorien dieses Listentyps | Bietet Einkaufslisten-Kategorien an. Eigene Kategorien dieser Liste bleiben verfügbar. |
| Globale Labels | Bietet globale Labels an. |
| Labels für diesen Listentyp | Bietet Einkaufslisten-Labels an. Eigene Labels dieser Liste bleiben verfügbar. |
| Allgemeine Artikel-Chips | Bietet gemeinsame Schnellaktionen für Einkaufs- und Inventarlisten an. |
| Artikel-Chips dieses Listentyps | Bietet Einkaufslisten-Chips an. Eigene Chips der Liste bleiben verfügbar; To-do-Vorlagen sind ein getrennter Ablauf. |
| Gerichte in dieser Liste verwenden | Bietet zentral gepflegte Gerichte als Zutaten-Schnelleingaben in einer lokalen Einkaufskarte an. |
| Tandoor-Rezepte verwenden | Aktiviert die Rezeptsuche für diese lokale Liste. Adresse und Zugangsdaten werden zentral unter Einstellungen gepflegt. |
| Zutaten standardmäßig durchsuchen | Vorauswahl für die Zutaten-Suchoption in der Rezeptsuche. |
| Maximal angezeigte Rezepte | Begrenzt Suchergebnisse auf 10, 25, 50 oder 100. |
| Kleine Rezeptmengen standardmäßig nicht vorauswählen | Vorauswahl für das anfängliche Ausschließen kleiner Einheiten. Das ist eine Auswahlhilfe, kein automatisches Löschen von Zutaten. |
| Weitere nicht vorausgewählte Einheiten | Zusätzliche kommagetrennte Einheiten; Groß-/Kleinschreibung spielt keine Rolle. Eingebaute kleine Einheiten sind im Formular beschrieben. |

Speichere das Formular. Beim Abschalten von Kategorie- oder Labelbereichen auf einer vorhandenen Liste zeigt die Bestätigung mögliche Auswirkungen: Bestehende Zuordnungen können ersetzt oder entfernt werden. Die gespeicherten Definitionen und Produktvorgaben selbst werden dadurch nicht gelöscht.

### Freie Namen großschreiben

**Ersten Buchstaben freier Einträge großschreiben** ist eine optionale Einstellung der Backend-Liste, **standardmäßig aus**. Beim Anlegen oder Bearbeiten eines freien Eintrags kann `milch` zu **Milch** werden. Die Option gilt für freie Einkaufs-, To-do- und Bring!-Namen beim Anlegen oder Bearbeiten über HA List Manager, einschließlich [Alexa-Eingängen](Alexa-DE) in lokale Einkaufslisten. Für einen Backend-Import muss kein Dashboard geöffnet sein.

Das Aktivieren benennt vorhandene Einträge nicht gesammelt um und ändert keinen Namen eines verknüpften Produkts. Die Option ist von zentralen Open-Food-Facts-Produktnamenvorgaben und Anzeigeeinstellungen einer Karte getrennt. Speichere sie unter **Liste anlegen** oder **Liste bearbeiten**; alle Karten dieser Backend-Liste verwenden dieselbe Einstellung.

### Vorhandene Liste verwalten

Öffne die Liste unter **Listen**. Ihre **Übersicht** zeigt eigene Kategorien, Labels und Chips sowie die Schalter für verfügbare Inhalte. Diese Einstellungen gelten für die Backend-Liste und damit für jede Karte, die sie anzeigt.

Unter **Einträge** kannst du Einkaufsartikel suchen und verwalten. **Eintrag anlegen** öffnet das Backend-Formular. **Liste bearbeiten** führt zur Konfiguration, **Skript-Anbindung** zum optionalen Listenskript.

Für Kategorien und Labels gilt **Global → Einkaufslisten → Diese Liste**, mit zunehmender Priorität nach rechts. Gleichnamige Definitionen werden in der Auswahl zusammengefasst. Geltungsbereiche und dynamische Kategorien erklären [Kategorien](Categories-DE) und [Labels](Labels-DE).

## 2. Dashboard-Karte hinzufügen

Wähle in der Kartenauswahl die **HA-List-Manager-Einkaufskarte** und die gewünschte Liste anhand ihres lesbaren Namens im Entitätsfeld. Eine weitere Karte für Einkauf verwendet dieselben Einträge und erzeugt keine zweite Liste.

Der Karteneditor steuert Darstellung und Alltagsaktionen: Titel/Symbol/Farbe, normale oder große Ansicht, Schrift- und Kategoriegrößen, Mengenposition, Marken-/Packungsanzeige, Verhalten erledigter Einträge und optionale Aktionsbuttons. Das sind **Kartenoptionen**. Welche Kategorien, Labels, Chips und Rezepte verfügbar sind, bestimmt die Backend-Liste.

Labels in einer Karte auszublenden löscht weder Definitionen noch Zuordnungen. Globale Labels in der Backend-Liste abzuschalten verändert dagegen die für diese Liste angebotenen Definitionen.

## 3. Einkaufsartikel hinzufügen, suchen und bearbeiten

Gib einen Namen oder eine EAN ein, wähle bei Bedarf ein passendes Produkt, stelle die Anzahl ein und nutze **Hinzufügen**. Die Suche und der Button im Eingabefeld bieten je nach Kartenoptionen Vorschläge oder Schnelleingaben.

| Ausgangspunkt | Ergebnis |
| --- | --- |
| Bekanntes Produkt auswählen | Fügt einen verknüpften Einkaufsartikel hinzu oder erhöht seine Anzahl. Prüfe eine eventuell angezeigte Mengen-/Dublettenentscheidung. |
| Neuen freien Namen eingeben | Erstellt einen normalen Einkaufsartikel. Ihn als Produkt zu speichern ist eine getrennte Entscheidung. |
| Konfigurierten Artikel-Chip verwenden | Führt dessen Schnellaktion aus. Ein Chip kann ein Produkt oder einen freien Namen verwenden. |
| Gericht oder Rezept verwenden | Kann mehrere ausgewählte Zutaten hinzufügen. Prüfe vorher Auswahl und Mengen. |

Erfolgreiches Hinzufügen oder Erhöhen der Anzahl zeigt eine passende Bestätigung und ersetzt eine ältere Entfernen-Meldung. Das rechte **X** blendet die Meldung aus, ohne die Aktion rückgängig zu machen.

Prüfe bei gleichnamigen Produkten Marke, Packungsmenge und EAN. Ein gleicher Name macht verschiedene Produkte nicht austauschbar. Für wiederkehrende Einkäufe ist die gezielte Produktauswahl zuverlässiger als alle gleichnamigen Einträge als dasselbe Produkt zu behandeln.

Öffne einen Artikel zum Bearbeiten:

![Vollständiger kompakter Einkaufsartikeldialog mit Schnellaktionen und getrennt einklappbarer Kategorie und Labels](images/de/shopping-editor-b9.jpg)

*Die Symbolleiste unter dem Titel führt direkt zu Kategorie, Labels und Artikelaktionen. Kategorie und Labels sind getrennt einklappbare Bereiche; das Drei-Punkte-Menü Artikelaktionen bleibt neben Schließen erreichbar.*

Du öffnest oder schließt jeden Bereich über seine Überschrift. Der Browser merkt sich beide Zustände getrennt für diese Karte und diesen Benutzer. Geschlossene Überschriften zeigen weiterhin die gewählte Kategorie beziehungsweise die Anzahl der Labels. Die Schnellbuttons ändern Kategorie oder Labels auch bei geschlossenem Bereich; Entwurfswerte und Änderungsüberwachung bleiben aktiv. Wichtige Hinweise zu Produktzuordnungen und vorgemerkte Ergänzungen/Entfernungen bleiben außerhalb der eingeklappten Felder sichtbar. Der Hinweis, einen freien Artikel zuerst als Produkt zu speichern, klappt mit seinem Bereich ein. Diese kompakte Bearbeitung gibt es auch für Bring!-Artikel.

**Schnellleiste beim Bearbeiten anzeigen** im nativen Karteneditor ist standardmäßig eingeschaltet. In einer lokalen Einkaufsliste öffnen die Symbole Kategorieauswahl, Labelauswahl, das Hinzufügen zu einer anderen Liste und die Chip-Erstellung; Admins sehen zusätzlich die Kategoriezuordnung. Die bisherigen Berechtigungen und Bestätigungen gelten weiterhin. Ohne Schnellleiste bleiben die Felder und das Drei-Punkte-Menü erreichbar. Bring!-Listen bieten die Schnellaktionssymbole für **Kategorie** und **Labels**; die Produktbearbeitung bleibt im Formular erreichbar.

Am großen Bildschirm stehen Anzahl, Plus-/Minusbuttons und Packungsmenge in einer Zeile. Auf dem Handy teilen sich Anzahl und ihre Buttons die erste Zeile; Packungsmenge beziehungsweise Beschreibung stehen darunter. Kategorie- und Labelfelder verwenden dasselbe Layout über die volle Breite.

![Vollständiger mobiler Einkaufsartikeldialog mit Anzahl und Plus-/Minusbuttons über der Packungsmenge](images/de/shopping-editor-mobile-b8.jpg)

*Der noch nicht gespeicherte Entwurf fordert drei Einheiten Milch mit je 1 l Packungsmenge an.*

Beim Bearbeiten eines vorhandenen Artikels erscheint **Noch nicht gespeichert**, sobald gespeicherte Angaben verändert wurden. **Abbrechen** oder Schließen fragt dann nach dem Verwerfen. Brichst du diese Rückfrage ab, bleiben Formular und aktuelle Position erhalten; **Speichern** übernimmt die Änderungen. Dieser Schutz und die angepassten Felder gelten auch beim Bearbeiten von Bring!-Artikeln.

Der **Tipp-/Handbutton** im Kategorie- oder Labelfeld öffnet die Ausklappliste, der **Rasterbutton** das zugehörige Chip-Popup. Eine Kategorie wählst du direkt; bei Labels kannst du mehrere Chips auswählen und **Auswahl übernehmen** verwenden. Speichere anschließend das Artikelformular. **Abbrechen** im Popup beziehungsweise im übergeordneten Formular verwirft den jeweiligen Entwurf. Siehe [Kategorien](Categories-DE#eine-kategorie-beim-eintrag-auswählen) und [Labels](Labels-DE#labels-zuweisen).

### Artikelaktionen

Öffne in einer lokalen Einkaufsliste den Bearbeitungsdialog eines vorhandenen Artikels und sein Drei-Punkte-Menü **Artikelaktionen** oder das entsprechende Schnellaktionssymbol. Diese Abkürzungen fragen nach einer Bestätigung, bevor etwas angelegt wird:

| Aktion | Wer kann sie nutzen? | Ergebnis |
| --- | --- | --- |
| Zu anderer Liste hinzufügen … | Normale Benutzer und Admins | Andere aktivierte lokale Einkaufsliste und Anzahl wählen, zunächst 1. Der gespeicherte Quelleintrag bleibt unverändert. |
| Chip für diese Liste erstellen | Normale Benutzer und Admins | Wiederverwendbare Schnelleingabe für die aktuelle Liste speichern. Ein vorhandener gleichnamiger Chip wird weiterverwendet. |
| Kategoriezuordnung erstellen | Admins | Genaue Namensregel in der aktuellen Liste für die ausgewählte gespeicherte Kategorie anlegen. Allgemein und dynamische Kategorien sind dafür nicht geeignet. |

Beispielsweise kannst du **1 × Milch** vom Wocheneinkauf zu einer getrennten Einkaufsliste für eine Feier hinzufügen. Das ist eine zusätzliche Anforderung. Der ursprüngliche Artikel wird nicht verschoben und Inventarbestand wird nicht verändert. Speichere offene Änderungen am Quelleintrag vor dem Senden.

![Vollständiger deutscher Dialog zum Hinzufügen zu einer anderen Liste mit Ziel, Anzahl und Bestätigung](images/de/item-send-b6.jpg)

Der Browser merkt sich das zuletzt erfolgreich verwendete Ziel für diesen Benutzer und diese Quellliste und wählt es beim nächsten Mal vor, sofern es noch verfügbar ist. Prüfe das Ziel vor dem Senden. Eine erfolgreiche Übertragung erscheint oben im Artikeldialog unter den Schnellbuttons und lässt sich mit **X** ausblenden.

Ziele sind ausschließlich **lokale Einkaufslisten**, keine Bring!-, Inventar- oder To-do-Listen. Gibt es dort bereits dasselbe verknüpfte Produkt mit passender Beschreibung und Angebotsbedingung, kann dessen Anzahl erhöht werden. Ein gleicher Name allein führt unterschiedliche Produkte oder freie Einträge nicht zusammen. Das Ziel verwendet seine eigenen Kategorievorgaben/-regeln und verfügbaren Labels.

Ein Chip oder eine Namensregel legt kein Produkt an und bucht keinen Bestand. [Chips anlegen](Chips-Dishes-and-Recipes-DE#einen-chip-aus-einem-artikel-erstellen) und [Kategorieregeln anlegen](Categories-DE#eine-regel-aus-einem-artikel-erstellen) erklären Geltungsbereich und Dublettenbehandlung. Die Inventarkarte bietet dieselben Aktionen bei gespeicherten einzelnen Produkten. To-do-Vorlagen behalten ihren eigenen Ablauf.

### Kategorie und Labels als Produktvorgabe merken

Das lokale Einkaufsartikelformular bietet zwei getrennte, zunächst ausgeschaltete Optionen für einen mit einem gespeicherten Produkt verknüpften Artikel:

| Option | Was Speichern ändert |
| --- | --- |
| **Für dieses Produkt in dieser Liste als Vorgabe speichern** | Speichert die gewählte dauerhaft angelegte Kategorie als Vorgabe dieses Produkts für diese Einkaufsliste. Ersetzt eine vorhandene Vorgabe dieser Liste; allgemeinere Vorgaben und andere vorhandene Einträge bleiben unverändert. |
| **Labels auch am Produkt speichern** | Ergänzt oder entfernt die in dieser Liste angebotenen Labels am gemeinsamen Produkt und speichert zugleich die eigenen Labels des Artikels. Die Vorschau nennt Ergänzungen/Entfernungen samt Geltungsbereich. |

![Vollständiger Einkaufsartikeldialog mit optionalen Produktvorgaben für Kategorie und Labels sowie Vorschau der Labeländerungen](images/de/shopping-product-defaults-b9.jpg)

Beispiel: Wähle bei einem verknüpften Milchartikel **Getränke** und aktiviere die Kategorieoption. Nach **Speichern** landen spätere Ergänzungen dieses Produkts in dieser Liste unter Getränke. Wählst du später eine andere gespeicherte Kategorie und aktivierst die Option erneut, ersetzt das die Vorgabe dieser Liste. Ohne Häkchen änderst du nur diesen Einkaufsartikel. Eine dynamische Kategorie muss zuerst dauerhaft gespeichert werden; Allgemein ist keine gespeicherte Produktkategorie.

**Produktlabels behalten ihren Geltungsbereich.** Eine hier geänderte globale oder typbezogene Zuordnung kann die Produktvorgaben anderer Listen betreffen. Ein nur für diese Liste angelegtes Label bleibt listenspezifisch. Produktzuordnungen, die durch die Listeneinstellungen ausgeblendet, durch spezifischere Definitionen überlagert oder nur für andere Listen verfügbar sind, bleiben erhalten. Andere vorhandene Einkaufsartikel werden nicht umgeschrieben. Siehe das [Labelbeispiel](Labels-DE#einkaufslabels-am-produkt-speichern).

Beide Checkboxen wirken erst mit **Speichern**, nicht beim Anhaken oder beim Schließen der Auswahl. Ohne verknüpftes gespeichertes Produkt sind sie deaktiviert und erklären die vorherige Übernahme in die Produktdatenbank. Sie legen kein Produkt im Hintergrund an. Bring!- und To-do-Einträge bieten diese Produktvorgaben nicht an.

### Anzahl, Packungsmenge und Beschreibung

| Wert | Beispiel | Bedeutung |
| --- | --- | --- |
| Anzahl | 2 | Wie viele Einheiten du kaufen möchtest. |
| Packungsmenge des Produkts | 250 g | Größe einer gespeicherten Produkteinheit, getrennt von Bestand und Einkaufsanzahl. |
| Menge oder Beschreibung eines freien Artikels | 250 g oder Fürs Frühstück | Eine Mengenangabe oder kurze Notiz für diesen Einkaufsartikel. |
| Inventarbestand | 3 | Anderswo vorrätige Einheiten; dieses Einkaufsformular verändert sie nicht. |

**2 × 250 g sind zwei Einheiten zu je 250 g**, nicht 250 Einkaufsartikel. Erkannte Mengen können eine Gesamtmenge anzeigen. Beliebige Notizen sind keine Packungsgrößen.

Bei verknüpften Produkten stammt die Packungsmenge aus dem Produktdatensatz. Bearbeite das Produkt, wenn diese Angabe falsch ist. Eine andere Einkaufsanzahl ändert die Packungsgröße nicht.

### Eintrag im Backend bearbeiten

Öffne **Listen → Einkauf → Einträge** und wähle einen Artikel oder **Eintrag anlegen**.

![Vollständiges deutsches Backend-Einkaufsformular mit Angebotsbedingung, Anzahl, gespeicherter oder dynamischer Kategorie und Labels](images/de/shopping-backend-item-b7.jpg)

Das lokale Einkaufsformular enthält **Name**, **Nur kaufen, wenn im Angebot**, optionale **Beschreibung**, **Anzahl**, gespeicherte **Kategorie**, einen optionalen **dynamischen Kategorienamen** und **Labels**. Es fragt weder Inventarbestand noch To-do-Wiederholungen ab.

Verwende die Suche nach gespeicherten Kategorien, den Ausklappbutton oder den Rasterbutton für das Chip-Popup. Eine dynamische Kategorie ist ein Name nur für diese Liste. **Dauerhaft speichern** ist eine getrennte Admin-Aktion, wenn sie wiederverwendbar werden soll. Ein Eintrag hat eine wirksame Kategorie und kann mehrere Labels tragen.

Farbige Kategorie- und Labelköpfe erhalten automatisch einen lesbaren hellen oder dunklen Vordergrund. Auch weiße Labels bleiben dadurch lesbar. Siehe [Kopffarben](Categories-DE#kopffarben-und-suchtreffer).

### In zugeklappten Gruppen suchen

**Allgemein → Gruppen bei Suche automatisch öffnen** ist im nativen Karteneditor standardmäßig eingeschaltet. Die Option greift, wenn **Artikel beim Tippen filtern** die Listeneinträge filtert. Produktvorschläge oder das Filtern von Chips allein aktivieren sie nicht.

Suchst du zum Beispiel nach **Milch**, öffnet sich der zuvor zugeklappte Abschnitt **Getränke**, wenn er einen Treffer enthält. Das funktioniert in der Kategorie- und Labelansicht. Beim Leeren des Eingabefelds per X-Button oder Tastatur gilt wieder der vorherige Zustand: Zuvor geschlossene Abschnitte schließen sich wieder, zuvor offene bleiben offen. Die Suche verändert den gespeicherten Browserzustand nicht. Während der vorübergehenden Öffnung bleiben Treffergruppen offen; der gemeinsame Zuklappbutton ist nicht verfügbar.

Schalte **Gruppen bei Suche automatisch öffnen** aus, um Abschnitte auch bei der Suche in ihrem gespeicherten Zustand zu lassen. Der Listenfilter selbst bleibt dabei aktiviert.

## 4. Einkäufe erledigen, Mengen ändern und Einträge entfernen

- Markiere den Artikel nach dem Einkauf über seine Checkbox. Erledigen ist nicht dasselbe wie Löschen und lässt sich durch Wiederöffnen umkehren.
- Plus/Minus verändert die Anzahl. Beim Verringern der letzten Einheit erscheint eine Löschbestätigung, statt unbemerkt einen Eintrag mit Anzahl 0 zu behalten.
- **Aus Liste löschen** entfernt den Einkaufsartikel. Sein gespeichertes Produkt bleibt unter Produkte erhalten.
- **Erledigte Artikel löschen** entfernt nach Bestätigung die erledigten Einträge der Liste, nicht nur die gerade durch eine Suche sichtbaren. Lies die Bestätigung.

Die Karte kann erledigte Einträge ausblenden oder ans Ende verschieben. Wie die Suche mit ausgeblendeten erledigten Einträgen umgeht, ist konfigurierbar. Ein ausgeblendeter Eintrag ist nicht zwangsläufig gelöscht.

**Einkaufen und Einlagern sind getrennte Vorgänge.** Kaufe zwei Milchpackungen, markiere den Einkauf als erledigt und buche sie beim Einräumen anschließend über das Inventar.

### Erledigte Artikel automatisch löschen

Seit **1.1.0** können Admins beim Bearbeiten einer lokalen Einkaufsliste **Erledigte Artikel automatisch löschen** einschalten. Bei Verzögerung null wird ein neu abgehakter Eintrag sofort gelöscht. Mit einer Verzögerung kannst du den Eintrag vorher wieder öffnen und die Löschung aufheben. Die Löschzeitpunkte überstehen HA-Neustarts. Optional fragt die Karte vor dem manuellen Abhaken nach. Bereits erledigte Einträge bleiben beim Einschalten erhalten.

### Artikel manuell sortieren

Seit **1.1.0** kannst du im Karteneditor **Manuell per Drag & Drop** wählen. Die Reihenfolge wird in der lokalen Liste gemeinsam genutzt. Verschiebe den Artikel am Ziehgriff oder mit den Pfeiltasten. Die Einfügelinie zeigt den Zielplatz. Neue Artikel landen am Ende ihrer Kategorie. Verschieben ist innerhalb einer Kategorie möglich. Bei Labelgruppen und Bring!-Listen entfallen die Ziehgriffe.

## 5. Kategorien, Labels und Angebotsbedingung nutzen

Ordne einen Artikel einer Kategorie wie **Obst & Gemüse** zu. Labels wie **Frühstück** oder **Für Gäste** ergänzen Eigenschaften über Kategoriegrenzen hinweg.

### Zwischen Kategorien und Label-Gruppen wechseln

Im Karteneditor gibt es **Allgemein → Umschaltbare Label-Gruppierung**. Standard ist **Deaktiviert**. Mit **Aktiviert – zunächst Kategorien** oder **Aktiviert – zunächst Labels** erscheint ein Gruppierungsbutton in der Optionsleiste. Die Startansicht gilt, bis für diese Karte im aktuellen Browser eine Auswahl gespeichert wurde.

Der Button wechselt die angezeigten Abschnitte zwischen Kategorien und Labels. Ein Einkaufsartikel mit **Frühstück** und **Bio** erscheint unter beiden Labels, jeweils mit deren Symbol und Farbe. Beide Zeilen gehören zum selben Eintrag: Plus/Minus, Bearbeiten, Erledigen und Löschen aktualisieren alle Darstellungen. Die Gesamtzahl zählt jeden Artikel einmal; jede Gruppe hat einen eigenen Zähler. Artikel ohne Labels erscheinen unter **Ohne Label**. Der gemeinsame Auf-/Zuklappbutton wirkt auf die aktuelle Gruppierung; Kategorie- und Label-Abschnitte haben getrennte gespeicherte Zustände.

Die gespeicherte Kategorie bleibt erhalten. PDF und Listenbenachrichtigungen behalten ihre bisherige Ausgabe nach Kategorien. Siehe [Label-Gruppierung](Labels-DE#nach-labels-gruppieren) und das [durchgängige Beispiel](Categories-and-Labels-Example-DE).

Ein neu eingegebener Kategoriename kann eine **dynamische Kategorie dieser Liste** erzeugen. Er wird weder automatisch eine globale Definition noch eine gespeicherte Produktvorgabe. Siehe [Kategorien](Categories-DE).

**Nur kaufen, wenn im Angebot** ist eine separate Checkbox. Sie zeigt die Kennzeichnung **Angebot** hinter dem Namen an und wird von unterstützten Listenbenachrichtigungen und PDF-Ausgaben übernommen. Sie funktioniert auch ohne Labels. Das ist ein Einkaufshinweis: HA List Manager prüft keine Ladenpreise und verhindert nicht, den Artikel trotzdem als gekauft zu markieren.

### Angebotsartikel filtern

Die Optionsleiste der lokalen Einkaufskarte enthält den **Angebotsfilter** mit drei Auswahlmöglichkeiten:

| Auswahl | Anzeige in der Karte |
| --- | --- |
| **Alle Artikel** | Standard: Artikel mit und ohne Angebotsbedingung. |
| **Ohne Angebotsartikel** | Nur Artikel ohne Angebotsbedingung. |
| **Nur Angebotsartikel** | Nur Artikel mit Nur kaufen, wenn im Angebot. |

![Lokale Einkaufskarte mit geöffnetem Angebotsfilter und seinen drei Auswahlmöglichkeiten](images/de/shopping-offer-filter-b9.jpg)

Der Browser merkt sich die Auswahl für den aktuellen Benutzer und die Liste. Suche und Anzeige erledigter Artikel gelten zusätzlich. Der Filter verändert nur die sichtbaren Einträge der Karte; PDF, Listenversand und **Erledigte Einträge löschen** behalten ihr Verhalten für die gesamte Liste. Er entfernt keine ausgeblendeten Artikel und prüft keine aktuellen Ladenangebote. Bring!-Karten zeigen diesen Filter nicht.

Die Auswahl wird auch auf Touchgeräten übernommen. Tippe die gewünschte Menüzeile an, um zwischen allen Artikeln, Artikeln ohne Angebotsbedingung und nur Angebotsartikeln zu wechseln. Eine weitere Bestätigung ist nicht nötig.

Bei Bring!-Listen speichert HA List Manager diese Kennzeichnung als lokale Metadaten. Das bedeutet nicht, dass Bring!s eigene Angebotsmarkierung synchronisiert wird. Dasselbe gilt für lokale Kategorien und Labels von HA List Manager.

## 6. Freien Artikel in der Produktdatenbank behalten

Du kaufst gelegentlich Bananen und möchtest sie unabhängig vom aktuellen Einkaufsartikel als Produkt wiederfinden:

1. Öffne den vorhandenen Einkaufsartikel.
2. Wähle **In Produkt-DB übernehmen**. Gibt es passende Produkte, prüfe sie und verknüpfe das richtige, statt unnötig eine Dublette anzulegen.
3. Prüfe Name, optionale EAN, Marke, Packungsmenge, Bild, Kategorie und Labels. Eine EAN ist für Bananen oder andere manuell gepflegte Produkte **nicht erforderlich**.
4. Wähle bei Bedarf eine gespeicherte Kategorie. Weicht sie von der Eintragskategorie ab, prüfe die Checkbox zum zusätzlichen Verschieben des Einkaufsartikels.
5. Wähle **Produkt anlegen und verknüpfen**. Bei bereits verknüpften Produkten öffnet die Aktion stattdessen die Produktbearbeitung.

![Vollständiger deutscher Produktübernahme-Dialog mit gespeicherter Kategorie und separater Verschiebe-Checkbox](images/de/shopping-product-transfer-b8.jpg)

*Das Beispiel wählt eine gespeicherte listenbezogene Kategorie Obst & Gemüse. Der gelbe Bereich vergleicht Allgemein mit der neuen Produktkategorie. Seine Checkbox ist nicht ausgewählt: Die Produktvorgabe wird gespeichert, ohne diesen Einkaufsartikel zu verschieben. Dasselbe gilt beim Bearbeiten eines bereits verknüpften Produkts.*

Späteres Löschen des Einkaufsartikels entfernt nicht sein Produkt. Der wiederverwendbare Datensatz liegt in der gemeinsamen Produktdatenbank, nicht nur in einem Listeneintrag oder in der Schnelleingabehistorie eines Browsers. Browserlokale Schnelleingaben sind Komfortfunktionen, keine Produktdatensätze.

Seit **1.1.0** kannst du unter **Produktaktionen** im Artikeldialog ein Produkt anlegen oder verknüpfen und optional einen Schnelleingabe-Chip für diese Liste erstellen. Der Bereich merkt sich, ob er aufgeklappt war. Beim Zurückgehen zum Artikeldialog bleiben Fokus und Scrollposition erhalten.

### EAN-Abfrage und dynamische Kategorien

**EAN abfragen** lädt Daten zur Prüfung. Gib einen Zahlencode mit 4–32 Ziffern ein. Prüf- und Suchmeldungen stehen unter dem EAN-Bereich. Kontrolliere das Ergebnis vor dem Speichern; externe Angaben können fehlen oder falsch sein.

Beim Aktualisieren eines verknüpften Produkts bleiben ausgefüllte lokale Felder erhalten, wenn Open Food Facts keinen Wert liefert. Geänderte nicht leere Werte werden getrennt zur Prüfung vor dem Speichern angeboten. Siehe [Externe Produktaktualisierungen prüfen](Products-DE#externe-produktaktualisierungen-prüfen).

Ein dynamischer oder unbekannter Kategoriename wird nicht als gespeicherte Produktvorgabe akzeptiert. Der Dialog zeigt eine Warnung und blockiert das Speichern mit diesem Namen. Lass die Kategorie zuerst durch einen Admin dauerhaft anlegen, wähle eine gespeicherte Kategorie oder leere die Produktkategorie. Das Feld bleibt für die Suche nutzbar.

Die gewählte Produktvorgabe kann global, einkaufslistentypweit oder nur für diese Liste gelten. In diesem Kartendialog verschiebt ausschließlich die Checkbox den aktuellen Einkaufsartikel; andere vorhandene Einträge bleiben unverändert. Die vollständige Übersicht erreichst du über **Kategoriezuordnung → Abweichende Zuordnungen** im Backend. Dessen separater Kategorie-/Produktmanager behält die beabsichtigte Synchronisierung innerhalb der Liste bei. Siehe [Produkte](Products-DE).

## 7. Nachbestellungen aus dem Inventar empfangen

Wähle Einkauf als Ziel in den Nachbestelleinstellungen der **Inventarliste**. Die Einkaufsliste empfängt die erzeugten Einträge; Schwellenwerte und automatische Mengen werden im Inventar konfiguriert.

Beispiel: Milch **2 → 1** entnehmen, Minimum 2 und fortlaufende Nachbestellung aktiviert, sendet **1 × Milch** an Einkauf. Bereits vorhandene Einkaufsmengen werden nicht abgezogen, weil sie für einen anderen Bedarf gedacht sein können.

Bei gruppierten Inventarprodukten wird der **Gruppenname** übertragen; Mitglieder erscheinen als Kaufoptionen. Es ist keine Bestellung der ganzen Menge jeder Variante, und die Einkaufsliste wird nicht zum Gruppenmanager.

Feste Mengen, Sperren, Reset und manuelle Fehlbestandsübertragung erklärt [Inventar](Inventory-DE). Eine übertragene Bestellung als gekauft zu markieren ändert den Inventarbestand nicht und bucht keinen Wareneingang.

## Optional: Alexa-Einträge empfangen

Ein Administrator kann unter **HA List Manager → Alexa** eine vorhandene **Alexa-Devices-Liste** dieser lokalen Einkaufsliste zuordnen; keine zusätzliche Karte ist nötig. **Alexa als Eingang – empfohlen** übernimmt neue Einträge und löscht die Quelle standardmäßig. **Verknüpfte Artikel abgleichen** synchronisiert verknüpfte Status/Löschungen und optional Mengen. **Abgleich mit neuen lokalen Artikeln** sendet zusätzlich künftige neu angelegte offene lokale Einträge an Alexa; ein Moduswechsel sendet keine vorhandenen Artikel.

Zahlwort-Erkennung, Maßeinheiten und genauer Produktabgleich sind optional und zunächst aus. Mit aktivem Produktabgleich kann `zwei Pepsi Lemon Zero` ein eindeutig passendes verknüpftes Produkt um 2 erhöhen, ohne dessen Packungsgröße zu ändern. Erkannte Maßmengen bleiben freie Artikel. Zahlwörter tolerieren Leerzeichen und Bindestriche, etwa `fünf hundert drei und zwanzig Gramm Mehl`. Wiederholte Quellmeldungen übernehmen dieselbe Anzahl nicht nochmals. Aliasse können ausdrücklich ein Produkt wählen oder einen ganzen Namen ersetzen, mit mehreren gesprochenen Ausdrücken pro Ziel. Lies Risikohinweis und Beispiele der Abgleichmodi vor dem Aktivieren.

Der eigene Tab **Test** zeigt Erkennung und mögliche lokale Aktion als Vorschau, ohne Listen zu ändern oder Amazon zu kontaktieren—auch mit ausgewähltem Ziel. **Status** enthält Prüfung vorhandener Einträge, ausgehende Aufträge und letzte 20 Übernahmen. [Alexa](Alexa-DE) und die [Flowdiagramme](Alexa-Flow-DE) erklären Einrichtung, Aliasse und Beispiele.

## 8. Chips, Gerichte und Tandoor-Rezepte

Pflege gemeinsame Schnellaktionen unter **Chips & Vorlagen** und aktiviere die gewünschten Bereiche für die Einkaufsliste. Chiplimit, Filter und Popupoptionen der Karte bestimmen die Darstellung. Der Feldbutton kann zusätzliche Einträge öffnen.

Ab **1.2.0b1** bietet das Artikelfeld neben Produkten auch exakte Namen aus Kategorieregeln an. Aktiviere **Namen aus Kategorieregeln als Chips anzeigen**, um die Namen zusätzlich in den gruppierten Schnelleingaben zu sehen. [Kategorieregeln als Schnelleingaben](Chips-Dishes-and-Recipes-DE#kategorieregeln-als-schnelleingaben)

Bei einer **lokalen Einkaufsliste** bietet **Gerichte** zentral gepflegte Zutatenlisten an. **Tandoor** öffnet die Rezeptsuche mit den zentralen Zugangseinstellungen. Ergebnislimit und anfängliche Zutatenauswahl sind Backend-Optionen; die tatsächliche Rezeptauswahl wird in der Karte geprüft.

Ein Gericht oder Rezept kann mehrere Einträge hinzufügen. Prüfe die Zutatenmengen, damit du nicht eine Rezeptmenge mit der Anzahl zu kaufender Packungen verwechselst. Diese Aktionen verändern die Einkaufsliste, nicht den Vorratsbestand.

[Chips, Gerichte und Rezepte](Chips-Dishes-and-Recipes-DE) erklärt Backend-Felder, Produktverknüpfungen, mehrzeilige Zutaten und die zentrale Tandoor-Einrichtung.

## 9. Bring!-Listen

Richte zuerst die [offizielle Bring!-Integration von Home Assistant](https://www.home-assistant.io/integrations/bring/) ein. Lege anschließend in HA List Manager eine Liste vom Typ **Bring!** an und wähle ihre externe <code>todo.*</code>-Entität aus. Das ist der unterstützte Weg für externe Listen. Eine normale lokale Einkaufsliste braucht keine von Hand eingegebene externe Entitäts-ID.

Die Backend-Detailseite zeigt verbundene Entität, Synchronisationsinformationen und gegebenenfalls den letzten Fehler. **Jetzt synchronisieren** fordert eine Aktualisierung der Quelle an. Änderungen in Bring! hängen von dessen HA-Integration und Cloudverbindung ab und müssen nicht sofort in allen Oberflächen sichtbar sein.

Namen, Mengen-/Detailangaben und Erledigungszustand werden über diese Verbindung synchronisiert. Produktverknüpfungen, Kategorien, Labels und Angebotsmarkierung bleiben lokale HA-List-Manager-Metadaten. Bring!s Kategorien werden nicht auf die Kategorien von HA List Manager abgebildet. Das Entfernen der Verknüpfung löscht weder die externe Bring!-Liste noch ihre Artikel.

Auch bei verknüpften **Bring!**-Listen lassen sich automatische Produkt- und Regelchips über den vorhandenen Editor speichern. Admins können zudem eine vom Listentyp oder global übernommene Kategorie als Produktzuordnung für diese Bring!-Liste auswählen. HA List Manager speichert die Zuordnung und die Chip-Einstellungen. [Einkaufschips per Langklick verwalten](Chips-Dishes-and-Recipes-DE#einkaufschips-per-langklick-verwalten)

### Anzahl und Details teilen sich ein Bring!-Textfeld

HA List Manager stellt sie getrennt dar und setzt sie für Bring! wieder zusammen:

| Bring!-Wert | Anzahl | Menge oder Beschreibung |
| --- | --- | --- |
| 2 | 2 | Leer |
| 250 ml | 1 | 250 ml |
| 2 x 250 ml | 2 | Je Einheit 250 ml |
| Bio, mild | 1 | Bio, mild |
| 2 x Bio, mild | 2 | Bio, mild |

Beim Import werden auch **×** und kompakte Schreibweisen wie **2x250ml** erkannt. **250 ml bedeutet einen Artikel mit dieser Mengenangabe, nicht 250 Artikel.** Prüfe die Bring!-Vorschau im Dialog vor dem Senden.

Lokale Gerichte/Tandoor und Nachbestellziele des Inventars gelten derzeit für **lokale Einkaufslisten**. Nicht jede Funktion einer lokalen Liste ist auch für eine Bring!-Verknüpfung verfügbar.

## 10. Teilen, PDF exportieren oder Skript ausführen

| Funktion | Einrichtung und Verhalten |
| --- | --- |
| Teilen | Aktiviere in der Backend-Verwaltung Benachrichtigungen ein Versandziel und ordne es dieser Liste für manuelles Senden zu. Bei aktiviertem Teilen-Button bietet die Karte diese Ziele an. Der Versand ist eine ausdrückliche Aktion. |
| Automatische Listenbenachrichtigungen | Backend-Zuordnungen sammeln Änderungen oder senden eine vollständige Liste mit eigenen Ereignissen und Wartezeit. Sie sind von der optionalen Skript-Anbindung getrennt. |
| PDF-Export | Aktiviere den PDF-Button im Karteneditor. PDF erscheint im Kopf oder bei schmalen Karten im kompakten Aktionen-Menü. Enthalten sind Kategorien, Einkaufsanzahl, Erledigungsmarkierungen und Angebotsbedingung. |
| Skript-Anbindung | Ein optionales Skript pro Liste mit ausgewählten Artikelereignissen. [Skript-Anbindung](Script-Connection-DE) erklärt Einrichtung, Variablen und Beispiele. |

Das PDF wird aus der **vollständigen Einkaufsliste** einschließlich erledigter Einträge und ihres Zustands erzeugt. Aktuelle Suche oder ausgeblendete erledigte Einträge machen daraus keinen gefilterten Export. Ein PDF ist ein Dokument, keine interaktive synchronisierte Liste oder Datenbanksicherung.

Ohne aktiviertes, für manuelles Senden zugeordnetes Ziel erscheint kein Teilen-Button. Bei schmalen Karten können optionale Kopfaktionen ins Drei-Punkte-Menü wandern.

**Benachrichtigungen unterscheiden sich vom PDF:** Eine vollständige Listenbenachrichtigung enthält nur offene Einträge. Ziele, Formate, automatische Wartezeit und Ereignisse erklärt [Benachrichtigungen](Notifications-DE).

Status- und Fehlermeldungen haben rechts ein **X**. Das Schließen einer Versandbestätigung sendet weder erneut noch macht es den Versand rückgängig. Siehe [Eine Meldung schließen](Concepts-DE#eine-meldung-schließen).

## Artikel per Home-Assistant-Automation hinzufügen

Ab **1.2.0b2** gibt es im Home-Assistant-Automationseditor die Aktion **Artikel zur Einkaufsliste hinzufügen**. Wähle eine aktive Einkaufsliste von HA List Manager und gib den **Artikelnamen** ein. Die **Menge** ist optional und steht standardmäßig auf **1**. Die Aktion unterstützt auch verknüpfte Bring!-Einkaufslisten.

Für YAML findest du die ID unter **HA List Manager → Listen → deine Liste** direkt unter dem Listennamen. Mit **Listen-ID kopieren** übernimmst du sie in `list_id`. Beim Umbenennen der Liste bleibt die ID gleich.

Dieses Beispiel fügt einen Wasserfilter hinzu, sobald ein Binärsensor auf „Ein“ wechselt. Ersetze die Sensor-Entität und die Listen-ID durch deine eigenen Werte.

```yaml
alias: Ersatz-Wasserfilter auf die Einkaufsliste setzen
triggers:
  - trigger: state
    entity_id: binary_sensor.wasserfilterwechsel_faellig
    to: "on"
actions:
  - action: ha_list_manager.add_item
    data:
      list_id: "DEINE_LISTEN_ID"
      item: "Wasserfilter"
```

**Jeder Aufruf fügt die angegebene Menge hinzu.** Ist der passende Artikel schon auf der Liste, erhöht sich seine Menge. Bei genau einem passenden Produktnamen verknüpft die Aktion den Eintrag mit dem Produkt. Gibt es keinen oder mehrere exakte Treffer, verwendet sie Freitext und berücksichtigt beim Anlegen die Kategorieregeln der Liste. Verknüpfte Produkte und gleichnamige Freitext-Einträge werden separat geführt.

## Beispiel: vom gelegentlichen Einkauf zum wiederverwendbaren Produkt

1. Füge **Bananen** mit Anzahl **2** und **250 g** je Einheit hinzu. Die Karte kann insgesamt 500 g anzeigen.
2. Wähle **Obst & Gemüse**, das Label **Frühstück** und bei Bedarf **Nur kaufen, wenn im Angebot**.
3. Speichere den Artikel ohne EAN in der Produktdatenbank. Prüfe gespeicherte Kategorie und separate Verschiebe-Checkbox.
4. Markiere ihn als gekauft und entferne später bei Bedarf den erledigten Einkaufsartikel. Das Produkt bleibt für die nächste Suche erhalten.
5. Führst du ihn auch im Inventar, buche den Einkauf dort getrennt ein.

**Weiter:** [Produkte](Products-DE) · [Inventar](Inventory-DE) · [Kategorien und Labels am Beispiel](Categories-and-Labels-Example-DE) · [Skript-Anbindung](Script-Connection-DE).
