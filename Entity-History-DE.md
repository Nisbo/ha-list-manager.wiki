# Entity-Verlauf

[English](Entity-History) · **Deutsch**

[Startseite](Home-DE) · [Verlaufskarte](Entity-History-Card-DE) · [Backend-Einstellungen](Backend-Settings-DE) · [Datensicherung](Backup-and-Restore-DE)

Der Entity-Verlauf speichert HA-Entitätsmeldungen in einem Backend-Archiv und hat eine eigene Dashboard-Karte. Er ist vom Produktinventar und der Verwaltungsseite Statistiken mit ihren aktuellen Anzahlen getrennt.

Das Backend bestimmt, **was aufgezeichnet und behalten wird**. Die [Verlaufskarte](Entity-History-Card-DE) bestimmt, **welche gespeicherten Werte wie angezeigt werden**. Eine Karte hinzuzufügen startet weder eine Aufzeichnung noch den Import älterer Daten.

## Ausgewählte Entitäten aufzeichnen

Öffne als Administrator das **Entity-Inventar** im Backend. Im Tab **Hinzufügen** wählst du eine vorhandene HA-Entität und startest mit **Protokollieren** ihr Archiv. Danach öffnet die Verwaltung den Tab **Verwalten** und fragt **Historie hinzufügen?**. Aktivierst du eine Quelle im laufenden HA, wird ihr verfügbarer aktueller Zustand erfasst, danach neue Meldungen; dabei gilt ihr Aufzeichnungsfilter. Ältere Daten werden nicht automatisch aufgefüllt.

| Auswahl | Ergebnis |
| --- | --- |
| Komplett | Fordert den gesamten noch in Recorder und HA-Langzeitstatistiken vorhandenen Zeitraum an; die Importgrenzen unten gelten weiterhin. |
| Auswahl | Öffnet vor dem Import den Dialog zur Auswahl von Datum und Quellen. |
| Nein | Lässt die Aufzeichnung aktiv, ohne ältere Messungen zu importieren. |

![Abfrage nach dem Aktivieren der Aufzeichnung mit Komplett, Auswahl und Nein](images/de/history-import-choice.png)

Auch das Schließen der Frage lässt die Aufzeichnung aktiv. Beim Fortsetzen einer pausierten Quelle erscheint diese Frage nicht. Eine bereits eingerichtete Entität erneut auszuwählen erstellt kein zweites Archiv.

Bei einer normalen HA-`todo.*`-Entität ist der aufgezeichnete Zustand die Anzahl unerledigter Aufgaben. So lassen sich beispielsweise **5 → 4 → 6 offene Aufgaben** darstellen. Das Archiv speichert Entitätszustand und Attribute; es fragt keine einzelnen Aufgabeninhalte ab, verwaltet sie nicht, legt keine Produkte an und wandelt die Entität nicht in eine HA-List-Manager-Aufgabenliste um. Diesen getrennten Ablauf beschreibt [To-do-Listen](To-do-Lists-DE).

![Vollständiger deutscher Hinzufügen-Tab mit neutraler Entitätsauswahl und Erklärung der Aufzeichnung](images/de/history-setup-b6.jpg)

*Der vollständige Hinzufügen-Tab zeigt Entitätsauswahl und den standardmäßig aktivierten Aufzeichnungsfilter. Bestehende Archive liegen im getrennten Verwalten-Tab. Dessen Auffüllen-Aktion öffnet die Importeinstellungen in einem Popup.*

### Gleiche Werte und Neustarts

Zustände, Attribute und HA-Zeitstempel werden unabhängig von der Recorder-Aufbewahrung in der eigenen Integrationsdatenbank gespeichert. Neue Meldungen bleiben getrennt, auch wenn Wert und Attribute gleich sind. **85 kg um 08:30 und nochmals um 18:30 Uhr** bleiben beispielsweise zwei Messungen. Das funktioniert auch, wenn ein Gerät seinen Wert in einen HA-Zahlenhelfer schreibt.

Während Home Assistant startet, wird nichts aufgezeichnet. Das Wiederherstellen des Startzustands, Neuladen der Integration oder Umbenennen einer aufgezeichneten Entität erzeugt keinen zusätzlichen Messpunkt. Wiederhergestellte Platzhalterzustände werden ignoriert; eine bereits gespeicherte Meldung erneut abzuspielen speichert sie nicht nochmals. Eine nach dem Start von einer Integration aktiv gesendete neue Meldung zählt weiterhin: Das Archiv kann nicht ableiten, ob sie eine weitere physische Messung darstellt.

### unknown und unavailable ignorieren

**unknown und unavailable nicht aufzeichnen** ist je Entität standardmäßig aktiviert. Du findest die Checkbox beim Hinzufügen und später unter **Verwalten → Messwerte**. Solange sie aktiv ist, werden diese beiden Zustände bei neuen Live-Meldungen und Historienimporten gar nicht gespeichert. Deaktiviere sie, wenn du auch Verfügbarkeitsänderungen archivieren möchtest. Die Einstellung setzt keine pausierte Quelle fort und erzeugt keinen Messpunkt.

Die Checkbox blendet bereits gespeicherte Werte **nicht** aus. Wähle dafür unter **Messwerte** die Aktion **Vorhandene unknown-/unavailable-Werte ausblenden** und bestätige **Werte ausblenden**. Der Button erscheint nur, wenn das Archiv passende sichtbare, aufgezeichnete oder importierte Werte enthält; auch bei bereits aktivierter Checkbox bleibt er verfügbar.

Originaldaten und Importmarkierungen bleiben erhalten. Derselbe Punkt wird deshalb durch einen erneuten Import nicht wieder sichtbar. Manuell ergänzte Werte und auf einen normalen Wert korrigierte Messungen bleiben unverändert. Über **Ausgeblendete Werte anzeigen** findest du einen ausgeblendeten Punkt und kannst ihn im Editor einzeln wieder einblenden.

![Vollständiger Messwertdialog mit Aufzeichnungsfilter und Aktion zum Ausblenden vorhandener Statuswerte](images/de/history-recording-b6.jpg)

![Bestätigung zum Ausblenden vorhandener Statuswerte; Originaldaten bleiben erhalten](images/de/history-hide-b6.jpg)

## Aufgezeichnete Entitäten verwalten

Der Tab **Verwalten** sucht nach Anzeigename oder Entitäts-ID. Eine in HA nicht mehr vorhandene archivierte Entität bleibt über ihre gespeicherte ID auffindbar. Jede Zeile zeigt Anzahl sichtbarer und gegebenenfalls ausgeblendeter Datenpunkte, erkannten Werttyp und aufgezeichneten Zeitraum.

![Kompakter deutscher Verwalten-Tab mit Namens-/ID-Suche und Auffüllen an einer Archivzeile](images/de/history-manage.png)

| Aktion | Wirkung |
| --- | --- |
| Messwerte | Einzelne gespeicherte Werte ansehen, ergänzen, korrigieren oder ausblenden. |
| Auffüllen | Öffnet den Historienimport für diese Entität. |
| Pausieren / Fortsetzen | Stoppt bzw. startet neue Aufzeichnung; vorhandene Archivwerte bleiben erhalten. |
| Archiv löschen | Entfernt nach Bestätigung das gespeicherte Archiv dieser Integration einschließlich Korrekturen und Ausblendmarkierungen. Die HA-Entität und ihre Recorder-Historie bleiben unverändert. |

## Ältere Historie auffüllen

Wähle im Verwalten-Tab **Auffüllen** an der gewünschten Entität. Das Popup enthält die Importeinstellungen; es zu öffnen startet noch keinen Import.

| Option | Bedeutung |
| --- | --- |
| Von / Bis einschließlich | Optionaler Datumsbereich. Leere Felder verwenden die in HA noch verfügbare Historie. |
| Recorder-Zustände und Attribute | Importiert verfügbare historische Zustandsdatensätze; standardmäßig ausgewählt. |
| Langzeitstatistiken ergänzen | Ergänzt verfügbare Daten um zusammengefasste stündliche Statistiken; bei der eigenen Auswahl zunächst aus. |

![Vollständiges deutsches Import-Popup mit Entitätskontext, Datumsbereich und Quellen](images/de/history-import-options.png)

Wähle mindestens eine Quelle und dann Auffüllen im Popup. Ergebnisse und Fehler bleiben dort sichtbar; Abbrechen startet keinen Import. Name und ID zeigen das betroffene Archiv. Die letzte bestätigte eigene Auswahl wird beim erneuten Öffnen innerhalb der aktuellen Verwaltungssitzung wiederverwendet. Komplett überschreibt sie nicht.

Importe vermeiden doppelte gespeicherte Zeitstempel. Genau verfügbare Recorder-Werte können unkorrigierte Stundenaggregate am selben Zeitstempel ersetzen. Gespeicherte Korrekturen und Ausblendmarkierungen bleiben erhalten. Getrennte Recorder-Zeitstempel bleiben auch bei gleichen Werten getrennt. Meldungen, die Recorder nicht aufbewahrt hat, lassen sich nicht rekonstruieren.

**Importgrenzen:** Das Ergebnis zeigt importierte/bereits vorhandene Werte, gegebenenfalls ignorierte Statuswerte und eine eventuell erreichte Grenze. Jede Quellabfrage ist aktuell auf **200.000 Datensätze** begrenzt. Grenze den Zeitraum ein, wenn das Limit erreicht wird. Komplett fordert den gesamten verfügbaren Zeitraum an, entfernt aber diese Schutzgrenze nicht.

Stundenstatistiken sind **Aggregate**. Verwendet wird, soweit vorhanden, der Mittelwert, andernfalls Zustand oder Summe. Sie können weder ursprüngliche Einzelmessungen noch alle ursprünglichen Attribute wiederherstellen. Bereits aus Recorder entfernte Daten entstehen nicht neu, nur weil du einen größeren Zeitraum auswählst.

## Messwert ergänzen oder korrigieren

Öffne **Messwerte** an der gewünschten Entitätszeile. Der Dialog zeigt bis zu 100 Messungen pro Seite, neueste zuerst und jeweils mit ihrer Quelle. Blättere mit **Ältere Messwerte** / **Neuere Messwerte** oder klappe **Zeitraum eingrenzen** auf.

![Vollständiger deutscher Messwertdialog mit Quellen, ausgeblendeten Werten und Seitensteuerung](images/de/history-precision-b8.jpg)

### Anzeigegenauigkeit

Die Checkbox **HA-Anzeigepräzision verwenden** gilt für das Archiv dieser Entität. Der Hilfetext darunter nennt die aktuell verfügbare Anzahl der HA-Nachkommastellen. Mit zwei Stellen wird beispielsweise ein gespeichertes **21,349999** als **21,35** angezeigt. Ohne Häkchen zeigt dieser Dialog den ursprünglichen Wert; ist keine HA-Präzision verfügbar, bleibt die Anzeige unverändert.

Das ist eine Darstellungsvorgabe: Gespeicherte Messungen werden weder gerundet noch ersetzt, HA-Entitätseinstellungen werden nicht geändert, eine pausierte Aufzeichnung wird nicht gestartet und kein Verlauf importiert. Beim Korrigieren öffnet sich weiterhin der tatsächlich gespeicherte Wert.

Die [Verlaufskarte](Entity-History-Card-DE#darstellungsoptionen) kann diese Einstellung als Vorgabe nutzen. Eine ausdrücklich in der Karte eingestellte Anzahl der Wert-Nachkommastellen hat Vorrang.

Mit **Messwert ergänzen** trägst du eine fehlende Messung ein. Der Stift neben einer vorhandenen Messung öffnet ihre Korrektur. Zustand/Wert und Zeitpunkt werden in der lokalen Zeitzone deines Browsers eingegeben. Zahlen akzeptieren Punkt oder Komma als Dezimaltrennzeichen. Der optionale Attribute-Bereich enthält zusätzliche Werte bzw. Einheiten der Momentaufnahme; vorhandene Attribute bleiben erhalten, sofern du sie nicht änderst.

Stehen beispielsweise **25 °C** im Archiv, obwohl es tatsächlich **21 °C** waren, bearbeite den Wert zu **21**. Das ursprüngliche **25** bleibt getrennt gespeichert, der Eintrag erhält die Kennzeichnung **Korrigiert**. Auch erneutes Bearbeiten behält die ursprüngliche Momentaufnahme bei. Stellst du ursprünglichen Wert, Zeitpunkt und Attribute wieder her, entfällt die Korrekturmarkierung. Ein korrigierter stündlicher Import bleibt ein **Aggregierter Importwert** und wird nicht zu einer Einzelmessung.

## Originalwerte ausblenden oder manuelle Werte löschen

Bei Originalen aus Live-Aufzeichnung, Recorder oder Langzeitstatistik enthält der Editor **Ausgeblendet**. Ausblenden behält Original und Korrektur in der Datenbank, schließt den Punkt aber aus Karten und normalen Verlaufsabfragen aus – **vor Filtern, Begrenzung und Seitenauswahl**. Der erneute Import desselben Zeitstempels macht ihn nicht wieder sichtbar. Bloßes Ausblenden kennzeichnet ihn nicht als korrigiert.

![Deutscher Editor eines Originalmesswerts mit der Checkbox Ausgeblendet](images/de/history-original-editor.png)

Aktiviere im Messwertdialog **Ausgeblendete Werte anzeigen**, um solche Punkte zu finden. Ausgeblendete Zeilen sind markiert. Bearbeite den Punkt und entferne Ausgeblendet, um ihn wieder anzuzeigen. Diese Option ist nur für Administratoren verfügbar und zunächst aus.

Bei einer **manuell ergänzten** Messung gibt es stattdessen die rote Aktion **Messwert löschen**. Eine zweite Bestätigung nennt Wert und Zeitpunkt. Sie löscht diesen manuellen Punkt einschließlich seiner Korrekturen dauerhaft. Die Korrektur eines manuellen Punkts ändert dessen manuelle Herkunft nicht. Originale aus HA lassen sich über diese Aktion nicht löschen. Abbrechen lässt Editor und Daten unverändert.

![Bestätigung zum Löschen einer manuellen Messung mit Wert und Zeitpunkt](images/de/history-delete-manual.png)

Archivbearbeitungen und Sichtbarkeitsänderungen erscheinen bei der nächsten Aktualisierung bzw. nach einem Neuladen in der Karte. Diese aktualisiert sich regelmäßig; du musst nicht den Live-Zustand ändern, um ihre Anzeige aufzufrischen.

Diese Aktionen ändern ausschließlich das Archiv dieser Integration, nicht den aktuellen HA-Entitätszustand oder dessen Recorder-Historie. Wiederholte Importe überschreiben die Korrektur nicht. Neue manuelle Messungen sind gesondert markiert und beeinflussen die Duplikaterkennung der Live-Zustände nicht. Existiert am gewünschten Zeitpunkt bereits eine Messung, bearbeite sie, statt dort eine weitere manuelle Messung anzulegen.

## Eigene Verlaufskarte verwenden

Wähle in der Kartenauswahl die HA-List-Manager-Karte für den **Entity-Verlauf** und eine aufgezeichnete Entität. Nach dem Aufzeichnen deines eigenen Temperatursensors kannst du beispielsweise verwenden:

```yaml
type: custom:ha-list-manager-history-card
entity: sensor.your_temperature
view: list
values_to_show: 20
```

Ersetze den Platzhalter durch deine eigene aufgezeichnete Entität. Diese Konfiguration zeigt vorhandene Archivdaten an und startet nicht selbst eine Aufzeichnung.

Die [Anleitung zur Verlaufskarte](Entity-History-Card-DE) beschreibt jeden Editorbereich, mehrere Entitäten, Verbindungen pro Entität, Beispiele und Grenzen.

## Referenzlinien und Messwertquellen

Diese Anzeigeoptionen stehen auf der Kartenseite: [Referenzlinien](Entity-History-Card-DE#referenzlinien), [Punktsymbole und Infobutton](Entity-History-Card-DE#punktsymbole-und-infobutton) sowie [einklappbare Legende](Entity-History-Card-DE#legende-und-karte-einklappen). Sie ändern die Darstellung, nicht gespeicherte Werte.

## Sicherungen und Umfang

Die Datenbanksicherung enthält Aufzeichnungseinstellungen, gespeicherte Punkte, Korrekturen und Ausblendmarkierungen. Eine vollständige Wiederherstellung setzt sie auf den Sicherungsstand zurück. Siehe [Datensicherung](Backup-and-Restore-DE).

Häufig meldende Entitäten können Datenbank und Sicherungen vergrößern. Starte mit den Entitäten, deren langen Verlauf du benötigst. Balkendiagramme und Trendüberlagerungen werden nicht unterstützt.
