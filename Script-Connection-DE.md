# Skript-Anbindung

[English](Script-Connection) · **Deutsch**

[Startseite](Home-DE) · [Inventar](Inventory-DE) · [Schnellstart](Quick-Start-DE)

Ordne **jeder Liste ein Home-Assistant-Skript** zu und wähle die Ereignisse, die es ausführen sollen. Nutze es für Benachrichtigungen, Sprachausgaben oder eigene Folgeaktionen. Dasselbe Skript kann für mehrere Listen gewählt werden und erhält bei jedem Aufruf Listenname und Ereignis.

Die Anbindung läuft im **Backend**. Ein Dashboard muss dafür nicht geöffnet sein. To-do-Aufgaben bleiben von Produkten und Inventar unabhängig.

Dies ist von den [eingebauten Listenbenachrichtigungen](Notifications-DE) getrennt: Diese verwenden Versandziele und Listenzuordnungen statt eines eigenen Skripts. Sammeln und Wiederholungsversuche funktionieren unterschiedlich; die Einrichtung einer Funktion konfiguriert nicht automatisch die andere.

## 1. Einstellungen öffnen

Öffne in der Verwaltung **Listen** und nutze das **Skript-Symbol** neben der gewünschten Liste. Auch die Detailseite einer Liste hat einen Button **Skript-Anbindung**. Beim Inventar kannst du alternativ **Inventar** öffnen, die Liste auswählen und dort direkt Skript-Anbindung wählen.

Diese Einstellungen benötigen Administratorrechte. Sie gehören zur **Liste**, nicht zu einer einzelnen Dashboard-Karte.

1. Lege zuerst dein HA-Skript an oder verwende das Benachrichtigungsbeispiel unten.
2. Aktiviere **Skript-Anbindung aktivieren**.
3. Wähle das Skript im Feld **Home-Assistant-Skript**. Interne Listen- oder Produkt-IDs musst du nicht eingeben.
4. Markiere die gewünschten Ereignisse. **Alle Ereignisse auswählen** und **Keine Ereignisse auswählen** dienen als Abkürzungen.
5. Klicke auf **Speichern**. Für eine aktive Anbindung werden mindestens ein passendes Ereignis und ein verfügbares Skript benötigt.

Eine deaktivierte Anbindung behält ausgewähltes Skript und Ereignisse. Das Speichern führt das Skript nicht aus. Teste es anschließend durch eine ausgewählte Listenaktion.

![Vollständige deutsche Skript-Anbindung einer Einkaufsliste mit Beispielskript und Eintragsereignissen](images/de/script-shopping.png)

*Einkaufslisten und To-do bieten dieselben Eintragsereignisse. Das gezeigte Skript ist ein optionales Dokumentationsbeispiel; seinen Namen wählst du in Home Assistant. Es wird nicht automatisch mit der Integration installiert. Unten steht ein vollständiges Beispiel zum Selbstanlegen.*

## 2. Ereignisse auswählen

Die Checkboxen haben lesbare Beschreibungen. Dein Skript erhält in **`event`** eine feste Kennung. Sie ändert sich nicht mit der Oberflächensprache. Diese Kennungen sind übergebene Skriptwerte und keine zusätzlichen Automationstrigger, die du einrichten musst.

### Einkauf, Bring! und To-do

| `event` | Checkbox | Verwendung |
| --- | --- | --- |
| `item_added` | Eintrag hinzugefügt | Ein neuer Listeneintrag entsteht. |
| `item_removed` | Eintrag gelöscht | Ein Listeneintrag wird gelöscht; das ist etwas anderes als Erledigen. |
| `item_quantity_changed` | Anzahl geändert | Die Anzahl eines vorhandenen Eintrags ändert sich. |
| `item_renamed` | Eintrag umbenannt | Ein Eintrag erhält einen anderen Namen. |
| `item_completed` | Erledigt / gekauft | Ein Eintrag wird als erledigt oder gekauft markiert. |
| `item_reopened` | Wieder geöffnet | Ein erledigter Eintrag wird wieder geöffnet. |
| `item_updated` | Weitere Änderungen am Eintrag | Andere Änderungen wie Kategorie, Labels, Beschreibung oder Fälligkeitsdatum. |

Ändert eine gespeicherte Bearbeitung mehrere Felder, entsteht **ein Hauptereignis**. Die betroffenen Felder stehen in `changed_fields`. Erledigen/Wiederöffnen hat Vorrang vor Anzahl, dann folgen Umbenennen und weitere Änderungen. Ändern sich Name und Anzahl gemeinsam, entsteht beispielsweise `item_quantity_changed`, während beide Änderungen vermerkt werden. Nur „Umbenannt“ auszuwählen würde diese kombinierte Bearbeitung nicht erfassen.

Das Erledigen einer wiederkehrenden Aufgabe und eine getrennte Terminänderung sind unterschiedliche Änderungen. Die Terminänderung ist `item_updated` mit `due_at` in `changed_fields`. Eine Aktion mit mehreren Zutaten kann pro geänderter Zutat einen Aufruf erzeugen.

Ab **1.0.0b10** verwendet auch eine gespeicherte [Alexa-Übernahme](Alexa-DE) diese normalen Einkaufslistenereignisse: `item_added` bei einem neuen Eintrag oder `item_quantity_changed` beim Erhöhen einer vorhandenen Anzahl. Aktiviere das passende Ereignis an der Skript-Anbindung der Zielliste. Der Offline-Test und die Regelanzeige für Alexa erzeugen weder gespeicherte Eintragsänderungen noch Skriptaufrufe. Die Quellenbereinigung bei **Alexa als Eingang** erhält den lokalen Einkaufsartikel. Die zwei Abgleichmodi haben Regeln für Erledigen/Löschen, die die ganze verknüpfte Position betreffen können; der dritte Modus kann zusätzlich künftige neue lokale Artikel senden. Diese Synchronisationsmeldungen erzeugen kein weiteres Hinzufügen eines Einkaufsartikels. Siehe [Alexa-Anleitung](Alexa-DE#2-einen-von-drei-modi-wählen).

### Inventarlisten

Inventar-Anbindungen bieten drei Gruppen:

| Gruppe | `event` | Checkbox / Bedeutung |
| --- | --- | --- |
| Inventarbuchungen | `inventory_in` | Eingelagert – Bestand eingebucht. |
| Inventarbuchungen | `inventory_out` | Entnommen – Bestand ausgebucht. |
| Inventarbuchungen | `inventory_corrected` | Bestand korrigiert – tatsächlichen Bestand gesetzt. |
| Inventarbuchungen | `inventory_registered` | Produkt im Inventar erfasst – neue Inventarzuordnung einschließlich Anfangsbestand. |
| Inventarbuchungen | `inventory_removed` | Produkt aus Inventar entfernt – Inventarzuordnung entfernt. |
| Inventarbuchungen | `inventory_undo_completed` | Buchung rückgängig gemacht. |
| EAN und Scanner | `scanner_mode_changed` | Scannerziel oder Modus aktiviert – Inventarziel bzw. Buchungsmodus aktiviert. |
| EAN und Scanner | `scanner_disabled` | Scannerziel deaktiviert. |
| EAN und Scanner | `scan_needs_input` | Unbekannte EAN / Bestätigung / Warteliste – der Scan braucht Eingabe oder eine Entscheidung. |
| EAN und Scanner | `scan_error` | Scan fehlgeschlagen. |
| Nachbestellung | `restock_manual` | Manuell nachbestellt – manuelle Übertragung gelungen. |
| Nachbestellung | `restock_automatic` | Automatisch nachbestellt – automatische Übertragung gelungen. |
| Nachbestellung | `restock_lock_reset` | Nachbestellsperre zurückgesetzt – Sperre ausdrücklich aufgehoben. |

![Vollständige deutsche Inventar-Skript-Anbindung mit allen Buchungs-, Scanner- und Nachbestellereignissen](images/de/script-inventory.png)

*Alle drei Ereignisgruppen sowie Speichern und Abbrechen sind in einem durchgehenden Bild sichtbar. Skripte werden in Home Assistant gepflegt und nicht als Teil des Integrationspakets installiert.*

### Ein Scan ist keine zusätzliche Erfolgsmeldung

Ein erfolgreicher Scan zum Entnehmen von Milch erzeugt das Buchungsereignis **`inventory_out`**. Scanner-Rohdaten und erfolgreiche Produktsuche erzeugen keinen zweiten Erfolgsaufruf. Die neue Zuordnung eines Produkts zum Inventar verwendet **`inventory_registered`** und meldet nicht zusätzlich eine Einlagerung.

[Scanner](Scanners-DE) erklärt Hardware-Voraussetzungen, Zuordnung, QR-Modi und wartende Vorgänge.

Eine Nachbestellung ist eine eigene Aktion. Eine einzelne Entnahme kann daher berechtigt Folgendes auslösen:

1. `inventory_out` für die Bestandsänderung in Vorrat.
2. `restock_automatic` für die daraus folgende Übertragung aus Vorrat.
3. `item_added` oder `item_quantity_changed` in Einkauf, wenn auch dort das entsprechende Skriptereignis aktiviert ist.

Jede Anbindung filtert ihre eigenen Ereignisse. Hängt dasselbe Skript an beiden Listen, kann es für diese verschiedenen Aktionen mehrere Aufrufe erhalten. Wähle für eine einzelne gesprochene Buchungsbestätigung das Buchungsereignis und vermeide, zusätzlich jede Nachbestellung und Änderung der Zielliste vorzulesen.

## 3. Benachrichtigungsbeispiel ausprobieren

Dieses optionale Beispiel erzeugt oder aktualisiert ausschließlich eine **persistente Home-Assistant-Benachrichtigung**. Es ändert weder Listeneinträge noch Bestand oder Scannereinstellungen. **HA List Manager legt dieses Skript nicht automatisch für Benutzer an.**

### Im Home-Assistant-Skripteditor anlegen

Öffne **Einstellungen → Automatisierungen & Szenen → Skripte**, erstelle ein neues leeres Skript und öffne **In YAML bearbeiten**. Füge diesen vollständigen Block in dessen YAML-Editor ein und speichere ihn:

```yaml
alias: HA List Manager example
description: Zeigt das letzte HA-List-Manager-Ereignis als Home-Assistant-Benachrichtigung.
icon: mdi:message-badge-outline
mode: queued
max: 100
sequence:
  - action: persistent_notification.create
    data:
      notification_id: ha_list_manager_events_test
      title: "HA List Manager – {{ list_name | default('Skripttest', true) }}"
      message: |-
        {{ message | default('Der Benachrichtigungstest funktioniert. Verbinde das Skript für echte Listendaten mit einer Liste und führe eine ausgewählte Aktion aus.', true) }}

        **Zeit:** {{ now().strftime('%Y-%m-%d %H:%M:%S') }}
        {% if event is defined %}
        **Ereignis:** {{ event }}
        **Eintrag:** {{ name | default('–', true) }}
        **Anzahl:** {{ quantity | default('–') }}
        **Quelle:** {{ source | default('–', true) }}
        {% if stock_before is defined and stock_before != '' %}
        **Bestand:** {{ stock_before }} → {{ stock_after }}
        {% endif %}
        {% endif %}
```

Du kannst auch die [YAML-Datei für den Skripteditor öffnen](https://raw.githubusercontent.com/wiki/Nisbo/ha-list-manager/examples/list-script-notification-ui-de.yaml). Wenn du `scripts.yaml` direkt pflegst, verwende stattdessen die [scripts.yaml-Fassung](https://raw.githubusercontent.com/wiki/Nisbo/ha-list-manager/examples/list-script-notification-de.yaml). Füge deren benannten Eintrag in deine vorhandene Datei ein und lade HA-Skripte neu. Wähle **eine** Methode und überschreibe nicht deine bestehenden Skripte.

Die feste `notification_id` lässt jede neue Testnachricht die vorherige ersetzen, auch bei Aufrufen aus anderen Listen mit diesem Beispiel. Sie zeigt das letzte Ereignis und ist kein dauerhaftes Ereignisprotokoll. Siehe die offizielle [Anleitung zu persistenten Benachrichtigungen](https://www.home-assistant.io/integrations/persistent_notification/).

### Ein echtes Listenereignis testen

| Test | Auszuwählende Ereignisse | Aktion und Erwartung |
| --- | --- | --- |
| Einkauf | Hinzugefügt, Anzahl geändert, erledigt | Artikel hinzufügen, Anzahl ändern, als gekauft markieren. Die Nachricht zeigt jeweils das passende Ereignis. |
| To-do | Hinzugefügt, erledigt, wieder geöffnet | Aufgabe anlegen, erledigen und wieder öffnen. Das Ereignis ändert sich, ohne ein Produkt zu erzeugen. |
| Vorhandener Inventarartikel | Eingelagert und entnommen | Eine Einheit ein- und wieder ausbuchen. Die Meldung zeigt Buchung und Bestand vorher/nachher. Das sind echte Bestandsänderungen; prüfe zuerst die Nachbestellregeln. |
| Neue Inventarzuordnung | Erfasst | Neues Produkt mit Anfangsbestand zuordnen. Erwartet wird `inventory_registered`, nicht `inventory_in`. |
| Scanner-Rückmeldung | Ziel/Modus aktiviert, Eingabe nötig, Fehler | Passende Scanneraktion ausführen. Eine unbekannte EAN kann eine Prüfung benötigen und ist keine erfolgreiche Buchung. |
| Nachbestellung | Manuelle oder automatische Übertragung | Bewusst übertragen oder eine passende Entnahme ausführen. Erwartet werden übertragene Menge und Zielliste. Das erzeugt einen echten Einkaufswunsch. |

Du kannst das Beispiel zuerst direkt ausführen, um Benachrichtigungen zu prüfen. Ohne Ereignisvariablen erscheint nur der Ersatz-Testtext. Für die **Anbindung** wählst du es in HA List Manager und führst eine aktivierte Listenaktion aus. Das Beispielskript selbst meldet nur; die ausgewählte Listenaktion hat weiterhin ihre normalen Auswirkungen.

## 4. Variablen verstehen

Starte mit **`event`**, **`message`**, **`list_name`**, **`name`** und **`quantity`**. Eine einfache Benachrichtigung benötigt nicht jede Variable.

### Grunddaten des Ereignisses

| Variable | Bedeutung |
| --- | --- |
| `event` | Feste Ereigniskennung, etwa `inventory_out`. Für Bedingungen in neuen Skripten bevorzugen. |
| `message` | Fertiger Meldungstext aus den nativen HA-Übersetzungen in **HA-Systemsprache** – aktuell Deutsch oder Englisch. Er folgt weder der Wiki-Sprache noch der Profilsprache eines einzelnen Benutzers. Eigene Listen-/Produktnamen bleiben unverändert. |
| `list_name`, `list_id` | Liste, deren Anbindung läuft. Der Name eignet sich für lesbare Ausgabe; die ID steht für eigene Logik zur Verfügung. |
| `name` | Betroffener Artikel-, Aufgaben-, Produkt- oder Gruppenname, soweit anwendbar. |
| `quantity` | Aktuelle Anzahl bei Eintragsänderungen; tatsächliche Änderungsmenge bei Buchungen; übertragene Menge bei Nachbestellungen. Ein gelöschter Listeneintrag hat aktuell 0; seine frühere Anzahl steht in `previous_quantity`. |
| `previous_quantity`, `previous_name` | Frühere Werte, soweit die Eintragsänderung sie liefert. |
| `changed_fields` | Liste geänderter Feldnamen, zum Beispiel `['name', 'quantity']` oder `['due_at']`. |
| `source` | Herkunft der Aktion. Scanneraktionen verwenden `scanner`; gehe nicht davon aus, dass jedes Dashboard einen eigenen Herkunftswert hat. |
| `event_id` | Kennung dieses Aufrufs, nützlich zur Diagnose. Keine dauerhafte Ereignisverlaufs-API. |
| `timestamp` | UTC-Zeitpunkt der Vorbereitung der Skriptvariablen. `now()` im Beispiel zeigt stattdessen die lokale HA-Zeit. |

### Inventar-, Scanner- und Nachbestelldaten

| Variable | Bedeutung |
| --- | --- |
| `stock_before`, `stock_after` | Bestände, soweit mit der Inventaraktion übergeben. Null ist ein gültiger Wert. |
| `target_list_id`, `target_list_name` | Ziel-Einkaufsliste einer Übertragung. `list_name` bezeichnet weiterhin das Quellinventar. |
| `transfer_result` | `sent` bei erfolgreicher Nachbestellung; `kept`, wenn Rückgängig die zugehörige Einkaufsübertragung beibehält; andernfalls leer. |
| `scan_mode` | Scanneraktion: `add`, `remove`, `register` oder `correct`. |
| `scan_quantity` | Angeforderte Scannermenge. Sie kann von der tatsächlich geänderten Menge in `quantity` abweichen, etwa bei einer durch vorhandenen Bestand begrenzten Entnahme. |
| `scanner_id`, `scanner_address`, `scanner_source` | Scanneridentität bzw. -herkunft, soweit vorhanden. |
| `error` | Fehlertext, soweit die fehlgeschlagene Aktion ihn liefert. |

### Produkt- und Kompatibilitätsdaten

| Variable | Bedeutung |
| --- | --- |
| `category` | Kategoriename, soweit vorhanden. |
| `ean`, `is_ean` | Barcode und Kennzeichnung, ob einer vorhanden ist. Keine Voraussetzung für Aufgaben oder jedes Produkt. |
| `brand`, `product_quantity`, `image_url` | Produktdetails, soweit vorhanden. `product_quantity` ist die Packungsgröße wie `1 l`, nicht die Einkaufsanzahl. |
| `offer_only` | Ob die Ereignisdaten Nur kaufen, wenn im Angebot für den Einkaufsartikel kennzeichnen. |
| `mode` | Fachlicher Listentyp, etwa `shopping`, `todo` oder `inventory`. Für den Scanner-Buchungsmodus dient `scan_mode`. |
| `status` | Kompatibilitätsstatus für Skripte der ursprünglichen Karte. Soweit gleichwertig, bleiben bei Scannerbuchungen Werte wie `product_added`, `product_quantity_increased`, `product_quantity_decreased`; Übertragungen verwenden `transfer_sent`. Prüfe alte Bedingungen, statt jede frühere Browser-Zwischenstufe weiterhin vorauszusetzen. |
| `action`, `original_action` | Scannermodus, soweit vorhanden, sonst Ereigniskennung. |
| `list_entity` | Zugehörige HA-Entität, soweit vorhanden; bei Bring! die verknüpfte externe To-do-Entität. Kann leer sein. |
| `card_id` | Leer: Ein Backend-Aufruf gehört nicht zu einer bestimmten Dashboard-Karte. |

Nicht jedes Ereignis liefert jeden Wert. Nicht anwendbare Text-/Bestandsfelder sind häufig leer; Kennzeichnungen können `false`, Mengen `0` und `changed_fields` eine leere Liste sein. Verwechsle Bestand 0 nicht mit fehlenden Daten. Die Skript-Anbindung liefert kein `trigger`-Objekt.

## 5. Skript anpassen

### Nur automatische Nachbestellungen melden

Du kannst in der Anbindung nur **Automatisch nachbestellt** auswählen. Soll dasselbe Skript auch andere aktivierte Ereignisse verarbeiten, ergänze am Anfang seiner Sequenz eine Bedingung:

```yaml
sequence:
  - condition: template
    value_template: "{{ event | default('') == 'restock_automatic' }}"
  - action: persistent_notification.create
    data:
      notification_id: ha_list_manager_restock
      title: "Nachbestellung aus {{ list_name }}"
      message: "{{ quantity }} × {{ name }} → {{ target_list_name }}"
```

Das ist eine **Ersatzsequenz** für ein Skript, kein weiterer Block auf derselben YAML-Ebene. Artikel- und Zielname kommen aus dem Ereignis; eine interne Produkt-ID musst du nicht eingeben.

### Buchungs- und Scanner-Rückmeldungen vorlesen

Mit eingerichtetem TTS-Anbieter und Lautsprecher kann ein Skript `message` vorlesen. Mit Entnahme- und Scanner-Modus-Ereignissen sind etwa Rückmeldungen über eine Milch-Entnahme aus Vorrat oder die Aktivierung seines Einlagern-Modus möglich, jeweils in der HA-Systemsprache.

Lege in HA ein eigenes Skript mit diesem vollständigen YAML an. Ersetze **beide Platzhalter-Entitäts-IDs** durch deinen TTS-Anbieter und Lautsprecher. Wähle es danach für die passenden Inventarereignisse:

```yaml
alias: HA List Manager – Sprachausgabe
mode: queued
max: 100
sequence:
  - condition: template
    value_template: "{{ message | default('') | length > 0 }}"
  - action: tts.speak
    target:
      entity_id: tts.your_provider
    data:
      media_player_entity_id: media_player.your_speaker
      message: "{{ message }}"
```

Stimme TTS-Anbieter bzw. Stimme auf die HA-Systemsprache ab. Die Profilsprache eines Benutzers zu ändern ändert diese Backend-Meldungen nicht. TTS und Lautsprecher stammen aus anderen HA-Integrationen, nicht aus HA List Manager. Siehe die offizielle [TTS-Anleitung](https://www.home-assistant.io/integrations/tts/).

## 6. Ausführung und Fehlersuche

Nutze für schnelle Scans oder mehrere aufeinanderfolgende Änderungen den HA-Skriptmodus **Warteschlange** (`mode: queued`). Er arbeitet die Aufrufe nacheinander ab, statt im Einzelmodus weitere Aufrufe während der Ausführung zurückzuweisen. Das Beispiel erlaubt bis zu 100 laufende/wartende Aufrufe; auch das ist eine begrenzte Warteschlange.

| Symptom | Prüfen |
| --- | --- |
| Keine Nachricht | Anbindung aktiv, Liste aktiv, richtiges verfügbares Skript gewählt, passendes Ereignis markiert und Einstellungen gespeichert? Danach HA-Benachrichtigungen sowie Skript-Trace/Protokoll prüfen. |
| Direkter Skriptstart hat keine Artikeldaten | Erwartet: Direkte Ausführung liefert keine HA-List-Manager-Ereignisvariablen. Führe stattdessen eine gewählte Listenaktion aus. |
| Umbenennen löst ein reines Umbenennungsskript nicht aus | Hat dieselbe Bearbeitung auch Anzahl oder Erledigt-Status geändert und dadurch ein anderes Hauptereignis erzeugt? `changed_fields` prüfen. |
| Mehrere Meldungen nach einer Entnahme | Buchungs-, Nachbestell- und Ziellistenereignisse sind getrennte Aktionen. Eine feste Benachrichtigungs-ID zeigt nur die letzte. |
| Schnelle Aufrufe fehlen | Warteschlange verwenden und Warteschlangenlimit sowie Traces prüfen. |
| Einstellung vorhanden, Skript verschwunden | Das Skript wurde möglicherweise umbenannt, entfernt oder ist nicht verfügbar. Das aktuelle Skript erneut auswählen. |

Erfolgreiche Listen- und Bestandsänderungen werden bei fehlendem oder fehlerhaftem Skript nicht zurückgerollt. Fehler werden protokolliert; HA List Manager wiederholt den Aufruf nicht automatisch und verspricht keine dauerhafte Zustellung über Neustarts. Rekursive Aufrufe in dieselbe Skriptkette einer Liste werden zur Schleifenvermeidung übersprungen. Halte deine Folgeaktionen eindeutig und nutze diese Anbindung nicht als einziges Protokoll wichtiger Daten.

**Weiter:** [Inventar und Nachbestellung](Inventory-DE) · [Produkte](Products-DE) · [Kategorien-/Labelbeispiel](Categories-and-Labels-Example-DE).
