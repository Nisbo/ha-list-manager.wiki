# Labels

[English](Labels) · **Deutsch**

[Startseite](Home-DE) · [Grundlagen](Concepts-DE) · [Kategorien](Categories-DE)

Labels beschreiben zusätzliche Eigenschaften. Ein Eintrag kann mehrere Labels tragen, etwa **Frühstück**, **Bio** und **Für Gäste**, und trotzdem in einer einzigen Kategorie bleiben.

Die Tabelle zeigt die standardmäßige Kategorieansicht. Die optionale Label-Gruppierung wird weiter unten erklärt.

| Kategorie | Labels | Ergebnis |
| --- | --- | --- |
| Getränke | Frühstück, Bio | Milch erscheint unter Getränke mit zwei Label-Markierungen. |
| Reinigung | Für Gäste | Reinigungsmittel bleiben in ihrem eigenen Abschnitt und teilen trotzdem ein Label mit anderen Vorbereitungen. |
| Haushaltsaufgaben | Wöchentlich | Eine To-do-Aufgabe verwendet Labels, ohne zum Produkt zu werden. |

## Ein Label anlegen

Öffne als **Administrator** den Bereich **Labels** in der Verwaltung und wähle **Label anlegen**. Normale angemeldete Benutzer können die in ihren Listenkarten angebotenen Labels zuweisen; gespeicherte Label-Definitionen verwalten Admins. Siehe [Berechtigungen](Backend-Settings-DE).

![Vollständiger Dialog zum Anlegen des Labels Frühstück mit Geltungsbereich, Symbol, Farbe und unteren Aktionen](images/de/create-label.png)

1. Gib einen Namen ein, zum Beispiel **Frühstück**.
2. Wähle den **Bereich**: Global, Listentyp oder eine bestimmte Liste. Wähle bei Bedarf den Typ beziehungsweise die Liste aus.
3. Lege optional Symbol und Farbe fest. **Standardfarbe verwenden** entfernt eine eigene Farbvorgabe.
4. Wähle **Speichern**.

Der Screenshot zeigt die deutsche Oberfläche mit dem neutralen Beispiel Frühstück.

## Geltungsbereich und Priorität

Labels folgen derselben Priorität wie gespeicherte Kategorien:

**Global → Listentyp → Diese Liste** — die Priorität steigt nach rechts.

In der Auswahl einer Liste werden gleichnamige Definitionen zusammengefasst. Existiert **Frühstück** global und speziell für Einkauf, verwendet Einkauf seine eigene Definition. Andere Listen können weiterhin die globale verwenden. Symbole und Farben helfen, die wirksamen Labels optisch zu unterscheiden.

Jede Liste bestimmt, ob globale und typbezogene Labels verfügbar sind. Die eigenen Labels einer bestimmten Liste bleiben dort verfügbar. Ein für Einkaufslisten angelegtes Label ist dadurch nicht automatisch in allen Inventar- oder To-do-Listen verfügbar.

## Labels zuweisen

Das Labelsuchfeld hat zwei Buttons: Das **Tipp-/Handsymbol** öffnet die bisherige Ausklappliste, das **Rastersymbol** ein durchsuchbares Chip-Popup. Das gilt für die drei Listenkarten und die entsprechenden Verwaltungsformulare. Du kannst weiterhin zum Suchen in das Feld tippen.

![Label-Chip-Popup mit ausgewähltem Frühstück und Bio sowie getrennten Buttons für Übernehmen, Leeren und Abbrechen](images/de/label-picker-b7.jpg)

Schalte im Popup mehrere Labels an oder aus und wähle **Auswahl übernehmen**, um sie in das offene Formular zu übertragen. **Auswahl leeren** wählt die in diesem Popup verfügbaren Labels ab; auch dafür ist anschließend **Auswahl übernehmen** erforderlich. **Abbrechen** behält die vorherige Auswahl im Formular. Speichere schließlich das übergeordnete Formular, um dessen Zuordnungen dauerhaft zu übernehmen. Das Schließen des Popups allein speichert weder Produkt noch Eintrag.

Im Popup gelten dieselben Listenbereiche und Prioritäten wie in der normalen Auswahl. Die Produktverwaltung kann Definitionen verschiedener Bereiche mit Bereich beziehungsweise Liste unter dem Namen getrennt zeigen, weil dieser Editor die Zuordnungen des gemeinsamen Produkts über mehrere Listen hinweg verwaltet.

Der **Geltungsbereich** beschreibt, wo ein Label verfügbar ist. Die **Zuordnung** beschreibt, welches Produkt oder welcher Eintrag es trägt. Ein globales Label anzulegen weist es nicht automatisch jedem Produkt oder Listeneintrag zu.

Produktlabels gehören zum wiederverwendbaren Produktdatensatz. Das Inventar zeigt diese Produktlabels, gefiltert auf die in der jeweiligen Inventarliste verfügbaren Definitionen. Ein Bestandsdatensatz hat keinen eigenen unabhängigen Label-Satz. Ändere sie im Formular **Bestand korrigieren** der Inventarkarte oder über **Produkt bearbeiten** und beachte dabei, dass das Produkt gemeinsam genutzt wird. Im Korrekturformular stehen Labels zwischen Kategorie und Gruppe; seine Labeländerungen werden mit diesem Formular gespeichert, während Labels außerhalb der für die Liste aktivierten Bereiche erhalten bleiben.

Trägt Milch beispielsweise das globale Label Bio, Vorrat erlaubt aber keine globalen Labels, ist Bio dort in Anzeige und Auswahl ausgeblendet. Das Speichern von Produktänderungen über diese Inventarkarte erhält die verborgene Zuordnung für andere Listen. Neue Definitionen und geänderte Listenbereiche aktualisieren geöffnete Einkaufslisten-/Inventarkarten und ihre Auswahlfelder ohne Neuladen der Seite.

Inventarlabels bleiben sichtbar, wenn Produktdetails ausgeblendet sind. Gruppen zeigen die vereinigten Labels ihrer Mitglieder, jedes Label einmal. Gruppen haben keine getrennt bearbeitbare Label-Zuordnung.

Einkaufs- und To-do-Einträge haben eigene Label-Zuordnungen. Produktlabels können beim Anlegen eines verknüpften Einkaufsartikels als Vorgabe dienen. Standardmäßig ändern bearbeitete Eintragslabels nur diesen Eintrag; das lokale Einkaufsformular bietet dafür die unten beschriebene optionale Produkt-Checkbox. Eine spätere Änderung der Produktlabels schreibt nicht rückwirkend alle vorhandenen Einkaufsartikel um.

### Einkaufslabels am Produkt speichern

Aktiviere **Labels auch am Produkt speichern** im Labelbereich eines verknüpften lokalen Einkaufsartikels, um die angebotene Auswahl zusätzlich am Produkt zu speichern. Die Option ist **standardmäßig aus**. Die Vorschau nennt ergänzte und entfernte Labels samt Geltungsbereich. **Speichern** übernimmt Eintragsänderungen und Produktänderungen gemeinsam; Abbrechen verwirft sie.

Beispiel: Cola hat am Produkt die globalen Labels **Getränke** und **Alkoholfrei**; **Zuckerfrei** ist für diese Einkaufsliste angelegt. Wähle Getränke ab, Zuckerfrei dazu und aktiviere die Produktoption. Speichern erhält Alkoholfrei, entfernt die globale Getränkezuordnung bei Cola und ergänzt die listenspezifische Zuckerfreizuordnung. Auch späteren Ergänzungen in anderen Listen kann dadurch Getränke als Vorgabe fehlen; Zuckerfrei wird nur in seiner eigenen Liste angeboten. Andere vorhandene Einkaufsartikel behalten ihre eigenen Zuordnungen.

Geändert werden nur Labels, die diese Liste anbietet. Produktzuordnungen außerhalb aktivierter Bereiche, durch spezifischere Definitionen überlagerte Zuordnungen und ausschließlich anderen Listen zugehörige Labels bleiben erhalten. Die Checkbox löscht keine Label-Definitionen.

![Verknüpfter Einkaufsartikel mit optionalem Speichern der Produktlabels und Vorschau der Ergänzungen/Entfernungen samt Geltungsbereich](images/de/shopping-product-defaults-b9.jpg)

Ein freier Artikel zeigt die deaktivierte Checkbox mit dem Hinweis auf die vorherige Übernahme in die Produktdatenbank. Bring!- und To-do-Einträge bieten diese Abkürzung nicht. **Labels** lassen sich getrennt von Kategorie einklappen; der Browser merkt sich den Zustand. Die schnelle Labelauswahl funktioniert auch geschlossen. Wichtige Bereichshinweise und vorgemerkte Produktänderungen bleiben sichtbar; der Hinweis zur vorherigen Produktübernahme klappt mit seinem Bereich ein.

### Filterlabels

Seit **1.1.0 Beta 3** kannst du im Labeleditor **In Listeneinträgen ausblenden** aktivieren. Damit bleibt das Label beim Filtern, Gruppieren und Bearbeiten verfügbar und nimmt in den Artikelzeilen keinen Platz ein. Weise so beispielsweise Shops zu und filtere die Liste vor dem Einkauf. Die Labelauswahl führt **Filterlabels** und **Weitere Labels** getrennt auf.

## Nach Labels gruppieren

Einkaufslisten-, Inventar- und To-do-Karte können zwischen Kategorieabschnitten und Label-Abschnitten wechseln. Die gespeicherte Kategorie bleibt dabei unverändert: Nur die Ansicht der Karte wechselt.

Im nativen Home-Assistant-Karteneditor findest du **Umschaltbare Label-Gruppierung**:

- Einkaufslisten- und To-do-Karte: **Allgemein**.
- Inventarkarte: **Buttonleiste und Aktionen**.

| Auswahl | Verhalten |
| --- | --- |
| **Deaktiviert** | Standard. Behält die bisherige Ansicht und blendet den zusätzlichen Button aus. |
| **Aktiviert – zunächst Kategorien** | Ergänzt den Button und startet mit Kategorieabschnitten. |
| **Aktiviert – zunächst Labels** | Ergänzt den Button und startet mit Label-Abschnitten. |

Wechsle die Ansicht über den neuen Kategorie-/Label-Button in der Optionsleiste. Sein Tooltip beschreibt die nächste Aktion. Der Browser merkt sich die letzte Auswahl für die Karte; die Startansicht aus dem Editor gilt, solange noch keine Auswahl gespeichert ist. Diese Darstellungsvorgabe wird nicht im gemeinsamen Backend gespeichert.

Die Label-Abschnitte verwenden Namen, Symbol und Farbe des jeweiligen Labels. **Ohne Label** steht bei Bedarf zuerst; danach folgen die benannten Labels in alphabetischer Reihenfolge. Der Auf-/Zuklappbutton arbeitet mit den gerade angezeigten Abschnitten; Kategorie- und Label-Aufklappzustände werden getrennt gespeichert.

### Lesbare Gruppenfarben

Alle drei Listenkarten wählen für farbige Kategorie- und Labelköpfe automatisch schwarze oder weiße Schrift und Symbole. Helle Hintergründe wie Weiß oder Gelb erhalten einen dunklen Vordergrund, dunkle Hintergründe einen hellen. Auch Datum, Zähler, Warnung und Aufklapppfeil bleiben lesbar. Gewählte Hintergrundfarbe, Größen und Abstände bleiben erhalten; eine zusätzliche Farbeinstellung ist nicht nötig.

### Ein Eintrag, mehrere Ansichten

Milch mit **Frühstück** und **Bio** erscheint in beiden Abschnitten. Das sind zwei Ansichten **desselben Eintrags**:

| Aktion in einer Ansicht | Ergebnis |
| --- | --- |
| Anzahl erhöhen oder verringern | Alle Ansichten zeigen die neue Anzahl. |
| Eintrag bearbeiten | Alle Ansichten zeigen die gespeicherten Änderungen. |
| Einkaufsartikel oder To-do-Aufgabe erledigen | Der Erledigt-Status ändert sich überall. |
| Eintrag löschen | Er verschwindet aus allen Label-Abschnitten. |
| Ein zugewiesenes Label entfernen | Der Eintrag verlässt diesen Abschnitt und bleibt unter seinen anderen Labels erhalten. |

Entfernst du das letzte Label, wechselt der Eintrag zu **Ohne Label**; er wird dadurch nicht gelöscht.

Die Gesamtzahl der Karte zählt jeden ursprünglichen Eintrag einmal. Abschnittszähler zählen ihre jeweils angezeigten Einträge; ihre Summe kann deshalb höher als die Gesamtzahl sein. Dasselbe gilt für den Inventarbestand: Zwei Ansichten von Bestand 3 bedeuten weiterhin **3 Einheiten**, nicht 6.

Eine Inventargruppe bleibt zusammen und erscheint unter den vereinigten Labels ihrer enthaltenen Produkte. Die Bestände ihrer Mitglieder und der gemeinsame Mindestbestand ändern sich dadurch nicht. Inventarlabels stammen aus dem gemeinsamen Produktdatensatz; Änderungen dieser Labels können deshalb auch die Ansichten anderer Inventarlisten betreffen.

Die Umschaltung betrifft die Dashboardansicht. PDF-Exporte und zentral versendete Listen behalten ihre bisherige Gliederung nach Kategorien. Das vollständige Milch-Beispiel findest du unter [Kategorien und Labels: Durchgängiges Beispiel](Categories-and-Labels-Example-DE#3-denselben-eintrag-unter-zwei-labels-anzeigen).

## Kategorien und Labels sind verschieden

- Eine **Kategorie** bestimmt die Hauptzuordnung eines Eintrags und seinen Abschnitt in der Kategorieansicht.
- **Labels** ergänzen Eigenschaften und ermöglichen auf Wunsch zusätzliche Abschnitte in der Labelansicht.
- Ein neu eingegebener Kategoriename kann eine **dynamische Kategorie** bilden. Labels werden aus gespeicherten Definitionen ausgewählt; das Tippen in der Label-Suche erzeugt allein kein dynamisches Label.

Für Einkaufsartikel gibt es zusätzlich die separate Option **Nur kaufen, wenn im Angebot**. Du musst kein Label anlegen, um diese Kaufbedingung zu verwenden.

Das Löschen einer Label-Definition entfernt ihre Zuordnungen. Es löscht weder die Produkte noch die Einträge, die dieses Label getragen haben. Einen Geltungsbereich bei einer Liste zu deaktivieren ist ein anderer Vorgang mit eigener Vorschau der betroffenen Zuordnungen.

**Weiter:** [Durchgängiges Beispiel](Categories-and-Labels-Example-DE) · [Produkte](Products-DE).
