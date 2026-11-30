# Grundlagen

[English](Concepts) · **Deutsch**

[Startseite](Home-DE) · [Schnellstart](Quick-Start-DE)

## Produkte, Einkaufsartikel und Bestände sind getrennt

Ein **Produkt** beschreibt einen Artikel, etwa Milch: Name, optionale EAN beziehungsweise Barcode, Marke, Packungsmenge und Bild. Ein **Einkaufsartikel** hält fest, was du kaufen möchtest. Ein **Inventareintrag** speichert, wie viel eines Produkts in einer bestimmten Inventarliste vorhanden ist.

| Objekt | Beispiel | Bedeutung |
| --- | --- | --- |
| Produkt | Milch, 1 l | Ein wiederverwendbarer Produktdatensatz ist vorhanden. |
| Einkaufsartikel | 2 × Milch | Zwei Einheiten stehen auf einer bestimmten Einkaufsliste. |
| Inventareintrag | Milch: Bestand 3, Mindestbestand 2 | Diese Inventarliste enthält drei Einheiten. |
| To-do-Eintrag | Kühlschrank reinigen | Eine Aufgabe, unabhängig von der Produktdatenbank. |

Das Löschen von Milch aus einer Einkaufsliste löscht **nicht** ihren Produktdatensatz. Ein Produkt kann ohne Inventarbestand und ohne Einkaufsartikel existieren. Dasselbe Produkt kann in mehreren Inventarlisten unterschiedliche Bestände haben.

Beim Hinzufügen über den Inventarablauf wird zuerst ein Produkt gespeichert oder ausgewählt und danach mit der gewählten Inventarliste verknüpft. Ein frei eingegebener Einkaufsartikel kann ein reiner Listeneintrag bleiben; die Übernahme in die Produktdatenbank ist eine eigene Entscheidung. Eine Aufgabe benötigt niemals einen Produkteintrag.

## So greifen die Teile ineinander

```mermaid
flowchart TD
    P[Produktdatenbank] -->|Produkt auswählen oder anlegen| I[Inventareintrag: Bestand und Mindestbestand]
    P -->|Bekanntes Produkt verwenden| S[Einkaufsartikel]
    F[Freier Einkaufsartikel] -->|Optional als Produkt speichern| P
    I -->|Konfigurierte Nachbestellung oder manueller Transfer| S
    T[To-do-Eintrag: kein Produkt nötig]
    C[Gespeicherte Kategorien: Global → Listentyp → Diese Liste] -->|Eine Kategorie je Eintrag| I
    C --> S
    C --> T
    L[Gespeicherte Labels: Global → Listentyp → Diese Liste] -->|Mehrere Labels je Eintrag| I
    L --> S
    L --> T
    D[Neuer Kategoriename in einer Liste] --> DC[Dynamische Kategorie dieser Liste]
    DC -->|Bei Einträgen verwenden| S
    DC -->|Bei Einträgen verwenden| I
    DC -->|Bei Einträgen verwenden| T
    DC -->|In der Kategorienverwaltung dauerhaft speichern| C
```

Nachbestellungen sind optional und müssen konfiguriert werden. Das Kaufen oder Erledigen eines Einkaufsartikels ist für sich genommen keine Inventarbuchung.

## Kategorien: Wo ein Eintrag hingehört

Eine Kategorie fasst Einträge in einem Abschnitt zusammen, zum Beispiel **Getränke** oder **Reinigung**. Ein Eintrag hat eine wirksame Kategorie. Ohne Kategorie erscheint er unter **Allgemein**.

Gespeicherte Kategorien haben drei Geltungsbereiche:

| Geltungsbereich | Verfügbarkeit | Beispiel |
| --- | --- | --- |
| Global | Alle Listen, die globale Kategorien aktivieren | Getränke |
| Listentyp | Listen des gewählten Typs, die Typ-Kategorien aktivieren | Eine Kategorie für Einkaufslisten |
| Diese Liste | Eine bestimmte Liste | Ein Abschnitt nur für dein Vorratsinventar |

![Kategorienverwaltung mit globalen, typbezogenen, spezifischen und dynamischen Kategorien](images/de/category-scopes.png)

*Unter Spezifisch liegen dauerhaft gespeicherte Kategorien einzelner Listen. Dynamisch zeigt Kategorienamen, die aus vorhandenen Listeneinträgen stammen.*

### Gleiche Namen und Priorität

**Global → Listentyp → Diese Liste**

Die Priorität steigt nach rechts. Sind mehrere verfügbare Definitionen gleich benannt, fasst die Auswahl sie zusammen und verwendet die spezifischste. Eine Kategorie **Getränke** für Einkaufslisten hat beispielsweise Vorrang vor einer globalen Kategorie **Getränke**. Eine Kategorie **Getränke** dieser einzelnen Einkaufsliste hat wiederum Vorrang vor beiden.

Jede Liste kann globale und typbezogene Kategorien aktivieren oder deaktivieren. Ihre eigenen gespeicherten Kategorien bleiben verfügbar. Ein deaktivierter Geltungsbereich liefert in dieser Liste keine zusätzlichen Auswahlmöglichkeiten.

### Dynamische Kategorien

Beim Bearbeiten eines Listeneintrags kannst du einen neuen Kategorienamen eingeben. Dadurch entsteht eine **dynamische Kategorie in dieser Liste**, keine wiederverwendbare gespeicherte Definition.

Trägst du bei einem Einkaufsartikel zum Beispiel **Wochenendgrillen** ein, wird er in der aktuellen Liste entsprechend gruppiert. Es entsteht dadurch weder eine globale Kategorie noch eine Produktvorgabe. Dynamische Kategorien werden aus vorhandenen Einträgen abgeleitet; sie sind keine von diesen Einträgen unabhängigen, dauerhaften Definitionen.

![Dynamische Kategorien mit Herkunftsliste und Aktion zum dauerhaften Speichern](images/de/dynamic-categories.png)

*Öffne Kategorien → Dynamisch und nutze Dauerhaft übernehmen, wenn daraus eine wiederverwendbare Definition werden soll. Die Zeilen zeigen die Herkunftsliste und die Anzahl der zugeordneten Einträge.*

Soll eine dynamische Kategorie als **gespeicherte Produktvorgabe** dienen, muss ein Administrator sie zuerst dauerhaft anlegen. Normale Benutzer können dynamische Namen weiterhin bei Listeneinträgen verwenden, ohne gespeicherte Definitionen zu erstellen. Im Dialog zur Übernahme eines Einkaufsartikels in die Produktdatenbank wird eine dynamische Kategorie mit einer Warnung hervorgehoben. Speichern ist erst möglich, wenn du eine gespeicherte Kategorie wählst, die Kategorie leer lässt oder sie zuvor dauerhaft angelegt wurde. Die Schritte stehen unter [Kategorien](Categories-DE#dynamische-kategorien).

## Labels: Zusätzliche Eigenschaften

Labels ergänzen Informationen über Kategorien hinweg. Ein Eintrag kann mehrere Labels haben, etwa **Frühstück**, **Bio** und **Für Gäste**. Labels können ein eigenes Symbol und eine Farbe erhalten.

Für Labels gelten dieselben Geltungsbereiche und dieselbe Priorität:

**Global → Listentyp → Diese Liste**

In der Auswahl einer Liste werden gleichnamige Definitionen zusammengefasst; die spezifischste verfügbare Definition hat Vorrang. Jede Liste bestimmt, ob globale und typbezogene Labels angeboten werden. Listenspezifische Labels bleiben verfügbar.

Nutze eine **Kategorie** für den Hauptabschnitt und **Labels** für weitere Eigenschaften. Milch kann zum Beispiel zur Kategorie **Getränke** gehören und zusätzlich die Labels **Frühstück** und **Bio** tragen.

Alle drei Listenkarten können ihre sichtbaren Abschnitte optional von Kategorien auf Labels umschalten. Milch erscheint dann unter Frühstück und Bio, behält aber ihre eine Kategorie und bleibt derselbe Eintrag. Änderungen an einer Darstellung aktualisieren denselben Datensatz. Die doppelte Anzeige verdoppelt weder Einkaufsmenge noch Inventarbestand. Siehe [Nach Labels gruppieren](Labels-DE#nach-labels-gruppieren) und das [durchgängige Beispiel](Categories-and-Labels-Example-DE).

## Auswahlpopups und ungespeicherte Formulare

Kategorie- und Labelsuchfelder bieten den bisherigen Ausklappbutton und einen Rasterbutton für ein Chip-Popup. Eine Kategorie wählst du direkt; mehrere Labels stellst du zusammen und bestätigst **Auswahl übernehmen**. Das ändert den Entwurf des offenen Formulars. Erst dessen **Speichern** übernimmt die Änderungen dauerhaft. Siehe die bebilderten Anleitungen zu [Kategorien](Categories-DE#eine-kategorie-beim-eintrag-auswählen) und [Labels](Labels-DE#labels-zuweisen).

## Listenfilter und Tastaturbedienung

Seit **1.1.0 Beta 1** enthält das Filtermenü jeder Listenkarte Labels und gespeicherte Schnellfilter. Einkauf bietet zusätzlich Angebotsfilter, Inventar bietet Bestandsfilter und To-do bietet Aufgabenfilter mit speicherbarem Standard. Schnellfilter gehören zu deinem Benutzer und deiner Liste und stehen geräteübergreifend bereit. Die aktive Auswahl bleibt im Browser.

Seit **1.1.0 Beta 5** bieten die Karteneditoren für Einkauf, Inventar und To-do **Dialogaktionen mit Enter ausführen** und **Eingabefeld beim Öffnen fokussieren**. Du kannst beides getrennt einschalten. Im EAN-Feld fragt Enter zuerst die Produktdaten ab. Mehrzeilige Felder behalten ihre Bedienung und Löschaktionen haben ihre eigene Bestätigung. Seit **Beta 6** kann **Eingabefeld nach dem Hinzufügen fokussieren** den Cursor zurück in die Karte setzen. Alle drei Optionen sind zunächst aus. Beim Fokussieren kann sich die Bildschirmtastatur öffnen.

## Eine Meldung schließen

Status- und Fehlermeldungen in Einkaufslisten-, Inventar-, To-do- und Entity-Verlaufskarte haben ein **X rechts**. Es blendet die aktuelle Meldung aus, ohne die Aktion rückgängig zu machen, die Fehlerursache zu beheben oder Daten zu löschen. Ein neues Aktionsergebnis oder ein neuer Fehler kann wieder eine Meldung anzeigen. Das ist keine dauerhafte Einstellung zum Abschalten von Benachrichtigungen.

![Vollständige Einkaufskarte mit erfolgreicher Versandmeldung und ihrem Schließenbutton](images/de/dismissible-notice-b7.jpg)

Der Schließenbutton wird auch für entsprechende Rückmeldungen in Kartendialogen angeboten. Verwende die eigentliche Aktion, wenn du Daten korrigieren möchtest; eine falsche Bestandsbuchung korrigierst du über [Rückgängig im Inventar](Inventory-DE#fehlerhafte-buchung-rückgängig-machen).

## Produktvorgaben und Entscheidungen für einzelne Listen

Die Kategorie eines Produkts kann vom jeweiligen Listenkontext abhängen. Ein Produkt muss nicht in jeder Einkaufs- oder Inventarliste in derselben Kategorie erscheinen.

Im Inventar übernimmt **Produktvorgabe verwenden** die wirksame Produktkategorie für die ausgewählte Inventarliste. Wählst du beim Inventareintrag eine andere Kategorie, überschreibt sie die Vorgabe **nur in dieser Inventarliste**. Der Dialog erläutert, welche Kategorie wirksam ist.

Beim Anlegen oder Bearbeiten eines Produkts aus einem Einkaufsartikel behält die gespeicherte Kategorie ihren Geltungsbereich: Global, Listentyp oder Diese Liste. Wähle eine listenspezifische Kategorie, wenn die Vorgabe nur dort gelten soll. Die Checkbox verschiebt zusätzlich **nur den aktuellen Einkaufsartikel**; ohne Häkchen werden keine vorhandenen Artikel verschoben. Die separate Kategorie-/Produktzuordnung in der Verwaltung kann verknüpfte Einträge dieser Liste gezielt synchronisieren. Siehe [Produkte](Products-DE#produktkategorien-als-vorgabe).

## Freie Namen formatieren

Eine Einkaufs-/To-do-/Bring!-Liste kann optional den **ersten Buchstaben freier Einträge großschreiben**. Die Vorgabe ist aus. Sie formatiert Namen beim Anlegen oder Bearbeiten freier Einträge, auch beim Alexa-Import ohne geöffnete Karte. Das Aktivieren benennt nicht alle vorhandenen Einträge um; Namen verknüpfter Produkte bleiben unverändert. Die Listeneinstellung ist von Kartenanzeige und zentralen Produktnamenvorgaben getrennt. Siehe [Listenoptionen](Shopping-Lists-DE#freie-namen-großschreiben).

[Alexa](Alexa-DE) verbindet eine lokale Einkaufsliste. **Alexa als Eingang – empfohlen** übernimmt nur. **Verknüpfte Artikel abgleichen** synchronisiert zusätzlich bestehende Verknüpfungen; **Abgleich mit neuen lokalen Artikeln** überträgt außerdem künftige neu angelegte offene lokale Einträge. Ein Moduswechsel lädt keine vorhandenen Artikel hoch. Aliasse wählen nach Mengen-/Einheitenerkennung ein Produkt oder ersetzen einen ganzen Namen. Kategorie-, Label- und Produktregeln gehören weiterhin zur Zielliste. Siehe die [Flowdiagramme](Alexa-Flow-DE).

## Ein kleines Beispiel

1. Lege als Administrator eine globale Kategorie **Getränke** und ein globales Label **Frühstück** an.
2. Aktiviere globale Kategorien und Labels in der Einkaufsliste **Einkauf** und im Inventar **Vorrat**.
3. Speichere **Milch, 1 l** als Produkt. Ordne sie **Vorrat** mit Bestand **3** und Mindestbestand **2** zu.
4. Verwende **Getränke** als Kategorie und **Frühstück** als zusätzliches Label.
5. Füge **2 × Milch** zu **Einkauf** hinzu. Diese Einkaufsmenge und der Vorratsbestand **3** sind unabhängige Werte.
6. Gib für einen einmaligen Einkauf bei einem Artikel **Wochenendgrillen** als neue Kategorie ein. Sie bleibt dynamisch, bis ein Administrator sie dauerhaft speichert.

Du hast damit ein wiederverwendbares Produkt, getrennte Bestands- und Einkaufsmengen sowie zwei Möglichkeiten zur Organisation, ohne diese Aufgaben miteinander zu vermischen.

**Weiter:** [Schnellstart](Quick-Start-DE) · [Produkte](Products-DE) · [Kategorien](Categories-DE) · [Labels](Labels-DE) · [Durchgängiges Beispiel](Categories-and-Labels-Example-DE).
