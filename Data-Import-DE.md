# Datenübernahme aus der ursprünglichen Karte

[English](Data-Import) · **Deutsch**

[Startseite](Home-DE) · [Schnellstart](Quick-Start-DE) · [Datensicherung](Backup-and-Restore-DE) · [Inventar](Inventory-DE)

Unter **HA List Manager → Datensicherung → Alte Karte importieren** kopierst du Daten aus `custom:ha-shopping-list-improved` in **neue lokale HA-List-Manager-Listen**. Die Datenübernahme benötigt einen Home-Assistant-Administrator.

Die alte Karten-YAML liefert Kategorien, konfigurierte Chips und unterstützte Darstellungseinstellungen. Die ausgewählte **Quell-To-do-Entität** liefert die eigentlichen Einträge. Die Quelle wird nur gelesen: Ihre Einträge werden weder gelöscht noch wird sie in eine HA-List-Manager-Liste umgewandelt. Danach besteht keine laufende Synchronisierung.

Eine Übernahme **ohne Listeneinträge** ist ebenfalls möglich. Sie erstellt leere Listen mit den Kategorien und konfigurierten Chips aus der YAML. Die Bestands-/Aufgabenquelle wird dafür weder benötigt noch gelesen. Eine zusätzlich ausgewählte EAN-Datenbank lässt sich trotzdem getrennt in die zentrale Produktdatenbank übernehmen.

Die Screenshots zeigen vollständige Importbereiche auf Deutsch mit neutralen Beispielen, ohne HA-Seitenleiste oder Accountnamen.

## 1. Den Umfang der Übernahme wählen

| Ziel | Übernommene Daten | Produktdatenbank |
| --- | --- | --- |
| Einkaufsliste | Namen, Anzahl, Erledigt-Status, Beschreibungen, Kategorien und die bisherige Angebotsmarkierung, sofern vorhanden. | Es werden keine Produkte erstellt oder automatisch verknüpft. |
| To-do-Liste | Aufgaben, Erledigt-Status, Beschreibungen, Kategorien, Fälligkeiten und unterstützte Wiederholungsintervalle. | Es werden keine Produkte erstellt. Aufgaben bleiben Aufgaben. |
| Inventar ohne EAN-Übernahme | Namen, Bestände einschließlich null, Kategorien und Ausblendungen. Gleichnamige Einträge derselben Kategorie werden zusammengefasst. | Erstellt neue einfache Produkte ohne EAN. Vorhandene Produkte werden weder automatisch wiederverwendet noch bearbeitet. |
| Inventar mit EAN-Übernahme | Bestände werden über eine ausdrückliche EAN oder einen eindeutigen Namen verknüpft. Mehrdeutige Treffer erfordern eine Auswahl in der Vorschau. | Übernimmt den ausgewählten alten EAN-Katalog in die zentrale Produktdatenbank. Vorhandene EAN-Produkte werden ohne Überschreiben ihrer Angaben wiederverwendet. |
| Jeder unterstützte Typ ohne Listeneinträge | Leere Liste mit YAML-Kategorien, Zuordnungsregeln, konfigurierten Chips und unterstützten Karteneinstellungen. | Es werden keine Bestände angelegt. Beim Inventar kann ein ausdrücklich ausgewählter EAN-Katalog zusätzlich übernommen werden. |

Konfigurierte Einkaufs-/Inventarchips werden zu listeneigenen Schnelleingaben. To-do-Chips werden zu Aufgabenvorlagen mit den unterstützten Kategorie- und Wiederholungsangaben. Nur im Browser gespeicherte Chips bleiben außen vor. Nicht übertragbare Zusatzangaben eines Chips werden in den Hinweisen genannt.

EAN-Daten sind optional: Der einfache Inventarimport bleibt erhalten, wenn **EAN-Datenbank übernehmen** ausgeschaltet ist. **Variantengruppen, Mindestbestände und Nachbestellregeln** werden in beiden Varianten nicht wiederhergestellt. Freie Inventarbeschreibungen, Browserchips, lokale EAN-Dateien und alte Transferlisten bleiben ausgeschlossen. Der Import fragt keine Open-Food-Facts-Daten ab.

## 2. Die bisherige Kartenkonfiguration einlesen

1. Kopiere die YAML der alten Karte aus ihrem Dashboard-Editor oder speichere sie als `.yaml`-/`.yml`-Datei.
2. Öffne unter Datensicherung den Tab **Alte Karte importieren**.
3. Füge die YAML ein oder nutze **YAML-Datei auswählen**.
4. Verwendet die Konfiguration `category_file` oder `chip_file`, lade die zugehörigen Textdateien ausdrücklich über **Dateien hinzufügen** hoch.
5. Klicke auf **Konfiguration prüfen**. Dabei werden noch keine Listen oder Produkte angelegt.

![Vollständige deutsche Importeingabe mit YAML-Feld, optionalen Kategorie-/Chip-Dateien und Konfiguration prüfen](images/de/import-setup.png)

Du kannst eine einzelne Karte oder eine YAML-Liste mehrerer Karten angeben. Verknüpfte Dateipfade und URLs werden **nicht automatisch abgerufen**. Der hochgeladene Dateiname muss zur Referenz passen. Prüfe einen Hinweis auf eine fehlende Datei, bevor du fortfährst; andernfalls fehlen deren Definitionen bei der Übernahme.

Entferne alte Zugriffstoken, bevor du eine Konfiguration mit anderen teilst. Der Importer verwirft Zugangsdaten-Einstellungen, statt sie in die neue Karte zu übernehmen. Öffentliche Beispiele dürfen niemals ein echtes Token enthalten.

### Ein einfaches Inventarbeispiel

```yaml
type: custom:ha-shopping-list-improved
entity: todo.vorrat
mode: inventory
title: Vorrat
chips: Milch, Wasser
categories:
  - name: Getränke
    icon: mdi:bottle-soda
    bgcolor: darkblue
    items:
      - Milch
      - Wasser
```

Die Einträge und ihre Bestände stammen aus `todo.vorrat`, nicht aus der `items`-Liste unter der Kategorie. Diese Kategorienliste enthält **Zuordnungsregeln**, wie unten erklärt.

## 3. Quellen, Namen und Listentyp bestätigen

Bei **Mit Einträgen aus To-do-Listen** wählst du für jede Karte die Quell-Entität aus und prüfst den **Namen der neuen Liste**. Die aus der YAML vorgeschlagene Quelle lässt sich durch eine verfügbare Quell-Entität dieser HA-Installation ersetzen.

![Vollständige deutsche Quellenauswahl mit Übernahmeart, Zieltyp, Quell-Entität und neuem Listennamen](images/de/import-sources.png)

Eine Karte mit `mode: todo` bleibt To-do. Eine Karte mit `mode: inventory` wird als **Inventar** erkannt. Eine Einkaufskarte, auch eine ohne `mode`, bietet **Als Listentyp übernehmen** mit Einkaufsliste oder Inventar. Die optionalen EAN-Felder erscheinen nur, wenn Inventar ausgewählt ist.

Beispielsweise kann eine alte Gefrierschrankkarte als Vorrat benutzt worden sein, ohne tatsächlich Inventarmodus anzugeben. Wähle ausdrücklich Inventar, wenn ihre Mengen zu Beständen werden sollen. Andernfalls wird sie als Einkaufsliste übernommen. Der Importer errät das nicht anhand ihres Titels.

Mehrere Karten derselben ursprünglichen Quelle werden zu **einer neuen Liste** zusammengefasst. Gib ihnen denselben neuen Namen und Zieltyp. Getrennte Quelllisten werden zu getrennten neuen Listen. Vorhandene HA-List-Manager-Listen werden nicht zusammengeführt oder ersetzt; neue Namen müssen eindeutig sein.

### Optionale EAN-Datenbank

Aktiviere beim Zieltyp Inventar **EAN-Datenbank übernehmen** und wähle die **Bisherige EAN-To-do-Datenbank** aus. Die normale Home-Assistant-Entitätsauswahl zeigt verfügbare To-do-Entitäten. Enthält die YAML `ean_database_entity`, wird diese Quelle vorgeschlagen. Die Übernahme selbst bleibt **ausgeschaltet, bis du sie aktivierst**. Wähle die bisherige eigene EAN-Datenbank, nicht die Inventarliste oder Transferliste.

![Vollständiger deutscher Inventar-Quellbereich mit aktivierter EAN-Übernahme und ausgewählter Datenbank](images/de/legacy-ean-import-source.png)

Übernommen werden EAN, eigener und originaler Produktname, Marke, Packungsmenge und Bild-URL aus den gespeicherten Produktdatensätzen. Es wird **der gesamte ausgewählte Katalog** übernommen, auch Produkte ohne aktuellen Bestand. Diese stehen danach unter [Produkte](Products-DE) und bei der Suche in Einkaufslisten zur Verfügung. Für sie werden keine erfundenen Inventareinträge angelegt.

Vorhandene Produkte werden anhand **derselben EAN** wiederverwendet, nicht allein anhand des Namens. Ihre Namen, Marken, Packungsmengen und weiteren Angaben bleiben unverändert. Die Produktvorschau zeigt die vorhandenen Angaben, die tatsächlich verwendet werden. Produkte ohne passende vorhandene EAN werden einmal in der zentralen Datenbank angelegt.

Kategorienamen aus dem EAN-Katalog werden zu gespeicherten Definitionen und Produktvorgaben **dieser importierten Inventarliste**. Sie erzeugen keine globalen Vorgaben und ändern keine Kategorien bestehender Listen. Das Produkt selbst bleibt für alle Listen verfügbar.

### Ohne Einträge

Wähle **Ohne Listeneinträge**, um die Bestands-/Aufgabenquelle nicht zu lesen. Ihre Auswahl wird ausgeblendet. Auch eine nicht mehr vorhandene bisherige Quell-Entität ist dann unnötig. Zieltyp und neuen Listennamen legst du weiterhin fest.

![Vollständige deutsche Bestätigung mit Ohne Einträge und ohne Quellenauswahl](images/de/import-empty.png)

Dabei werden keine Listeneinträge oder Inventarbestände erstellt. Kategorien und konfigurierte Chips werden weiterhin übernommen. Ist beim Zieltyp Inventar **EAN-Datenbank übernehmen** aktiviert, wird diese getrennte Quelle weiterhin gelesen und ihre Produkte werden zentral übernommen. Karten mit derselben ursprünglichen Entität teilen sich nach wie vor ein Ziel; Karten ohne ursprüngliche Entität erhalten getrennte Ziele.

## 4. Kategorien, Farben und Zuordnungsregeln verstehen

Kategorien aus der YAML werden als gespeicherte Kategorien **dieser neuen Liste** angelegt. Unterstützte Icons und Hintergrundfarben werden übernommen. CSS-Farbnamen wie `red`, `green` und `darkblue` werden in das unterstützte RGB-Farbformat umgewandelt. Transparenz wird nicht unterstützt; eine betroffene Farbe verwendet die Standardfarbe und erzeugt einen Hinweis.

Die bisherigen `items` einer Kategorie werden zu **Namens-Zuordnungsregeln**. Beispiel:

```yaml
- name: Getränke
  items:
    - Milch
    - Wasser
```

Damit werden passende Einträge unter Getränke eingeordnet. Auch bei passenden künftigen Ergänzungen kann die neue Liste diese Kategorie zuordnen. Dadurch werden **weder Milch-/Wasser-Produkte noch Listeneinträge angelegt**. Eine ausdrücklich am Quelleintrag codierte Kategorie hat bei der Übernahme Vorrang vor der Namensregel. Nicht unterstützte Platzhalterregeln werden gemeldet, statt unbemerkt in eine andere Zuordnungslogik umgewandelt zu werden.

Ein Quelleintrag kann außerdem einen Kategorienamen besitzen, der weder in der YAML noch in einem ausgewählten EAN-Katalog steht. Dieser bleibt als **dynamische Kategorie** erhalten. Er wird dadurch weder zu einer gespeicherten Definition noch zu einer Produktvorgabe. Für Kategorien aus dem EAN-Katalog gilt die oben beschriebene listenspezifische Übernahme. Siehe [Kategorien](Categories-DE#dynamische-kategorien).

Ab **1.2.0b1** können importierte exakte Regelnamen wie `Milch` und `Wasser` als Tippvorschläge und optional als Kategoriechips in der Einkaufskarte erscheinen. Frühere Importe enthalten diese Regeln bereits. [Kategorieregeln als Schnelleingaben](Chips-Dishes-and-Recipes-DE#kategorieregeln-als-schnelleingaben)

Neue importierte Listen verwenden zunächst ihre eigenen übernommenen Definitionen. Globale und listentypbezogene Kategorien, Labels und Chips sind dort anfangs deaktiviert, damit fremde Definitionen das Ergebnis nicht verändern. Aktiviere die gewünschten Geltungsbereiche später in den Backend-Einstellungen der Liste.

## 5. Die Vorschau prüfen

Klicke auf **Übernahme prüfen** und kontrolliere jede neue Liste. Klappe Kategorien, Chips & Vorlagen sowie Einträge auf, um die Inhalte zu prüfen. Die Überschriften nennen die vollständigen Anzahlen. Damit große Vorschauen handhabbar bleiben, zeigt jeder Bereich höchstens **20 Beispiele pro Liste**. Das ist eine Anzeigegrenze, keine Begrenzung auf 20 übernommene Einträge. Bei den Importhinweisen werden höchstens 100 einzelne Hinweise angezeigt.

![Vollständige deutsche Importvorschau mit Inventaranzahlen, Kategorien, Chips, Einträgen und Bestätigung](images/de/import-preview.png)

### Einfaches Inventarbeispiel: EAN-Übernahme ausgeschaltet

| Bisherige Einträge | Neues Inventar |
| --- | --- |
| Milch, Getränke, Bestand 3 und Milch, Getränke, Bestand 2 | Ein neues Milch-Produkt unter Getränke, Bestand **5**. |
| Wasser, Getränke, Bestand 0, ausgeblendet | Wasser bleibt bei **0** und ausgeblendet. |
| Milch in einer anderen Kategorie | Bleibt ein getrennter Inventarartikel mit einem eigenen neuen Produkt. |

Beim Namensvergleich werden Groß-/Kleinschreibung und mehrfache Leerzeichen vereinheitlicht. Auch die Kategorie muss übereinstimmen. Vorhandene gleichnamige Produkte bleiben unangetastet; der Import erstellt bewusst neue einfache Produkte. So muss er nicht erraten, welche frühere EAN-Variante zu einem vorhandenen Produkt gehört. Die Kategorie gehört zum übernommenen Inventareintrag; gemeinsame Produkt-Kategorievorgaben werden dadurch nicht angelegt.

Die alte Karte hat den To-do-Status **erledigt** zum Ausblenden von Inventarartikeln verwendet. Waren alle zusammengefassten Varianten ausgeblendet, bleibt das Ergebnis ausgeblendet. Werden sichtbare und ausgeblendete Varianten zusammengefasst, bleibt das Ergebnis **sichtbar**, enthält deren gesamten Bestand und erzeugt einen Prüfhinweis. Bestand null bleibt in beiden Fällen erhalten.

### Inventar mit EAN-Daten

Die Vorschau trennt die neue Inventarliste vom Bereich **Zentrale Produktdatenbank**. Dort steht, wie viele EAN-Produkte neu angelegt werden oder bereits vorhanden sind. Höchstens 20 Produkte werden beispielhaft gezeigt; übernommen wird trotzdem der vollständige ausgewählte Katalog.

![Vollständige deutsche EAN-Vorschau mit Inventarzuordnung und zentralen Produktanzahlen](images/de/legacy-ean-import-preview.png)

Die Bestandsverknüpfung erfolgt in dieser Reihenfolge:

1. Eine in der alten Inventarvariante gespeicherte EAN bestimmt das Produkt direkt.
2. Andernfalls kann ein eindeutig passender Produktname das Produkt bestimmen. Beim Vergleich werden Groß-/Kleinschreibung und Leerzeichen vereinheitlicht.
3. Gehört derselbe Name zu mehreren EANs, wähle unter **Inventarprodukte zuordnen** das passende Produkt oder **Als einfaches Produkt behalten (ohne EAN)**. Erzeuge danach über **EAN-Zuordnungen prüfen** eine neue Vorschau.

Zwei alte Milch-Einträge mit ausdrücklich unterschiedlichen EANs behalten zum Beispiel ihre eigenen Bestandsdatensätze. Einträge derselben EAN werden zu einem Bestand zusammengefasst. Ein einfacher Milch-Eintrag mit Bestand 3 und zwei möglichen EANs wird **nicht** mit je Bestand 3 auf beide Produkte kopiert: Wähle, welchem Produkt der Bestand gehört, oder behalte einen einfachen Datensatz. Mengen werden weder geraten noch automatisch verteilt.

Solange Zuordnungen offen sind, bleibt die Übernahme gesperrt. Es erscheinen jeweils höchstens **20 mehrdeutige Einträge**, offene zuerst. Kläre bei großen Übernahmen die sichtbaren Fälle und prüfe erneut, um den nächsten Block zu erhalten. Bisherige Auswahlen bleiben erhalten. Ein ungültiger Katalogdatensatz wird mit Quelle, Eintrag und Feld gemeldet; korrigiere ihn vor dem nächsten Versuch.

Mindestbestände, Variantengruppen und automatische Nachbestellungen musst du anschließend in der neuen Verwaltung einrichten.


## 6. Die gruppierten Importhinweise lesen

Die Hinweise erklären, **warum** eine Option geändert oder ausgelassen wird und was als Nächstes zu tun ist. Klappe nur die benötigten Gruppen auf. Zusammengehörige Optionen teilen sich eine Erklärung. Darunter stehen der lesbare Kartenname und die betroffenen Einstellungsnamen. Die Anzahl zählt Hinweise/Einstellungen, nicht zwangsläufig getrennte Fehler oder verlorene Einträge.

![Vollständige deutsche Importhinweise mit aufgeklapptem Grund und betroffenen Optionen](images/de/import-warnings.png)

| Gruppe | Bedeutung und Beispiel |
| --- | --- |
| Bitte prüfen | Konflikt oder unvollständige Eingabe prüfen, etwa gemischte sichtbare/ausgeblendete Inventarvarianten oder eine fehlende verknüpfte Datei. |
| Zugangsdaten verworfen | Alte Token werden bewusst nicht gespeichert. Die Integration nutzt die angemeldete HA-Sitzung. |
| Inventarübernahme | Erklärt einfache oder EAN-verknüpfte Produkte, summierte Bestände und bewusst ausgelassene Inventareinstellungen. |
| Im Backend einrichten | Benachrichtigungen, Scannerziele und Listenskripte verwenden zentrale Einstellungen. Diese Verbindungen werden durch den Import weder angelegt noch aktiviert. |
| Darstellung im Karteneditor prüfen | Das neue Layout hat eigene Optionen. Bisherige Pixelgrößen, HTML-Untertitel und ähnliche Angaben werden nicht direkt übertragen. |
| Automatisch angepasst | Ein kompatibler Wert wird umgewandelt, etwa die Chipposition `auto_panel` zu `auto`. |
| Bewusst nicht übernommen | Daten oder Funktionen außerhalb der gewählten Übernahme, etwa Browserchips, lokale EAN-Dateien und Transferlisten. Eine alte EAN-To-do-Quelle wird nur nach ausdrücklicher Auswahl beim Inventar gelesen. |
| Noch keine automatische Zuordnung | Der Importer kann diese Einstellung noch nicht übersetzen. Die neue Vorgabe gilt. Das bedeutet **nicht automatisch**, dass die Funktion fehlt. |

PDF-Export ist beispielsweise in den neuen Karten vorhanden, sein alter Optionsname wird aber noch nicht automatisch zugeordnet. Richte ihn im neuen Karteneditor ein. Der bisherige interaktive HTML-/Offline-Export fehlt derzeit in den neuen Karten. Sein Hinweis erklärt daher eine andere Einschränkung. „Nicht übernommen“ bedeutet also nicht bei jeder alten Option dasselbe.

## 7. Neue Listen erstellen und Karten hinzufügen

1. Prüfe Vorschau und Hinweise.
2. Bestätige das Anlegen der angezeigten Listen und die Übernahme ihrer Daten einschließlich ausgewählter EAN-Produkte.
3. Klicke auf **Listen anlegen und übernehmen** und warte auf **Datenübernahme abgeschlossen**.
4. Kontrolliere das Ergebnis über **Liste öffnen** im Backend.
5. Nutze **YAML kopieren**, um die erzeugte Kartenkonfiguration in dein Dashboard einzufügen. Sie enthält den neuen Kartentyp und Listenverweis. Interne IDs musst du nicht selbst eingeben.

![Vollständiger deutscher Importabschluss mit angelegter Liste, Sicherungsverweis und neuer Karten-YAML](images/de/import-result.png)

Vor der Datenbankänderung entsteht eine **Sicherung vor Datenübernahme**. Sie bleibt unter Sicherungen erhalten und lässt sich dort herunterladen, wiederherstellen oder löschen. Eine Wiederherstellung ersetzt die gesamte Integrationsdatenbank und nicht nur die importierte Liste. Siehe [Datensicherung](Backup-and-Restore-DE).

Der Import löst keine Skripte, Benachrichtigungen oder automatische Nachbestellung aus. Richte nach der Kontrolle bei Bedarf [Scanner](Scanners-DE), [Skript-Anbindung](Script-Connection-DE), [Benachrichtigungen](Notifications-DE) und [Inventar-Nachbestellung](Inventory-DE#4-automatische-nachbestellung-konfigurieren) ein. Diese werden nicht anhand der alten YAML aktiviert.

Unterstützte Darstellungsoptionen stehen in der erzeugten Karten-YAML. Prüfe ausgelassene oder angepasste Optionen im neuen Editor. Deine bisherigen Dashboard-Karten werden nicht automatisch ersetzt. Behalte die alte Quelle, bis du die neuen Listen kontrolliert hast. Wann alte Karten und Quellen entfernt werden, entscheidest du selbst.

## 8. Ablauf, geänderte Quellen und Wiederholungen

Die vorbereitete Konfiguration und Vorschau laufen nach **20 Minuten** ab. Nach einem HA-Neustart oder Browser-Neuladen musst du die YAML ebenfalls erneut einlesen. Dabei geht nur die unvollendete Vorbereitung verloren. Eine abgeschlossene Übernahme und ihre Sicherung werden dadurch nicht entfernt.

Ändern sich Bestands-/Aufgabeneinträge oder der ausgewählte EAN-Katalog zwischen Vorschau und Übernahme, wird die Ausführung abgelehnt. Beide Quellen werden vor Sicherung und Datenbankschreibzugriff erneut geprüft. Erzeuge eine neue Vorschau und kontrolliere sie erneut. Wird ein Übernahmeaufruf mit **derselben noch gültigen Vorschau** wiederholt, liefert er einen bereits abgeschlossenen Import zurück, statt doppelte Listen anzulegen. Eine vollständig neu gestartete Übernahme ist davon getrennt und kann unter einem anderen Namen eine weitere Kopie erstellen.

Ein Prüf- oder Lesefehler ist keine teilweise Übernahme. Behebe das gemeldete Problem und prüfe erneut. Grenzen sind unter anderem **20 Karten**, **256 KiB YAML**, **256 KiB pro Zusatzdatei** und **insgesamt 20.000 Quelleinträge**. Geprüft werden die tatsächlichen vollständigen Anzahlen, nicht nur die sichtbaren Beispiele.

**Weiter:** [Inventar](Inventory-DE) · [Einkaufslisten](Shopping-Lists-DE) · [To-do-Listen](To-do-Lists-DE) · [Datensicherung](Backup-and-Restore-DE).
