# Verlaufskarte

[English](Entity-History-Card) · **Deutsch**

[Startseite](Home-DE) · [Entity-Verlauf im Backend](Entity-History-DE) · [Backend-Einstellungen](Backend-Settings-DE)

Zeige das Entity-Archiv als Diagramm oder chronologische Liste an, mit bis zu **fünf Entitäten** in einer Karte. Aufzeichnung, Import und Bearbeitung erfolgen im [Backend des Entity-Verlaufs](Entity-History-DE); die Karte liest diese gespeicherten Werte.

Die Screenshots zeigen den nativen deutschen HA-Editor und neutrale Temperaturbeispiele. Vollständige scrollbare Editorbereiche sind als durchgehende Bilder ohne wiederholte Inhalte dargestellt.

## Karte hinzufügen

1. Starte als Administrator unter **Entity-Inventar** im Backend die Aufzeichnung der gewünschten Entität.
2. Bearbeite dein Dashboard, suche in der Kartenauswahl nach **HA List Manager** und wähle **HA List Manager – Entity-Inventar**.
3. Wähle die aufgezeichnete Entität, richte die Bereiche unten ein und speichere die Karte.

Die Entitätsauswahl hier aktiviert weder eine Aufzeichnung noch den Import ihrer Recorder-Historie. Ein leeres Archiv muss aufgefüllt werden oder neue Meldungen erhalten, bevor Werte angezeigt werden können.

Für die Archivverwaltung sind Administratorrechte erforderlich. Beim Lesen gespeicherter Werte berücksichtigt das Backend die normalen HA-Leserechte für die betreffende Entität; ausgeblendete Originalwerte bleiben für normale Kartenabfragen ausgeschlossen.

![Vollständige deutsche Verlaufskarte mit verbundener Reihe, reinen Punkten, Referenzlinie und aufgeklappter Legende](images/de/history-chart.png)

*Raumtemperatur verbindet ihre Punkte, Außentemperatur zeigt nur Markierungen. Wohlfühltemperatur ist eine Referenzlinie bei 22 °C. Das Dokumentationsarchiv enthält manuell ergänzte Beispiele (Rauten) und Live-Meldungen (gefüllte Kreise).*

## Entitäten und Punktverbindungen

Wähle zuerst die Haupt-**Entität**. Unter **1. Entität – Hauptreihe** findest du ihre Anzeigeoptionen. Die vier optionalen Entitätsbereiche bieten dieselben Optionen sowie ihre eigene Entitätsauswahl.

![Vollständiger deutscher Hauptreihen-Editor mit Name, Attribut, Symbol, Farbe und Messpunkte verbinden](images/de/history-series-editor.png)

| Option | Verhalten |
| --- | --- |
| Reihenname | Eigener Name in Legende und Liste; sonst wird der HA-Name verwendet. |
| Attribut | Verwendet ein numerisches Attribut der gespeicherten Momentaufnahme statt des Zustands. Verschachtelte Pfade wie `battery.level` sind möglich. Leer bedeutet Entitätszustand. |
| Symbol / Symbolfarbe | Anzeigesymbol und Reihenfarbe; ändern die HA-Entität selbst nicht. |
| Messpunkte verbinden | **Für jede Entität standardmäßig an.** Schalte es aus, um nur die Punktmarkierungen dieser Reihe anzuzeigen. Andere Reihen behalten ihre eigene Einstellung. |

Der Verbindungsschalter funktioniert in numerischen und kategorischen Diagrammen. Er verändert weder gespeicherte Messungen noch die chronologische Liste. Aggregierte Importwerte verwenden dieselben durchgezogenen Verbindungen wie andere Punkte; ihre hohlen Markierungen kennzeichnen die Quelle.

## Referenzlinien

**Referenzlinien** stehen im visuellen HA-Editor **oberhalb von Filter**. Du kannst bis zu **zehn** horizontale Hilfslinien hinzufügen, jeweils mit Zahlenwert, optionaler Bezeichnung und Farbe.

![Vollständiger deutscher Referenzlinienbereich mit Wert, Bezeichnung, Farbe, Entfernen/Hinzufügen und Filter darunter](images/de/history-reference-editor.png)

Eine Referenz bei **22** zeichnet eine Hilfslinie bei 22; sie schließt Messungen darüber oder darunter nicht aus. Referenzlinien können die gemeinsame numerische Achse erweitern, damit die Linie sichtbar bleibt. Bezeichnungen und Werte erscheinen in der Legende. In Text-/Bool-Zeitverläufen erscheinen sie nicht.

```yaml
reference_lines:
  - value: 22
    label: Wohlfühltemperatur
    color: [67, 160, 71]
```

Nutze die getrennten numerischen **Filter**-Felder, wenn du Werte ausschließen möchtest.

## Filter, Zeitraum und Anzahl

| Bereich / Option | Verhalten |
| --- | --- |
| Filter: Minimum / Maximum | Einschließende numerische Grenzen für alle Reihen. Das Backend wendet sie **vor** der Auswahl der neuesten passenden Werte an. Leer bedeutet keine Grenze. |
| Zeitraum und Anzahl: letzte Werte | Optionale Anzahl von **1 bis 20.000 pro Reihe**. Ist sie angegeben, hat sie Vorrang vor Stunden anzeigen. |
| Zeitraum und Anzahl: Stunden | Gilt ohne feste Anzahl letzter Werte; Vorgabe **168 Stunden** bzw. sieben Tage. |

`min_value: 1` und `values_to_show: 30` wählen zum Beispiel die neuesten 30 passenden Werte jeder Entität, statt zunächst 30 Datensätze zu holen und dann Nullen wegzuwerfen. Ausgeblendete Originale werden bereits vom Backend ausgeschlossen.

Ein bewusst gewählter Zeitraum, eine Anzahl oder ein Filter erzeugt **keinen** Unvollständigkeitshinweis, nur weil es weitere Archivwerte gibt. Ein kompakter Hinweis ist technischen Abfragegrenzen vorbehalten, die eine vollständige gewünschte Auswahl verhindern könnten. Grenze die Auswahl ein, wenn er erscheint. Kartenfilter löschen keine Archivdaten.

Fehler- und technische Begrenzungshinweise haben rechts ein **X**. Es blendet die Meldung aus, ohne archivierte Messwerte zu löschen, den Filter zu ändern oder die Abfragegrenze aufzuheben. Neue Fehler beziehungsweise Statusänderungen können wieder eine Meldung anzeigen. Siehe [Eine Meldung schließen](Concepts-DE#eine-meldung-schließen).

## Diagramm und chronologische Liste

**Diagramm** ist standardmäßig die erste Ansicht. **Liste** zeigt Werte neueste zuerst, nach Tag gruppiert, mit Reihenname, Zeitpunkt und Angaben zu Quelle/Korrektur. Bei aktiviertem Ansichtswechsel kannst du direkt in der Karte umschalten.

![Vollständige chronologische Listenansicht mit neutralen Temperaturreihen, Messzeitpunkten und Quellenangaben](images/de/history-list.jpg)

Numerische Reihen verwenden eine gemeinsame Achse. Verwende vergleichbare Einheiten: Die Karte rechnet weder °C in °F noch Temperatur und Luftfeuchtigkeit in eine gemeinsame Skala um. Für ein numerisches Attribut wird keine Einheit automatisch abgeleitet.

Eine einzelne nichtnumerische Entität verwendet für bis zu acht unterschiedliche Zustände ein kategorisches Stufendiagramm. Bei mehr Kategorien wechselt der Diagrammbereich zu einer kompakten Liste der neuesten 30 Werte. Mehrere Reihen mit nichtnumerischen Werten zeigen stattdessen einen Diagrammhinweis. In der chronologischen Listenansicht kannst du alle ausgewählten Reihen und ihre Werte lesen.

## Punktsymbole und Infobutton

In der Diagrammansicht erklärt die Legende nur Quelltypen, die in der **aktuell geladenen Auswahl** vorkommen:

| Symbol | Bedeutung |
| --- | --- |
| Gefüllter Kreis | Einzelne Live- oder Recorder-Messung. |
| Hohler Kreis | **Aggregierter Importwert** aus HA-Langzeitstatistiken. Auch nach Korrektur eines Aggregats bleibt diese Markierung erhalten. |
| Raute | Manuell ergänzte oder korrigierte Einzelmessung. |
| Gepunktete horizontale Hilfslinie | Eingerichtete Referenzlinie. |

Wenn Aggregate vorhanden sind, sitzt ein **ⓘ-Button direkt hinter „Aggregierter Importwert“**. Ein Klick öffnet die Erklärung unter der Legende; zunächst ist sie ausgeblendet. Neben dem Symbol stehen weder eine zusätzliche sichtbare Frage noch eine lange Erklärung.

Die Erklärung beschreibt stündliche HA-Statistiken: Mittelwert, Zustand oder Summe statt ursprünglicher Einzelmessung. Enthält die Auswahl nur Einzelmessungen, erscheinen weder Aggregatmarkierung noch Infobutton.

Zwei neu gemeldete gleiche Temperaturen zählen weiterhin als zwei Messungen. Der Import älterer Stundenstatistiken kann die getrennten ursprünglichen Einzelmessungen nicht wiederherstellen. Siehe [Aufzeichnung und Importe](Entity-History-DE).

## Legende und Karte einklappen

Referenzbezeichnungen, Erklärungen der Punktsymbole und Reihenwerte gehören zu einer **Legende**. Unter **Darstellung** konfigurierst du:

| Option | Vorgabe |
| --- | --- |
| Legende einklappbar | An |
| Legende anfangs eingeklappt | An |

![Vollständige deutsche Verlaufskarte mit eingeklappter Legende](images/de/history-legend-collapsed.png)

Jede Karte merkt sich den gewählten Legendenzustand **in diesem Browser**. Die Anfangsvorgabe gilt nur, solange noch kein Zustand gespeichert ist. Sie zu ändern überschreibt keine vorhandene Browserentscheidung. Ohne Einklappfunktion bleibt die Legende sichtbar.

Unter **Kartenverhalten** ist die ganze Karte standardmäßig einklappbar und zunächst geöffnet. Ihr Browserzustand ist von der Legende unabhängig. Das Entitätssymbol öffnet die große Ansicht.

## Darstellungsoptionen

| Option | Vorgabe / Wirkung |
| --- | --- |
| Ansicht | Diagramm; Liste ist ebenfalls verfügbar. |
| Ansichtswechsel anzeigen | An. |
| Wert im Kopf | Hauptentität; wähle eine andere konfigurierte Entität oder blende den Wert aus. |
| Nachkommastellen für Werte | Leer nutzt die aktivierte HA-Anzeigepräzision der Entität; andernfalls gelten bis zu **2** Stellen als Rückfallwert. Eine ausdrückliche Zahl überschreibt diese Vorgabe für Kopf, Legende und Liste. |
| Feste Nachkommastellen für Werte | Aus; einschalten, um abschließende Nullen beizubehalten. |
| Nachkommastellen für Achse | Bis zu **2**, unabhängig von der Wertformatierung. |
| Feste Nachkommastellen für Achse | Aus. |
| Listenzeilen vor dem Scrollen | **8**; von 3 bis 100 einstellbar. Längere Listen erhalten einen internen Scrollbereich. |

Nachkommastellen ändern die Darstellung und nicht die gespeicherten Werte. Bei Bedarf sind bis zu sechs Stellen möglich. Beispielsweise kann die aktivierte HA-Präzision im Backend **2** Stellen vorgeben. Eine ausdrückliche Karteneinstellung von **1** zeigt **21,3**; **3** zeigt mit aktivierten festen Nachkommastellen **21,350**. Leere das Nachkommastellenfeld der Karte, um wieder die Backend-Vorgabe zu nutzen.

Die HA-Präzision wird für den Zustand jeder Entität getrennt ermittelt. Attributreihen verwenden die ausdrücklich eingestellte Stellenzahl der Karte oder den Rückfallwert zwei; sie übernehmen nicht die Präzision des Sensorzustands. Die Achsen-Nachkommastellen bleiben unabhängig. Siehe [Anzeigegenauigkeit](Entity-History-DE#anzeigegenauigkeit).

## YAML-Beispiele

Diese Einstellungen gibt es im visuellen Editor. YAML ist optional. Ersetze die folgenden Entitäts-IDs durch eigene Entitäten, die du bereits im Backend aktiviert hast.

### Eine Entität als chronologische Liste

```yaml
type: custom:ha-list-manager-history-card
title: Raumtemperatur
entity: sensor.room_temperature
view: list
values_to_show: 20
list_rows_before_scroll: 8
```

### Zwei Entitäten mit unterschiedlichen Punktverbindungen

```yaml
type: custom:ha-list-manager-history-card
title: Temperaturverlauf
entity: input_number.room_temperature
series_name: Raumtemperatur
icon: mdi:thermometer
icon_color: [3, 169, 244]
connect_points: true
entity_2: input_number.outdoor_temperature
series_name_2: Außentemperatur
icon_2: mdi:thermometer
icon_color_2: [255, 152, 0]
connect_points_2: false
values_to_show: 30
view: chart
legend_collapsible: true
legend_initially_collapsed: true
reference_lines:
  - value: 22
    label: Wohlfühltemperatur
    color: [67, 160, 71]
```

Die Hauptreihe verwendet Einstellungen ohne Zahlensuffix wie `connect_points`. Weitere Reihen verwenden `_2` bis `_5`, zum Beispiel `attribute_2`, `series_name_2` und `connect_points_2`.

## Aktualisierung und aktuelle Grenzen

Die Karte aktualisiert sich regelmäßig, ungefähr alle **60 Sekunden**, und reagiert auf Quellenaktualisierungen. Warte nach Korrekturen oder dem Ausblenden im Backend auf die Aktualisierung oder lade die Karte neu. Eine pausierte Aufzeichnung entfernt keine vorhandenen Archivwerte.

Abfragen mit fester Anzahl und Zeitfenster besitzen Schutzgrenzen; die Karte kann kein unbegrenztes Archiv auf einmal darstellen. Fehlende/nicht verfügbare Reihen und Abfragefehler werden benannt. Balkendiagramme und Trendüberlagerungen werden nicht unterstützt.

**Weiter:** [Archivwerte verwalten und importieren](Entity-History-DE) oder [das Archiv mitsichern](Backup-and-Restore-DE).
