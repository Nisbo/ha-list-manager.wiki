# Kategorien

[English](Categories) · **Deutsch**

[Startseite](Home-DE) · [Grundlagen](Concepts-DE) · [Produkte](Products-DE)

Kategorien gliedern eine Liste in Abschnitte. Jeder Eintrag hat **eine wirksame Kategorie**; Einträge ohne Kategorie erscheinen unter **Allgemein**. Labels ergänzen mehrere Eigenschaften, ohne dafür weitere Kategorieabschnitte anzulegen.

## Den Geltungsbereich wählen

Öffne als **Administrator** den Bereich **Kategorien** in der Verwaltung. Normale angemeldete Benutzer können verfügbare Kategorien in den Karten auswählen oder dynamische Kategorienamen eingeben. Das Anlegen, Ändern und dauerhafte Speichern von Kategoriedefinitionen gehört zur Admin-Verwaltung. Siehe [Berechtigungen](Backend-Settings-DE).

![Kategorienverwaltung mit Tabs für gespeicherte Geltungsbereiche und dynamische Kategorien](images/de/category-scopes.png)

| Tab | Geltungsbereich | Wo verfügbar? |
| --- | --- | --- |
| Global | Global | Listen, die globale Kategorien aktivieren. |
| Einkaufsliste | Listentyp Einkauf | Einkaufslisten, die Typ-Kategorien aktivieren. |
| Inventar | Listentyp Inventar | Inventarlisten, die Typ-Kategorien aktivieren. |
| To-do | Listentyp Aufgaben | Aufgabenlisten, die Typ-Kategorien aktivieren. |
| Spezifisch | Diese Liste | Die ausgewählte einzelne Liste. |
| Dynamisch | Dynamische Namen | Nicht dauerhaft gespeicherte Kategorienamen bei Einträgen ihrer Herkunftsliste. |

Wähle zum Anlegen einer gespeicherten Kategorie den passenden Geltungsbereich und **Kategorie anlegen**. Gib einen Namen ein und wähle bei Bedarf Symbol, Farbe, Position und Regeln für automatische Zuordnungen. Speichere die Kategorie. Ein Name allein reicht aus; Zuordnungsregeln sind optional.

## Priorität und gleiche Namen

**Global → Listentyp → Diese Liste**

Die Priorität steigt nach rechts. Gleichnamige Kategorien werden in der Auswahl zusammengefasst. Die spezifischste verfügbare Definition liefert die wirksame Kategorie einschließlich Symbol und Farbe.

| Verfügbare Definitionen mit dem Namen Getränke | In Einkauf verwendete Definition |
| --- | --- |
| Nur Global | Globale Kategorie Getränke |
| Global und Listentyp Einkauf | Getränke für den Listentyp Einkauf |
| Global, Listentyp Einkauf und speziell für Einkauf | Getränke dieser einzelnen Liste |

Die allgemeineren Definitionen werden dadurch nicht gelöscht. Andere Listen verwenden weiterhin die für sie verfügbaren Definitionen. Die Listeneinstellungen bestimmen, ob globale und typbezogene Kategorien teilnehmen; deaktivierte Geltungsbereiche sind dort keine zusätzlichen Auswahlmöglichkeiten.

Diese Priorität gilt auch bei Produktvorgaben: Eine spezifischere Produktzuordnung kann einen anderen Kategorienamen auswählen. Siehe [Produktkategorien als Vorgabe](Products-DE#produktkategorien-als-vorgabe).

## Eine Kategorie beim Eintrag auswählen

Die Kategoriesuchfelder der drei Listenkarten und der Verwaltung enthalten **zwei Buttons**:

| Button | Geöffnete Auswahl |
| --- | --- |
| Tipp-/Handsymbol | Die bisherige Ausklappliste, auch ohne Suchbegriff. Dabei wird die Bildschirmtastatur geschlossen. |
| Rastersymbol | Ein eigenes Popup mit durchsuchbaren Kategorie-Chips. |

Du kannst weiterhin direkt in das Feld tippen. Die Einträge zeigen bei entsprechender Konfiguration Symbol, Farbe und Geltungsbereich. Das Popup verwendet dieselben verfügbaren Definitionen wie das Feld; Listeneinstellungen und Kategoriepriorität gelten unverändert.

![Vollständiger Einkaufsartikeldialog mit beiden Buttons direkt im Kategorie- und Labelsuchfeld](images/de/shopping-product-defaults-b9.jpg)

Wähle im Popup **eine Kategorie**, um zum offenen Formular zurückzukehren. **Abbrechen** behält dessen vorherige Kategorie. Das übergeordnete Formular ist weiterhin ein ungespeicherter Entwurf: Erst sein **Speichern** übernimmt die Änderung; das Abbrechen dieses Formulars verwirft sie.

![Durchsuchbares Kategorie-Chip-Popup mit Allgemein, gespeicherten Kategorien und einer dynamischen Kategorie](images/de/category-picker-b7.jpg)

Wo angeboten, entfernt **Allgemein** die Kategorie des Eintrags und **Produktvorgabe verwenden** stellt beim Inventareintrag die Vererbung wieder her. Vorhandene dynamische Kategorien können im Popup der Listenkarten erscheinen. Einen neuen dynamischen Namen gibst du im ursprünglichen Kategoriefeld ein; ein Popup-Chip legt keine dauerhafte Definition an.

In den Bearbeitungsdialogen von Einkaufslisten-, Inventar- und To-do-Karte sind **Kategorie** und **Labels** getrennt einklappbar. Die Überschrift zeigt die aktuelle Kategorie beziehungsweise Labelanzahl. Ein Klick darauf öffnet oder schließt nur den Bereich. Der Browser merkt sich beide Zustände für Karte und Benutzer. Die Schnellbuttons öffnen die Auswahl auch bei geschlossenem Bereich; der Entwurf bleibt erhalten.

Die Auswahl für Produktvorgaben akzeptiert nur gespeicherte Kategorien; die Einzelheiten stehen weiter unten.

## Kopffarben und Suchtreffer

Einkaufslisten-, Inventar- und To-do-Karte wählen einen lesbaren schwarzen oder weißen Vordergrund für farbige Kategorie- und Labelköpfe. Eine weiße Kategorie bleibt weiß und erhält dunkle Schrift und Symbole. Das schließt Datum, Zähler, Warnung und Aufklapppfeil ein und verändert weder gespeicherte Farbe noch Layout.

Die Kartenoption **Gruppen bei Suche automatisch öffnen** ist standardmäßig eingeschaltet. Wenn die Eingabe Listeneinträge filtert, öffnen sich Trefferabschnitte vorübergehend. Nach dem Leeren der Suche gilt wieder ihr vorheriger Auf-/Zuklappzustand. Siehe die Suchanleitungen für [Einkauf](Shopping-Lists-DE#in-zugeklappten-gruppen-suchen), [Inventar](Inventory-DE#in-zugeklappten-gruppen-suchen) oder [To-do](To-do-Lists-DE#in-zugeklappten-gruppen-suchen).

## Dynamische Kategorien

Eine dynamische Kategorie ist ein bei Einträgen gespeicherter Name ohne eigene gespeicherte Kategoriedefinition. Gib zum Beispiel bei einem Einkaufsartikel **Wochenendgrillen** ein, um ihn für diesen Anlass zu gruppieren.

```mermaid
flowchart TD
    A[Kategorienamen bei einem Eintrag eingeben] --> B{Gespeicherte Kategorie verfügbar?}
    B -->|Ja: auswählen| C[Gespeicherte Kategorie verwenden]
    B -->|Nein: neuen Namen verwenden| D[Dynamische Kategorie in dieser Liste]
    D --> E[Einträge erscheinen gemeinsam unter diesem Namen]
    D --> F[Kategorien: Tab Dynamisch]
    F -->|Dauerhaft übernehmen| G[Gespeicherte Kategoriedefinition]
    G --> H[Für Produktkategorien als Vorgabe verfügbar]
```

Dynamische Namen gehören zu ihrer Herkunftsliste. Sie werden aus den Einträgen abgeleitet und sind daher keine dauerhaften Definitionen, die unabhängig davon erhalten bleiben, ob noch ein Eintrag diesen Namen verwendet.

![Dynamische Kategorien mit Herkunftslisten und Aktionen zur dauerhaften Übernahme](images/de/dynamic-categories.png)

*Unter Kategorien → Dynamisch kann ein Administrator Dauerhaft übernehmen wählen, wenn die Kategorie wiederverwendbar werden soll. Prüfe im folgenden Formular den Geltungsbereich vor dem Speichern.*

Wird unter **In Produkt-DB übernehmen** eine dynamische Kategorie ausgewählt oder eingegeben, erscheint eine Warnung. Die Übernahme lässt sich mit diesem noch nicht dauerhaft angelegten Namen nicht als Produktvorgabe speichern. Lass die Kategorie zuerst dauerhaft anlegen, wähle eine andere gespeicherte Kategorie oder lasse die Produktkategorie leer. Das Kategoriefeld bleibt für die Suche verwendbar.

## Kategorie und Produktvorgabe

| Auswahl | Wirkung |
| --- | --- |
| Produkt-Kategoriezuordnung | Eine Vorgabe für dieses Produkt im betreffenden Geltungsbereich oder in einer Liste. |
| Explizite Kategorie beim Inventareintrag | Überschreibt die Produktvorgabe in dieser Inventarliste. |
| Dynamischer Name beim Eintrag | Gruppiert Einträge in dieser Liste, ohne eine Produktvorgabe zu erzeugen. |

Ein Einkaufsprodukt mit geänderter Kategorie zu speichern und seinen vorhandenen Einkaufsartikel zu verschieben sind getrennte Entscheidungen. Bei unterschiedlichen Kategorien bietet der Übernahmedialog eine Checkbox an.

Sie gilt nur für den aktuellen Einkaufsartikel, auch beim Bearbeiten eines bereits verknüpften Produkts. Andere Einträge werden nicht verschoben. Die Verwaltung für feste Produktzuordnungen synchronisiert dagegen absichtlich verknüpfte Einträge der gewählten Liste. Siehe [Produkte](Products-DE#produktkategorien-als-vorgabe).

### Eine Kategorie direkt aus dem Einkaufsartikel merken

Ein verknüpfter lokaler Einkaufsartikel bietet **Für dieses Produkt in dieser Liste als Vorgabe speichern**, zunächst ohne Häkchen. Anders als der oben beschriebene getrennte Produkteditor speichert diese Abkürzung immer eine Vorgabe für **diese Liste**, auch wenn die gewählte gespeicherte Kategorie aus Global oder Listentyp stammt. Eine passende listenspezifische Definition wird weiterverwendet oder angelegt; die allgemeinere Definition und ihre Vorgaben bleiben erhalten. Speichere den Artikel, um die Vorgabe zu übernehmen.

Damit ändern sich der aktuelle Artikel und die künftige Produktvorgabe, ohne andere vorhandene Einträge zu verschieben. Allgemein und dynamische Kategorien sind dafür nicht geeignet. Ein freier Artikel ohne gespeichertes Produkt zeigt die deaktivierte Option mit dem Hinweis auf die vorherige Übernahme in die Produktdatenbank. Siehe [Kategorie und Labels als Produktvorgabe merken](Shopping-Lists-DE#kategorie-und-labels-als-produktvorgabe-merken).

## Automatische Namensregeln

Klicke auf den **Namen oder das Symbol** einer Kategorie, um ihre Detailseite zu öffnen. Der Stift öffnet stattdessen die Definition zur Bearbeitung. Unter **Automatische Zuordnungen** kannst du Regeln anlegen, bearbeiten oder löschen. **Mehrere Regeln bearbeiten** nimmt eine Regel pro Zeile entgegen; Regeln können auch beim Anlegen einer Kategorie angegeben werden. Das Löschen einer einzelnen Regel verlangt eine Bestätigung. Erst danach wird die Regel entfernt; vorhandene Einträge und Produkte bleiben erhalten.

| Regel | Treffer |
| --- | --- |
| `Tomaten` | Genau dieser vollständige Name. |
| `Tomaten*` | Namen, die mit Tomaten beginnen. |
| `*Tomaten*` | Namen, die Tomaten enthalten. |

Der Abgleich ignoriert Groß-/Kleinschreibung und vereinheitlicht Leerzeichen. `*` ist ein Platzhalter, kein regulärer Ausdruck. Regeln sind optional; eine Kategorie nur mit Namen ist gültig.

Bei einem neuen Eintrag ohne explizite Kategorie hat eine passende Produktvorgabe Vorrang vor dem automatischen Namensabgleich. Ohne beides bleibt der Eintrag ohne Kategorie. Regeln berücksichtigen die verfügbaren Geltungsbereiche und bevorzugen Diese Liste vor Listentyp vor Global. Innerhalb dieser Priorität gewinnen genaue beziehungsweise spezifischere Muster. Direkt widersprüchliche Regeln verschiedener Kategorien im **gleichen Geltungsbereich**, etwa `Sauce` und `Sauce*`, werden abgelehnt. Unabhängige Enthält-Regeln wie `*Sauce*` und `*Erdbeeren*` können nebeneinander bestehen. Passt ein tatsächlicher Name zu mehreren zugelassenen Regeln, entscheiden die oben beschriebene Priorität und die Genauigkeit über seine Kategorie.

Zum Beispiel kann `Milch*` einen neuen freien Einkaufsartikel unter Getränke einordnen. Ein verknüpftes Produkt mit der ausdrücklichen Vorgabe Kühlprodukte behält stattdessen diese Produktvorgabe. Das Speichern einer Regel verschiebt nicht von sich aus alle historischen Einträge in diese Kategorie.

Ab **1.2.0b1** kann die Einkaufskarte exakte Regelnamen beim Tippen vorschlagen und optional als Chips anzeigen. Admins können die Regel über das Langklick-Menü ihres Chips bearbeiten. [Kategorieregeln als Schnelleingaben](Chips-Dishes-and-Recipes-DE#kategorieregeln-als-schnelleingaben)

### Eine Regel aus einem Artikel erstellen

Ein Administrator kann einen vorhandenen Einkaufs- oder Inventarartikel öffnen und im Drei-Punkte-Menü **Artikelaktionen → Kategoriezuordnung erstellen** wählen. Wähle zuerst eine dauerhaft gespeicherte Kategorie. Für Allgemein oder einen dynamischen Namen ist die Aktion nicht verfügbar. Bestätigt wird eine **genaue Namensregel für diese Liste**, etwa „Milch“ → „Getränke“. Dabei wird weder ein Produkt angelegt noch werden vorhandene Einträge neu zugeordnet.

Stammt Getränke bislang aus Global oder dem Listentyp, legt diese Abkürzung eine gleichnamige Kategorie **für diese Liste** mit entsprechendem Symbol und Farbe an oder verwendet eine vorhandene und ergänzt dort die Regel. Allgemeinere Definitionen und Produktvorgaben bleiben unverändert. Eine identische vorhandene Regel wird weiterverwendet; eine widersprüchliche Regel wird gemeldet und nicht still überschrieben. Siehe das [Beispiel zu Artikelaktionen](Shopping-Lists-DE#artikelaktionen).

## Feste Produktzuordnungen für eine Liste

Für eine **listenspezifische Einkaufs- oder Inventarkategorie** bietet die Detailseite zusätzlich **Produktzuordnungen**. Wähle **Produkt zuordnen**, suche nach der Produktidentität und wähle einen vorhandenen Datensatz aus. To-do-Kategorien haben keine Produktzuordnungen.

Hat das Produkt in dieser Liste bereits eine andere feste Kategorie, verlangt die Oberfläche vor dem Verschieben eine Entscheidung. Diese Verwaltung ändert die listenspezifische Produktvorgabe **und synchronisiert verknüpfte Einträge dieser Liste**. Das Entfernen der Zuordnung lässt gegebenenfalls wieder die passende allgemeinere Produktvorgabe wirksam werden. Produkt und Bestands-/Einkaufsmengen werden dadurch nicht gelöscht oder geändert.

Das unterscheidet sich von einer Namensregel: Die Produktzuordnung identifiziert einen Produktdatensatz; eine Regel vergleicht die Namen neu hinzugefügter Einträge.

## Reihenfolge der Kategorien

Wähle unter Kategorien **Reihenfolge bearbeiten**:

| Modus | Was du bearbeitest |
| --- | --- |
| Globale Grundreihenfolge | Reihenfolge der globalen Definitionen. |
| Kategorien eines Listentyps | Grundreihenfolge für Einkauf, Inventar oder To-do. |
| Kategorien einer einzelnen Liste | Nur die eigenen gespeicherten Kategorien dieser Liste. |
| Kombinierte Ausnahme für eine Liste | Eigene gemischte Reihenfolge der gespeicherten, für diese Liste verfügbaren Kategorien. |

Verschiebe Zeilen mit dem Griff, den Pfeilen oder der numerischen Position und wähle **Reihenfolge speichern**. Positionen beginnen bei 1. Eine gespeicherte kombinierte Ausnahme bleibt von späteren Änderungen der Grundreihenfolgen unabhängig, bis du **Grundreihenfolgen wieder verwenden** wählst. **Änderungen verwerfen** verwirft die aktuelle noch nicht gespeicherte Sortierung; das ist nicht dasselbe wie das Entfernen einer gespeicherten Ausnahme.

Wähle im Karteneditor **Manuelle Position**, um die Backend-Reihenfolge zu nutzen. Einkaufslisten-, Inventar- und To-do-Karte verwenden die wirksame Reihenfolge einschließlich einer gespeicherten kombinierten Ausnahme für diese Liste. Die Ausnahme **Getränke → Obst → Haushalt** behält beispielsweise diese Folge, auch wenn die Definitionen aus unterschiedlichen Bereichen stammen. Eine neue gespeicherte Reihenfolge erreicht geöffnete Karten; das Entfernen der Ausnahme stellt die Grundreihenfolgen wieder her. PDF-Ausgabe nach Kategorien und gruppierte Chips/Vorlagen folgen derselben Reihenfolge.

Bei alphabetischer Kartensortierung wird weiterhin alphabetisch sortiert. Reihenfolge und Priorität sind getrennt: Eine optisch zuerst angezeigte globale Kategorie erhält dadurch keinen Vorrang vor einer gleichnamigen listenspezifischen Definition. Dynamische Kategorien sind keine dauerhaften Zeilen in diesem Reihenfolgeeditor.

Eine gespeicherte Kategorie zu löschen ist etwas anderes, als ihren Geltungsbereich in einer Liste auszublenden. Beim Löschen werden ihre Regeln und Produktzuordnungen entfernt. Betroffene verknüpfte Einträge können auf die nächste passende Produktkategorie zurückfallen oder unter Allgemein erscheinen, falls es keine gibt. Lies vor dem Löschen die Bestätigung.

**Weiter:** [Labels](Labels-DE) · [Durchgängiges Beispiel](Categories-and-Labels-Example-DE).
