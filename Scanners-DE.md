# Scanner, QR-Modi und wartende Scans

[English](Scanners) · **Deutsch**

[Startseite](Home-DE) · [Produkte](Products-DE) · [Inventar](Inventory-DE) · [Skript-Anbindung](Script-Connection-DE)

HA List Manager verarbeitet unterstützte Scannerereignisse zentral im **Backend**. Vorhandene Inventarbestände lassen sich ohne geöffnetes Dashboard buchen. Mehrere offene Karten erzeugen nicht jeweils einen eigenen Buchungslistener. Braucht ein Scan eine Entscheidung, bleibt er zur Prüfung verfügbar, statt den Bestand unbemerkt zu verändern.

**Berechtigungen:** Admins melden Geräte an und konfigurieren Zuordnung und Standardziele. Normale angemeldete Benutzer können eine Inventarkarte als Scannerziel aktivieren, ihren Modus wechseln und dort angebotene Vorgänge bearbeiten. Das gemeinsame aktive Ziel wirkt sich auf andere Benutzer und entsprechend zugeordnete Scanner aus. Siehe [Berechtigungen](Backend-Settings-DE).

**Aktueller Umfang:** Der dedizierte Bluetooth-Scannerablauf zielt auf **Inventarlisten**. Normale Hardware-Scans werden nicht direkt an Einkaufs- oder To-do-Listen geleitet. Eine Entnahme kann über die konfigurierte [Inventarnachbestellung](Inventory-DE) einen Einkaufsauftrag erzeugen. Kamerascans innerhalb einer Dashboard-Karte sind ein eigener Ablauf.

## 1. Unterstützten Scanner mit Home Assistant verbinden

Für den **Eyoyo EY-015P im Bluetooth-LE-Modus** nutzt du die separate Integration **Eyoyo EY-015P Barcode Scanner (BLE)**. Ein HA-Bluetooth-Adapter oder geeigneter ESPHome-Bluetooth-Proxy muss in Reichweite sein. Beachte die [Installations- und Kopplungsanleitung der Hardwareintegration](https://github.com/lyntoo/eyoyo-ey015p-ble-ha).

HA List Manager lauscht auf das Ereignis **<code>eyoyo_barcode_scanned</code>**. Sein Feld <code>code</code> enthält den gelesenen Wert, <code>address</code> identifiziert das Gerät. Eine gewöhnliche Bluetooth-Tastatur-/HID-Verbindung ist nicht dieselbe Ereignisanbindung.

Die Geräteadresse findest du in der Scannerintegration oder indem du in den HA-Entwicklerwerkzeugen auf <code>eyoyo_barcode_scanned</code> lauschst und einen Barcode liest. Verwende die Adresse **deines Scanners**, nicht einen Platzhalter oder eine Beispieladresse aus dem Formular.

### MQTT- und Entitätsquellen

Wähle beim Anlegen des Geräts die passende **Scannerquelle**:

| Quelle | Einrichtung |
| --- | --- |
| **MQTT (generisch)**, seit **1.1.0 Beta 2** | Aktiviere MQTT in Home Assistant und trage das Topic ein. Wähle einfachen Text für einen Barcode allein oder JSON und gib den Pfad zum Barcode-Feld an. Wenn mehrere Scanner auf dasselbe JSON-Topic schreiben, hinterlege für jeden ein Unterscheidungsmerkmal. Eine optionale Scan-ID hilft, Wiederholungen zu erkennen. Gespeicherte Retain-Nachrichten werden ignoriert. |
| **Home-Assistant-Entität**, seit **1.1.0 Beta 4** | Wähle die Scanner-Entität. Lass das Barcode-Attribut leer, um den Zustand zu lesen, oder gib das passende Attribut ein. Ein optionales Scan-ID-Attribut erlaubt einen erneuten Scan desselben Barcodes mit neuer ID. Vorhandene Startwerte werden ignoriert. |
| **USB 2 MQTT Scanner**, seit **1.1.0 Beta 4** | Aktiviere MQTT Discovery am Scanner und wähle seinen erkannten **Last-scan-Sensor**. Die Integration liest Barcode und Scan-ID aus dessen Attributen. |

Melde jeden physischen Scanner über eine Quelle an, um doppelte Buchungen zu vermeiden. Die folgenden Zieleinstellungen greifen, sobald HA List Manager das Gerät erkannt hat.

## 2. Gerät in HA List Manager anmelden

Öffne in der Admin-Verwaltung **Scanner → Geräte → Scanner anlegen**.

| Option | Eingabe oder Auswahl |
| --- | --- |
| Name | Lesbarer Name, etwa Küchenscanner. |
| Scannerquelle | Verbindungsart wählen und die dazugehörige Adresse, das Topic oder die Entität eintragen. |
| Scanner aktiviert | Erlaubt Buchungen dieses physischen Geräts. Unbekannte oder deaktivierte Geräte werden als ignoriert protokolliert und ändern keinen Bestand. |
| Zuordnung | Aktives Ziel/Standardziel oder festes Inventar mit fester Aktion. |

Wähle die Zuordnung, vervollständige ihre Felder und **Speichern**. Das bloße Anmelden eines Geräts bucht keinen Bestand.

### Variante A: aktives Ziel, sonst Standardziel

Wähle **Aktive Karte / Standardziel**, wenn derselbe Scanner zwischen Inventaren oder Buchungsmodi wechseln soll.

![Vollständiger deutscher Scannerdialog mit aktiver oder Standard-Zuordnung](images/de/scanner-active.png)

*Das Beispiel verwendet einen neutralen Gerätenamen. Trage vor dem Speichern die Adresse deines eigenen Geräts ein.*

Für diese Zuordnung verwendet HA List Manager:

1. Das **gemeinsame aktive Inventarziel mit seiner Aktion**, sofern eines ausgewählt ist.
2. Sonst **Standardinventar und Standardaktion** aus den Einstellungen.
3. Liefert beides kein gültiges Ziel mit Aktion, erscheint im Verlauf ein Fehler wegen fehlendem Ziel; Bestand wird nicht gebucht.

Eine offene Karte ist nicht automatisch das aktive Ziel. Nutze in den Modusoptionen **Diese Inventarliste als Scannerziel aktivieren**. Wechselst du den Modus einer bereits aktiven Inventarkarte, ändert sich auch ihre Scanneraktion.

Es gibt **ein gemeinsames aktives Ziel**, nicht ein eigenes pro Browser oder dynamisch zugeordnetem Scanner. Ein Wechsel betrifft alle Geräte mit dieser Zuordnung. Der Tab Geräte zeigt das aktive Ziel. Fest zugeordnete Scanner sind davon unabhängig.

### Standardziel konfigurieren

Öffne **HA List Manager → Einstellungen → Standardziel für Scanner**. Wähle **Standard-Inventarliste** und **Standardaktion** und nutze am Seitenende **Einstellungen speichern**.

![Deutsche Scanner-Standardeinstellungen mit neutralem Inventarziel und Aktion](images/de/scanner-default.png)

*Die gezeigten Einstellungen verwenden das neutrale Beispiel Vorrat. Prüfe die Standardaktion vor dem Speichern.*

**Das Deaktivieren des aktiven Ziels deaktiviert weder den Scanner noch diesen Rückfallwert.** Ist ein Standardziel gesetzt, verwenden Scans es danach wieder. Deaktiviere das Gerät unter Geräte, wenn dieser physische Scanner nicht mehr buchen soll.

### Variante B: feste Inventarliste und Aktion

Wähle **Feste Liste und Aktion** für ein Gerät mit dauerhafter Aufgabe, etwa einen Vorratsscanner, der immer einlagert.

![Vollständiger deutscher Scannerdialog mit fester Inventarliste und Einlagern-Aktion](images/de/scanner-fixed.png)

Ein fest zugeordneter Scanner ignoriert das aktive Ziel, das Standardziel **und die QR-Moduscodes des Inventars**. Ändere seine Zuordnung im Backend, wenn er diesen Steuersignalen folgen soll. So leitet ein gemeinsamer Moduswechsel ein absichtlich fest zugeordnetes Gerät nicht versehentlich um.

## 3. Buchungsmodus wählen

| Modus | Wirkung eines Produktscans |
| --- | --- |
| Einlagern | Erhöht vorhandenen Bestand um die angeforderte Anzahl. Eine neue Inventarzuordnung braucht zunächst eine Prüfung. |
| Entnehmen | Verringert den Bestand der gescannten Produktvariante. Fehlender oder unzureichender Bestand braucht eine Prüfung, statt unbemerkt negativ zu werden. |
| Erfassen | Nimmt ein fehlendes Produkt nach Prüfung ins Inventar auf, normalerweise mit Bestand 0. Ein schon erfasster Artikel wird durch erneutes Erfassen nicht einfach erhöht. |
| Korrigieren | Braucht einen neuen tatsächlichen Bestand. Ohne diesen Wert wartet der Scan auf eine Eingabe in der Oberfläche. |

Ein Produktscan des Hardwareereignisses steht normalerweise für **eine Einheit**. Die Simulation kann eine andere Anzahl senden. Ein Barcode identifiziert das Produkt. Er bedeutet nicht automatisch, dass du einen Sechserpack gekauft hast, sofern du diese Anzahl nicht ausdrücklich angibst oder ein entsprechendes Packungsprodukt verwendest.

Ist in der Inventarkarte ein Modus-Timeout eingestellt, kann ihr laufender Timer zum Startmodus zurückkehren und ein aktives Scannerziel entsprechend umstellen. Prüfe bei der Einrichtung Ziel/Aktion unter Geräte und im Scanverlauf.

## 4. Vier Inventar-QR-Codes verwenden

Öffne in der Inventarkarte **Aktionen → QR-Codes für Buchungsmodi**.

![Vollständiger deutscher QR-Dialog für Einlagern, Entnehmen, Erfassen und Korrigieren](images/de/scanner-qr.png)

*Die abgebildeten Codes gehören zu einem Dokumentationsinventar. Erzeuge sie in **deiner eigenen Inventarkarte**. Ihre Listenreferenz gehört zur jeweiligen Installation; die Wiki-Abbildung ist kein Steuerblatt für dein Inventar.*

Lies den passenden Code mit einem aktivierten, dynamisch zugeordneten Scanner. Dadurch werden **diese Inventarliste und diese Aktion** zum gemeinsamen aktiven Ziel. Es wird **noch kein Artikel gebucht**. Erst der folgende Produktbarcode verwendet das gewählte Ziel und den Modus.

Beispiel: Lies den **Entnehmen**-Code von Vorrat und danach den Milchbarcode. Du musst keine interne Listen-ID eintippen. Fest zugeordnete Scanner ignorieren diese Steuercodes und behalten ihre konfigurierte Zuordnung.

Die Kopplungs-/Einrichtungscodes von Eyoyo und die Inventarcodes von HA List Manager dienen unterschiedlichen Zwecken: Kopple die Hardware nach ihrer eigenen Anleitung und nutze anschließend HA-List-Manager-Codes für Inventarziel und Modus.

### QR-Codes für HA-Skripte

Öffne seit **1.1.0 Beta 6** unter **Scanner → Skript-QR-Codes** die Code-Verwaltung. Wähle ein Home-Assistant-Skript und gib bei Bedarf eine Kennung wie `Küche` ein. Erstelle den Code und lade ihn als PNG herunter. Ein aktiver registrierter Scanner startet das Skript unabhängig von der ihm zugeordneten Liste. Löschst du den gespeicherten Code, werden auch gedruckte Kopien unwirksam.

Das Skript erhält `scanner_id`, `scanner_name` und `scanned_at` (ISO 8601 in UTC). Ist eine Kennung eingetragen, erhält es außerdem `identifier`. Im Template kannst du beispielsweise `{{ identifier | default('') }}` verwenden. Codes für einzelne Aufgaben findest du unter [QR-Aktionen für bestehende Aufgaben](To-do-Lists-DE#qr-aktionen-für-bestehende-aufgaben).

## 5. Produktsuche und Prüfung verstehen

Bei einem numerischen Produktbarcode prüft das Backend zuerst die **lokale Produktdatenbank**. Für unbekannte Codes nutzt es die konfigurierte [Produktdatenquelle](Backend-Settings-DE#produktdatenquelle). Standard ist Open Food Facts.

Produktcodes müssen **4–32 Ziffern** enthalten; führende Nullen gehören zum Code. Eigene Inventar-Steuercodes behandelt HA List Manager separat. Ein beliebiger Text-QR-Code ist nicht automatisch ein Produkt.

```mermaid
flowchart TD
    A[Unterstütztes Scannerereignis empfangen] --> B{Bekanntes aktiviertes Gerät?}
    B -->|Nein| I[Als ignoriert speichern / kein Bestand geändert]
    B -->|Ja| C[Feste Zuordnung oder aktives/Standardziel bestimmen]
    C --> D[Produkt lokal suchen oder konfigurierte Quelle abfragen]
    D --> E{Produkt und Aktion bereit?}
    E -->|Ja: Aktion ausführbar| F[Inventaraktion im Backend ausführen]
    E -->|Nein: Produkt unbekannt oder Prüfung nötig| G[Der Zielkarte anbieten / wartend behalten]
    G -->|Prüfen und speichern| F
    G -->|Verwerfen| H[Anfrage ohne Buchung schließen]
    F --> J[Ergebnis im Scanverlauf speichern]
    F --> K[Optional konfigurierte Nachbestellung]
    F --> L[Optional ausgewähltes Skriptereignis]
```

Das Diagramm beschreibt **Produktscans**. Ein gültiger Inventar-Steuercode wechselt Ziel und Modus ohne Produktsuche. Ein fehlendes oder ungültiges Ziel stoppt die Verarbeitung ebenfalls vor einer Buchung.

### Ein lokales Produkt hat nicht zwangsläufig Inventarbestand

Ein Produkt zu finden ist nicht dasselbe wie seine Zuordnung zum gewählten Inventar zu finden. Existiert Milch unter Produkte, aber noch nicht in Vorrat, braucht der erste Inventarscan eine Prüfung. Bestätige Anfangsbestand, Minimum und Kategorie, statt eine vorhandene Zuordnung anzunehmen.

Ein Ergebnis der Produktdatenquelle kann bereits einen wiederverwendbaren **Produktdatensatz** speichern, bevor die Inventarzuordnung geprüft wurde. Das Verwerfen des wartenden Vorgangs entfernt diesen unabhängigen Produktdatensatz nicht zwangsläufig. Ein gefundenes Produkt allein bucht keinen Bestand.

Externe Angaben können fehlen oder falsch sein. Prüfe bei der ersten Zuordnung Name, Marke und Packungsmenge. Produktvorgaben und verfügbare gespeicherte Kategorien können verwendet werden; ein externer Treffer garantiert keine passende Kategorie. Siehe [Produkte](Products-DE) und [Kategorien](Categories-DE).

## 6. Wartende Scans bearbeiten

Öffne in der Admin-Verwaltung **Scanner → Warteliste**. Eine passende Inventarkarte kann den Scan ebenfalls zur Prüfung anbieten. Ohne offenes Dashboard wird die Anfrage weder verworfen noch stillschweigend bestätigt.

| Wartegrund | Vorgehen |
| --- | --- |
| Produkt weder lokal noch extern gefunden | Anfrage öffnen, fehlende Produktdaten ergänzen und Inventarwerte prüfen. |
| Produktdatenquelle nicht verfügbar | Anfrage stehen lassen und später erneut versuchen oder das Produkt manuell eingeben. Bekannte lokale Produkte bleiben nutzbar. |
| Produkt noch nicht diesem Inventar zugeordnet | Neue Zuordnung mit Anfangsbestand, Minimum, Nachbestellregel und Kategorie prüfen. |
| Angeforderte Entnahme größer als vorhandener Bestand | Tatsächlichen Bestand und ursprüngliche Aktion vor dem Speichern kontrollieren. |
| Korrektur ohne neuen Bestandswert | Gezählten Bestand eintragen. |
| Bereits leerer Artikel braucht eine Einkaufsentscheidung | Angebotene Entscheidung in der Oberfläche bearbeiten; es wurde nicht automatisch eine weitere Einheit entnommen. |

Öffne eine Anfrage über den Wartelistenbutton der Inventarkarte oder den Tab Warteliste im Backend. Mehrere Geräte können dieselbe Warteschlange und Anfrage gleichzeitig ansehen. Das bloße Öffnen reserviert die Anfrage nicht und bucht keinen Bestand.

Wähle innerhalb der Anfrage **Bearbeiten**, um Änderungen vorzunehmen. Nur ein Gerät kann diese Anfrage gleichzeitig bearbeiten. Die anderen zeigen **Wird auf einem anderen Gerät bearbeitet** und lassen ihre Felder schreibgeschützt. Ein zusätzlicher Hinweis zeigt, wenn die Anfrage auch anderswo geöffnet ist. Verschiedene Anfragen können auf verschiedenen Geräten parallel bearbeitet werden. Schließen gibt das Bearbeitungsrecht frei; bei einem Verbindungsabbruch wird es automatisch freigegeben, während die Anfrage in der Warteliste bleibt.

![Vollständiges gemeinsames Scan-Popup mit Hinweis auf die Bearbeitung an einem anderen Gerät](images/de/scanner-shared-b6.jpg)

Prüfe **ursprüngliche Aktion und angeforderte Anzahl** sowie den angezeigten Ergebnisbestand. Der Scan wurde bereits empfangen. Speichern löst diese Anfrage auf und fordert keinen zweiten Scan desselben Artikels. Betreffen zwei wartende Einlagerungen dasselbe Produkt, werden beim Bestätigen ihrer unveränderten vorgeschlagenen Mengen beide Mengen addiert, statt die erste Buchung zu überschreiben.

![Vollständiges wartendes Scan-Popup nach Übernahme der Bearbeitung an diesem Gerät](images/de/scanner-edit-b6.jpg)

War der Scan versehentlich, nutze **Verwerfen** in Warteliste oder Scan-Popup der Inventarkarte oder im Backend und bestätige. Dadurch wird die wartende Aktion ohne Buchung geschlossen, auch wenn jemand ihren Editor geöffnet hat. Das ist kein Rückgängig für einen schon erfolgreich geänderten Bestand. Prüfe bei einer fehlerhaften abgeschlossenen Buchung den tatsächlichen Bestand und nutze **Korrigieren** in der Inventarkarte. Wird für diese Buchung **Rückgängig** angeboten, gilt die [60-Sekunden-Frist](Inventory-DE); eine Scannermeldung allein stellt keinen neuen Rückgängig-Button bereit.

Speichern oder Verwerfen schließt das zugehörige Popup auf den anderen verbundenen Geräten und entfernt die Anfrage dort aus der Warteliste. Hat eine andere Oberfläche einen Vorgang bereits verarbeitet oder verworfen, lässt er sich als derselbe Vorgang nicht nochmals anwenden. **Zweimal scannen sind trotzdem zwei eigene Scans.** Wiederhole einen Scan deshalb nicht nur, weil er noch auf Prüfung wartet. Erfolgreiche Scannerbuchungen zeigen außerdem Produkt und Bestandsänderung im Infobereich der Inventarkarten.

## 7. Scanverlauf lesen

Öffne **Scanner → Verlauf**. Physische und simulierte Scans erscheinen gemeinsam mit Zeitpunkt, Gerät/Quelle, Produkt oder EAN, Zielinventar, Aktion, Bestand vorher/nachher und Ergebnismeldung. Ein erledigter oder verworfener wartender Auftrag ist von einer neuen erfolgreichen Buchung unterscheidbar.

| Ergebnis | Bedeutung |
| --- | --- |
| Erfolg / aufgelöst | Aktion abgeschlossen. Lies die Meldung, um Buchung, Moduswechsel und abgeschlossene Prüfung zu unterscheiden. |
| Angeboten / wartend / Eingabe erforderlich | Prüfung fehlt noch. Das ist keine erfolgreiche Bestandsänderung. |
| Ignoriert | Etwa unbekanntes/deaktiviertes Gerät oder ein Moduscode an einem fest zugeordneten Scanner. |
| Verworfen | Wartende Anfrage wurde geschlossen. |
| Fehler | Meldung prüfen: ungültiger Code, fehlendes/nicht verfügbares Ziel oder ein anderer fehlgeschlagener Schritt. |

Aktualisierung und Seitennavigation helfen, einen bestimmten Versuch zu finden. Ein grünes Ergebnis für einen Moduswechsel bedeutet nicht, dass ein Produkt eingelagert wurde.

## 8. Ohne Scannerhardware testen

Öffne **Scanner → Simulation**. Die Simulation ist auch ohne angemeldeten physischen Scanner verfügbar.

![Vollständige deutsche Scannersimulation mit Gerät, Inventar, Aktion, Verzögerung, EAN, Anzahl und Ausführen](images/de/scanner-simulation.png)

*Das neutrale Beispiel ist für ein lokales Testprodukt vorbereitet. Führe die Simulation nur aus, wenn du die angezeigte Aktion tatsächlich anwenden möchtest.*

1. Wähle **Simulation ohne Gerät** oder optional einen konfigurierten Scanner.
2. Wähle Inventarliste und Aktion ausdrücklich.
3. Gib EAN und Anzahl ein. **Korrigieren** braucht zusätzlich den tatsächlichen neuen Bestand.
4. Wähle sofortige Ausführung oder **5, 10 oder 20 Sekunden Verzögerung**, um vorher zur Zielkarte wechseln zu können.
5. Nutze **Scan ausführen** und prüfe Ergebnis sowie gegebenenfalls den wartenden Vorgang.

**Die Simulation verwendet den echten Backend-Ablauf.** Sie kann Produkte und Bestände verändern, Einkaufsanforderungen erzeugen und gewählte Skripte aufrufen. Verwende absichtlich angelegte Testdaten und prüfe vorher die Nachbestellregeln. Eine verzögerte Ausführung wird im Backend geplant; Wegnavigieren bricht sie nicht ab.

Die Simulation übergibt Inventar und Aktion ausdrücklich. Sie beweist daher nicht, dass Bluetooth-Verbindung, Adressabgleich und normale Gerätezuordnung funktionieren. Teste das reale Gerät nach der Einrichtung separat.

## 9. Beispiel: scannen → buchen → nachbestellen → melden

Verwende ein vorhandenes, einzeln verwaltetes **Milch**-Produkt in Vorrat mit Bestand **2**, Minimum **2** und fortlaufender Nachbestellung. Konfiguriere Einkauf als Ziel und aktiviere die Automatik. Ist Milch gruppiert, prüfe stattdessen Bestand, Minimum und Regel der **Gruppe**.

1. Konfiguriere den physischen Scanner für aktive/Standard-Zuordnung und wähle **Entnehmen** in Vorrat, etwa per selbst erzeugtem QR-Code.
2. Lies Milch einmal. Bei ausreichendem Bestand bucht das Backend **2 → 1**, auch ohne geöffnete Karte.
3. Das Ergebnis liegt unter Minimum. Die fortlaufende Regel sendet **1 × Milch** an Einkauf. Vorhandene Einkaufsmengen werden nicht abgezogen.
4. Ist in der Skript-Anbindung von Vorrat **Entnehmen** ausgewählt, bekommt das Skript <code>inventory_out</code>, Anzahl 1 und die Bestandswerte. Der lokalisierte Text <code>message</code> lässt sich direkt ausgeben.
5. Ist zusätzlich **Automatische Nachbestellung** ausgewählt, folgt ein separater Aufruf mit <code>restock_automatic</code>. Ein Skript der Einkaufsliste kann zusätzlich ihr Artikelereignis erhalten.
6. Prüfe Scanverlauf und Einkaufsartikel. Zum Bestätigen einer Nachricht wird nicht nochmals gescannt.

[Inventar](Inventory-DE) erklärt feste Mengen, Gruppen, Sperren und manuelle Fehlbestandsübertragung. [Skript-Anbindung](Script-Connection-DE) enthält optionale Benachrichtigungs- und Sprachausgabebeispiele. Weder Scannerablauf noch QR-Moduscode installieren automatisch ein Skript.

## Fehlerbehebung

### Kameraeingabe in der Inventarkarte

Die Inventarkarte kann im Eingabebereich einen Kamerabutton anzeigen. Aktiviere ihn im Karteneditor, öffne die Karte über **HTTPS oder localhost** und erlaube den Kamerazugriff, wenn du scannen möchtest. Eine gewöhnliche ungesicherte HTTP-Verbindung erfüllt diese Kameravoraussetzung nicht.

Kamerascans brauchen eine offene Karte und verwenden deren aktuellen Modus und Anzahl. Sie können eine echte Buchung ausführen. Der registrierte Bluetooth-Geräteablauf ist davon getrennt und wird zentral ohne Dashboard verarbeitet. Die aktuelle Einkaufskarte akzeptiert eingegebene oder durch eine Scannertastatur getippte EANs, bietet aber nicht den Inventar-Kamerabutton. Ein Tastaturbarcode ist nicht automatisch das dedizierte BLE-Ereignis.

Prüfe bei Startproblemen sichere Verbindung, Kamerafähigkeit und -freigabe des Browsers sowie Zugriff auf die Scannerbibliothek. Die QR-Moduscodes sind wiederum eine andere Funktion: Einen Moduscode anzuzeigen liest keinen Produktbarcode per Kamera.

### Hardware und Zuordnung prüfen

| Problem | Prüfen |
| --- | --- |
| Kein Scan erreicht HA List Manager | BLE-Verbindung, separate Hardwareintegration und das Ereignis <code>eyoyo_barcode_scanned</code>. Tastatureingabe ist nicht dieser Ereignisweg. |
| Scan wird ignoriert | Gerät mit der Ereignisadresse angemeldet und aktiviert? Fest zugeordnete Geräte ignorieren Moduscodes absichtlich. |
| Falsches Inventar oder falscher Modus | Zuerst feste Zuordnung, sonst gemeinsames aktives Ziel, sonst Standardziel. Geräte und Verlauf prüfen statt nur das geöffnete Dashboard. |
| Nach Deaktivieren der aktiven Karte wird weiter gebucht | Ein Standardziel ist konfiguriert. Zieldeaktivierung deaktiviert kein Gerät. |
| Produkt vorhanden, aber keine Bestandsänderung | Möglicherweise keine Inventarzuordnung oder noch Prüfung/Korrektur nötig. Warteliste prüfen. |
| Unbekanntes Produkt oder fehlgeschlagene Suche | Warteliste prüfen, Daten ergänzen oder bei wieder verfügbarem externem Dienst erneut versuchen. |
| Mehrere Skriptmeldungen | Buchung, Nachbestellung und Ereignis der Zielliste sind verschiedene Vorgänge. Wähle nur die Ereignisse, die du ausgeben möchtest. |

**Weiter:** [Inventar](Inventory-DE) · [Skript-Anbindung](Script-Connection-DE) · [Produkte](Products-DE).
