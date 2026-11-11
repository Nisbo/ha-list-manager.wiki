# Alexa-Flowdiagramme

[English](Alexa-Flow) · **Deutsch**

[Startseite](Home-DE) · [Alexa-Einrichtung und Optionen](Alexa-DE) · [Einkaufslisten](Shopping-Lists-DE)

Diese Diagramme beschreiben **1.0.0b12**. Sie zeigen den Ablauf, nachdem Alexa Devices einen Eintrag liefert. Die tatsächliche Ankunft hängt von Integration und Amazon ab. **Test** zeigt Erkennung und mögliche lokale Aktion nur als Vorschau; weder Übertragungen noch Listenänderungen werden ausgeführt.

## 1. Vom Alexa-Ausdruck zum Einkaufsartikel

Beispiel: **zwei leckere Biere**. Mit aktiver Mengenerkennung wird **zwei** zur Anzahl **2**. Danach wird der vollständige Restname **leckere Biere** einmal auf Aliasse geprüft.

```mermaid
flowchart TD
    A["Neuer Alexa-Eintrag"] --> B["Optionale Anzahl und Einheit am Anfang erkennen"]
    B --> C{"Vollständiger Restname hat einen Alias?"}
    C -->|"Produktziel"| D["Gewählten Produktnamen und Produktverknüpfung nutzen"]
    C -->|"Namensziel"| E["Name einmal ersetzen"]
    C -->|"Nein"| F["Restnamen behalten"]
    D --> G{"Maßeinheit erkannt?"}
    E --> G
    F --> G
    G -->|"Ja"| H["Freier Artikel mit Mengenbeschreibung; Anzahl 1"]
    G -->|"Nein"| I{"Ausdrücklicher Produktalias?"}
    I -->|"Ja"| J["Gewähltes Produkt"]
    I -->|"Nein"| K{"Automatischer Produktabgleich an und genau ein passender Name?"}
    K -->|"Ja"| J
    K -->|"Nein"| L["Freier Artikel"]
```

- Mengenerkennung **aus**: `zwei leckere Biere` bleibt der ganze Name mit Anzahl 1. Ein Alias nur für `leckere Biere` passt dann nicht.
- Einheitenerkennung benötigt Mengenerkennung. `fünf hundert Gramm Mehl` kann zu **Mehl**, Anzahl **1**, Beschreibung **500 g** werden.
- Ein Produktalias hat Vorrang vor dem automatischen Namensabgleich und funktioniert auch bei ausgeschaltetem Automatikschalter. Erkannte Einheiten bleiben freie Artikel unter dem Produktnamen; die Packungsgröße ändert sich nicht.
- Ein Ersatzname folgt dem normalen optionalen Produktabgleich. Aliasse bilden keine Ketten: Ersatz **Augustiner** wird nicht noch durch einen zweiten Alias geleitet.
- Verglichen werden vollständige Namen bei vereinheitlichter Groß-/Kleinschreibung und Leerzeichen. Singular/Plural brauchen eigene Ausdrücke, etwa `Gurke` und `Gurken` in derselben Zuordnung.
- Ein fehlendes Alias-Zielprodukt erzeugt einen Fehler und wird nicht unbemerkt durch ein anderes Produkt ersetzt.

### In der gewählten lokalen Liste hinzufügen oder erhöhen

```mermaid
flowchart TD
    A{"Ermittelter Artikeltyp"} -->|"Produkt"| B{"Wie viele passende offene Einträge haben diese Produktverknüpfung?"}
    B -->|"Einer"| C["Anzahl dort erhöhen; lokalen Namen und Details behalten"]
    B -->|"Keiner"| D["Verknüpften Produkteintrag hinzufügen"]
    B -->|"Mehrere"| E["Auf freien Artikel zurückfallen"]
    A -->|"Freier Artikel"| E
    E --> F{"Offener freier Artikel mit gleichem Namen und gleicher Mengenbeschreibung?"}
    F -->|"Ja"| G["Seine Anzahl erhöhen"]
    F -->|"Nein"| H["Neuen freien Artikel hinzufügen"]
```

Ein Produkt **Gurken** kann lokal beispielsweise **Grüne Gurken von Aldi** heißen. Seine Produktverknüpfung findet weiterhin den richtigen Eintrag. Stattdessen wird kein unabhängiger freier Artikel Gurken erhöht. Mehrere offene Einträge für dasselbe Produkt sind mehrdeutig; keiner wird willkürlich ausgewählt.

**523 g Mehl** und **323 g Mehl** haben unterschiedliche Mengenbeschreibungen und bleiben getrennte Artikel. Die Angaben werden nicht in eine gemeinsame Packungsgröße addiert.

Vorhandene Alexa-Quellen werden anhand ihrer Kennung verfolgt. Erneutes Lesen oder Umbenennen derselben Quelle addiert nichts erneut. Geänderte Aliasse deuten bereits übernommene Quellen nicht neu.

## 2. Die drei Modi und ihre Richtung

```mermaid
flowchart TD
    A["Neuer Alexa-Eintrag"] --> B["Einmal in die lokale Einkaufsliste übernehmen"]
    B --> C{"Gespeicherter Betriebsmodus"}
    C -->|"Alexa als Eingang"| D["Alexa-Quelle standardmäßig löschen; lokalen Artikel behalten"]
    D --> E["Kein späterer Status- oder Mengenabgleich"]
    C -->|"Verknüpfte Artikel abgleichen"| F["Verknüpfung behalten; Status/Löschung und optional Mengen abgleichen"]
    C -->|"Abgleich mit neuen lokalen Artikeln"| F
    G["Neuer offener lokaler Artikel"] --> H{"Abgleich mit neuen lokalen Artikeln aktiv?"}
    H -->|"Nein"| I["Bleibt lokal"]
    H -->|"Ja"| J["Ausgehende Neuanlage vormerken und Alexa-Verknüpfung bestätigen"]
    J --> F
```

**Alexa als Eingang – empfohlen** ist der einfachste Modus. In Erweiterten Einstellungen lassen sich Quellen für eine weitere Nutzung behalten oder abhaken statt löschen. Diese Auswahl aktiviert **keinen** Abgleich. Wiederöffnen einer erhaltenen Quelle übernimmt sie nicht nochmals.

**Verknüpfte Artikel abgleichen** und **Abgleich mit neuen lokalen Artikeln** nutzen dieselben folgenden Regeln für verknüpfte Artikel. Der zweite sendet zusätzlich **künftig neu angelegte offene lokale Artikel**. Ein Moduswechsel überträgt keine vorhandenen lokalen Einträge.

| Ausgangspunkt Alexa | Ergebnis im Abgleichmodus |
| --- | --- |
| Neue Quelle mit gleichem passendem Artikelnamen | Lokale Anzahl einmal erhöhen. Mit aktivem Mengenabgleich Quellen zu einem numerischen Eintrag zusammenfassen. |
| Abhaken, auch wenn Alexa „Lösche Gurken“ so umsetzt | Standardmäßig den ganzen verknüpften Artikel und alle zugehörigen Alexa-Einträge endgültig löschen. Die andere erweiterte Option erledigt und erhält den lokalen Artikel. |
| Erledigte Quelle wieder öffnen | Erhaltenen lokalen Artikel öffnen, ohne seine Anzahl erneut zu addieren. Benötigt die Abhakregel mit Erhalten des Artikels. |
| Über Webseite/App endgültig löschen | Bei bestätigter Quelllöschung den ganzen verknüpften lokalen Artikel und weitere zugehörige Alexa-Einträge löschen, unabhängig von der Abhakregel. |

| Ausgangspunkt HA List Manager | Ergebnis im Abgleichmodus |
| --- | --- |
| Abhaken oder wieder öffnen | Denselben Status für alle zugehörigen Alexa-Einträge setzen. Die Rückmeldung eines lokalen Abhakens löst die Alexa-Löschregel nicht aus. |
| Endgültig löschen | Alle zugehörigen Alexa-Einträge endgültig löschen. |
| Anzahl von 5 auf 8 ändern | Mit aktivem Mengenabgleich Haupteintrag zu `8 Gurken` ändern. Ohne ihn den Alexa-Text unverändert lassen. |
| Neuen offenen lokalen Artikel anlegen | Nur **Abgleich mit neuen lokalen Artikeln** sendet ihn; **Verknüpfte Artikel abgleichen** behält ihn lokal. |

Mengenabgleich ist **standardmäßig an, empfohlen** und unter Erweiterten Einstellungen abschaltbar. Gesprochene Zahlwörter erkennen ist ein eigener Schalter: Für **fünf Gurken** aktivieren, damit kein Name wie **5 fünf Gurken** entsteht.

Eine verknüpfte Position umfasst die **gesamte lokale Anzahl**, auch manuelle Ergänzungen. Mehrere Quellen ergeben keine getrennt entfernbaren lokalen Einheiten.

## 3. Ein neuer lokaler Artikel an Alexa

Dieser Weg gilt nur bei **Abgleich mit neuen lokalen Artikeln**, aktivem Eingang und gültiger gespeicherter Quell-/Zielzuordnung.

```mermaid
flowchart TD
    A["Neuer offener Artikel wird in zugeordneter lokaler Liste gespeichert"] --> B["Ausgehenden Auftrag in derselben Datenbank speichern"]
    B --> C["Neuanlage einmal anfordern"]
    C --> D{"Neuer Alexa-Eintrag sicher bestätigt?"}
    D -->|"Ja"| E["Quelle und lokalen Artikel verknüpfen; Rückmeldung nicht erneut importieren"]
    E --> F["Gespeicherte Status-, Lösch- und Mengenregeln anwenden"]
    D -->|"Unklar oder widersprüchlich"| G["Auftrag zur Prüfung erhalten; nicht blind erneut senden"]
    G --> H{"Administrator prüft tatsächliche Alexa-Liste"}
    H -->|"Richtige neue Quelle verknüpfen"| E
    H -->|"Nicht erneut senden"| I["Lokalen und möglichen Alexa-Eintrag behalten; Duplikatschutz erhalten"]
```

Die erste Neuanlage sendet die numerische lokale Anzahl auch bei ausgeschaltetem späterem Mengenabgleich. Nach der Verknüpfung ändern weitere lokale Mengenänderungen den Alexa-Text nur mit aktivem Mengenabgleich.

Ausgehende Aufträge überstehen einen HA-Neustart. Keine Karte muss offen bleiben. Ein noch ungesendeter Auftrag kann abgebrochen werden. Ein bereits versuchter Auftrag mit unklarer Antwort wird nicht so wiederholt, als sei er nie gesendet worden: Amazon könnte ihn vor dem Antwortverlust bereits angenommen haben.

Öffne **Status → Ausgehende Übertragungen → Übertragung prüfen**. Als Kandidaten werden nur Alexa-Einträge nach dem Sendeversuch angeboten. Prüfe die tatsächliche Liste und wähle den zu diesem Auftrag gehörenden Eintrag. Die Verknüpfung legt keine zweite Quelle an. **Nicht erneut senden** erhält Artikel und Schutz vor verspäteten Duplikaten; gleichlautende unverknüpfte Quellen und weitere ausgehende Aufträge bleiben bis zur manuellen Verknüpfung zurückgehalten. Andere Artikelnamen werden normal verarbeitet.

Ob eine Cloudanfrage mit verlorener Antwort erfolgreich war, kann Software nicht sicher erraten. Dieser Prüfweg vermeidet eine willkürliche zweite Neuanlage. Teste den vollständigen Ablauf mit deiner tatsächlichen Alexa-Devices-Verbindung.

## 4. Ein vollständiges Beispiel

Einstellung: **Abgleich mit neuen lokalen Artikeln**, Mengenerkennung und Mengenabgleich **an**, Alias **Gurke / Gurken → Produkt Gurken**, zunächst leere Listen.

| Schritt | Lokale Liste | Alexa nach erfolgreicher Verarbeitung |
| --- | --- | --- |
| „Zwei Gurken“ sagen | Verknüpftes Produkt Gurken, Anzahl 2. | `2 Gurken`. |
| „Gurke“ sagen | Dasselbe Produkt, Anzahl 3. | Eine Quelle `3 Gurken`; zusätzliche Quelle zusammengefasst. |
| Lokalen Anzeigenamen ändern und Anzahl auf 5 erhöhen | Dieselbe Produktverknüpfung, lokaler Name bleibt, Anzahl 5. | Quelle folgt lokalem Text/Anzahl. |
| Separaten lokalen Artikel Tomaten, Anzahl 2, anlegen | Neue offene Tomaten, Anzahl 2. | `2 Tomaten` anlegen und verknüpfen. |
| Tomaten lokal abhaken | Tomaten erledigt. | Zugehörige Quelle erledigt; keine Schleife zurück zur Löschung. |
| „Lösche Gurken“ sagen und Alexa hakt ab | Standardregel löscht den ganzen Gurkenartikel. | Zugehörige Quelle(n) löschen; keine erledigten Gurken bleiben zurück. |

Der letzte Schritt löscht **alle fünf Einheiten**, auch lokal hinzugefügte. Wähle die andere erweiterte Abhakregel, wenn erledigte verknüpfte Artikel zum Wiederöffnen erhalten bleiben sollen.

**Zurück:** [Alexa-Einrichtung, Regeln, Screenshots und Fehlerhilfe](Alexa-DE).
