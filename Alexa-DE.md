# Alexa-Einkaufseingang

[English](Alexa) · **Deutsch**

[Startseite](Home-DE) · [Einkaufslisten](Shopping-Lists-DE) · [Produkte](Products-DE) · [Backend-Einstellungen](Backend-Settings-DE)

Ab **1.0.0b10** können Administratoren eine Alexa-Liste mit genau einer **lokalen Einkaufsliste in HA List Manager** verbinden. Neue Einträge kommen über die Home-Assistant-Integration **Alexa Devices** an und werden im Backend verarbeitet, auch wenn kein Dashboard geöffnet ist.

```text
Alexa-Liste → Home Assistant Alexa Devices → HA List Manager → Einkauf
```

Dies ist ein **Eingang in eine Richtung**. Hinzufügen, Ändern, Erledigen oder Löschen in HA List Manager sendet diese Änderung nicht zurück an Alexa. Die optionale Bereinigung unten betrifft nur den erfolgreich übernommenen Alexa-Quelleintrag.

## 1. Eine vorhandene Alexa-Liste verbinden

Richte zuerst die offizielle [Home-Assistant-Integration Alexa Devices](https://www.home-assistant.io/integrations/alexa_devices/) ein und prüfe, ob ihre gewünschte `todo.*`-Liste verfügbar ist. HA List Manager verwendet diese vorhandene Verbindung. Hier werden weder Amazon-Zugangsdaten eingetragen noch zusätzliche Skills installiert.

Öffne als Administrator **HA List Manager → Alexa → Verbindung**.

![Vollständiger Tab Verbindung mit Aktivierung, Quelle, fester Zielliste, Bereinigung und Status](images/de/alexa-connection-b10.jpg)

*Ohne Listenentitäten aus Alexa Devices bleibt die Quellauswahl leer und die Seite erklärt die Voraussetzung. Die übrigen Optionen und der Offline-Test lassen sich trotzdem ausprobieren.*

| Option | Startwert / Bedeutung |
| --- | --- |
| Alexa-Eingang aktivieren | **Aus**. Aktiviere und speichere ihn, wenn Quelle und Ziel bereit sind. |
| Alexa-Quellliste | Eine verfügbare To-do-Liste aus Alexa Devices. |
| Feste Zielliste | Eine aktivierte **lokale Einkaufsliste**, etwa Einkauf. Bring!-, Inventar- und Aufgabenlisten sind keine Ziele. |
| Nach erfolgreicher Übernahme bei Alexa | Zunächst **Eintrag behalten**; optional abhaken oder löschen. Siehe unten. |

Die Zuordnung gilt zentral, nicht pro Browser oder Karte. Mehrere geöffnete Dashboards zeigen dieselben Zieldaten und übernehmen nicht jeweils eine eigene Kopie.

Nutze **Einstellungen speichern** in jedem geänderten Konfigurationstab. Das Speichern von Verbindung übernimmt keinen unfertigen Entwurf aus Mengen oder Einheiten. Der Test kann diese Entwürfe ohne Speichern verwenden.

### Vorhandene Einträge getrennt prüfen

Einträge, die beim Aktivieren bereits vorhanden sind, werden nicht automatisch hinzugefügt. Diese erste Prüfung gilt auch beim Wechsel der Quell-/Zielzuordnung oder erneutem Aktivieren.

1. Speichere die gewünschten Einstellungen in jedem geänderten Konfigurationstab.
2. Wähle unter Verbindung **Vorhandene Einträge prüfen**.
3. Kontrolliere erkannte Namen, Anzahlen, Beschreibungen und vorgeschlagene Produktzuordnungen.
4. Bestätige die angezeigte Anzahl, wenn du diese Einträge übernehmen möchtest.

Diese Vorschau verwendet **gespeicherte Einstellungen**, einschließlich der Bereinigungswahl. Bereits aus derselben Quelle übernommene Einträge werden gekennzeichnet. Ein anderes Ziel oder eine geänderte Erkennungsoption übernimmt sie nicht erneut.

## 2. Was mit dem Alexa-Eintrag geschehen soll

| Bereinigungswahl | Ergebnis nach erfolgreichem lokalem Speichern |
| --- | --- |
| Eintrag behalten | Alexa-Eintrag unverändert lassen. |
| Eintrag abhaken | Den übernommenen Quelleintrag bei Alexa erledigen. |
| Eintrag löschen | Den übernommenen Quelleintrag bei Alexa entfernen; der Einkaufsartikel in HA List Manager bleibt erhalten. |

Jeder Quelleintrag besitzt eine eigene interne Kennung. Zwei getrennt hinzugefügte Alexa-Einträge namens **Gurken** können deshalb jeweils 1 ergänzen, obwohl die sichtbaren Namen gleich sind. Wiederholte Meldungen für **denselben** Quelleintrag fügen ihn nicht nochmals hinzu. Diese Verarbeitung wird über Home-Assistant-Neustarts und das lokale Löschen eines Artikels hinweg gespeichert.

Scheitert die Bereinigung, bleibt die lokale Übernahme gespeichert. Die Bereinigung wird erneut versucht, ohne die Anzahl nochmals zu erhöhen. Ein seit der Übernahme geänderter Quelleintrag bleibt unangetastet und wird zur Prüfung gemeldet. **Status** zeigt letzte Übernahmen, letzte Prüfung/Übernahme, Fehler und ausstehende Bereinigungen. **Ausstehende Verarbeitung erneut versuchen** verwendet gespeicherte Einstellungen; das ist nicht der Offline-Test.

Eine bereits ausstehende Bereinigung behält die bei dieser Übernahme gewählte Aktion. Eine geänderte Bereinigungsoption gilt für künftige Übernahmen. Sie macht frühere Übernahmen nicht rückgängig und ändert deren ausstehende Aktion nicht.

Die Ankunft hängt von Aktualisierungen aus **Alexa Devices** und der Verfügbarkeit von Quelle, Home Assistant und Zielliste ab. Es gibt keine garantierte Übertragungszeit. Behalten, Abhaken oder Löschen beeinflusst außerdem, was in der Alexa-App stehen bleibt.

## 3. Optionale Anzahlen und Produktabgleich

Öffne **Mengen**. Zahlwort-Erkennung und Produktabgleich sind getrennte Optionen und beide **standardmäßig aus**.

![Vollständiger Tab Mengen mit Zahlwort-Erkennung, mitgelieferten Sprachen, eigenen Regeln, Ausnahmen und optionalem Produktabgleich](images/de/alexa-quantities-b10.jpg)

### Anzahl am Anfang erkennen

Aktiviere **Zahlwörter als Anzahl erkennen** und wähle die in deinen Anfragen verwendeten Sprachen. Zum Beispiel:

| Von Alexa gelieferter Eintrag | Artikelname | Anzahl |
| --- | --- | --- |
| `Gurken` | Gurken | 1 |
| `zwei Gurken` | Gurken | 2 |
| `dreiunddreißig Gurken` | Gurken | 33 |
| `2 Gurken` | Gurken | 2 |

Nur ein passender **vollständiger Ausdruck am Anfang** wird entfernt. Ohne Treffer bleibt der gesamte Name mit Anzahl 1 erhalten. Bei ausgeschalteter Erkennung bleibt `zwei Gurken` ein Artikel namens **zwei Gurken**, Anzahl 1.

Sage beispielsweise **„Alexa, setze zwei Gurken auf die Einkaufsliste.“** Vermeide zusätzliche Wörter wie „mal“, sofern dafür keine eigene Zuordnung angelegt wurde. `2=zwei mal` unterstützt ausdrücklich **zwei mal Gurken**; andernfalls kann „mal“ im Artikelnamen stehen bleiben.

Verwende Namen einheitlich: **Gurke** und **Gurken** sind unterschiedliche Bezeichnungen. Es gibt keine automatische Umwandlung von Singular und Plural, Übersetzung oder unscharfe Produktsuche.

### Mitgelieferte Regeln und eigene Ausdrücke

Die mitgelieferten deutschen und englischen Regelsätze decken derzeit **1–1.000** mit unterstützten Schreibvarianten ab. Die verfügbaren Erkennungssprachen und Bereiche werden auf der Seite aus den installierten Regelsätzen angezeigt. Die erste Auswahl folgt der HA-Systemsprache, sofern ein passender Satz vorhanden ist. Mehrere Erkennungssprachen lassen sich gemeinsam auswählen, ohne die Oberflächensprache zu ändern.

**Mitgelieferte Zahlwörter ansehen** öffnet ein durchsuchbares Popup. Suche nach Ausdruck oder Zahl, wähle eine Regelsprache und lade mit **Weitere laden** zusätzliche Treffer. Diese Sprachwahl zeigt nur Regeln an; sie ändert **nicht** die aktivierten Erkennungssprachen.

![Vollständiges Zahlwort-Popup mit Sprachwahl, Suche und Tabelle erkannter Ausdrücke](images/de/alexa-number-rules-b10.jpg)

Unter **Eigene Zahlwort-Zuordnungen** steht pro Zeile eine Zuordnung:

```text
2=zwei mal
33=dreiunddreißig
330=drei hundert dreißig
```

Mehrere Ausdrücke für dieselbe positive ganze Zahl sind erlaubt. Der längste passende Ausdruck wird verwendet; eine eigene Zuordnung überschreibt denselben mitgelieferten Ausdruck. Positive Ziffernpräfixe und eigene Zahlen dürfen **1–1.000.000** betragen. Das bedeutet nicht, dass jedes ausgeschriebene Zahlwort in diesem Bereich mitgeliefert wird. `2x` und `2×` benötigen eine ausdrückliche Zuordnung, wenn du sie erkennen möchtest.

**Ausnahmen für vollständige Artikelnamen** schützen etwa `sieben up`: ein ganzer Name pro Zeile. Groß-/Kleinschreibung und mehrfache Leerzeichen spielen keine Rolle. Eine Ausnahme schützt diesen vollständigen Namen, nicht jeden längeren Namen mit demselben Anfang. Zeilen mit `#` am Anfang können in den Feldern für eigene Regeln und Ausnahmen als Kommentar dienen.

### Optionaler Abgleich mit der gemeinsamen Produktdatenbank

Aktiviere **Namen mit Produkten aus der Produktdatenbank abgleichen**, wenn erkannte Namen vorhandene Produkte verwenden sollen. Der Abgleich verwendet den **gespeicherten Produktnamen** und ignoriert Groß-/Kleinschreibung sowie unterschiedliche Leerzeichen. Er rät nicht anhand eines Barcodes, eines Markenausschnitts oder einer Singular-/Pluralform.

| Situation | Ergebnis |
| --- | --- |
| Genau ein Produkt mit diesem Namen, noch kein passender offener Produkteintrag | Dieses Produkt zur Zielliste hinzufügen. |
| Genau ein Produkt und ein passender offener Produkteintrag | Dessen Anzahl erhöhen. Seine bestehenden Details bleiben erhalten. |
| Kein Produkt, mehrere Produkte mit demselben Namen oder mehrere passende offene Produkteinträge | Einen freien Einkaufsartikel verwenden. |
| Eine Maßeinheit wurde erkannt | Einen freien Artikel verwenden, auch bei exakt passendem Produktnamen. |

Ein neuer verknüpfter Eintrag verwendet die wirksame Produktkategorie und die für die Zielliste erlaubten Labels. Der Abgleich legt kein Produkt an und ändert das gemeinsame Produkt nicht. Seine **feste Packungsgröße bleibt erhalten**.

Beispiel: **Pepsi Lemon Zero** hat die feste Packungsgröße **1,25 l** und die Einkaufsanzahl **3**. Mit aktiver Zahlwort-Erkennung und aktivem Produktabgleich schlägt `zwei Pepsi Lemon Zero` die Anzahl **5** vor. Die Packungsgröße wird nicht in 2 l geändert.

Ohne Produktabgleich bleiben Einträge freie Artikel. Passende offene freie Artikel werden nur bei gleichem **Namen und gleicher Mengenbeschreibung** zusammengefasst. Ein gleichnamiger verknüpfter Produkteintrag wird nicht unbemerkt überschrieben. Eine spätere lokale Erhöhung bleibt erhalten; ein neuer Alexa-Eintrag ergänzt die dann aktuelle Anzahl.

## 4. Optionale Maßeinheiten

Öffne **Einheiten** und aktiviere bei Bedarf **Maßeinheiten erkennen**. Die Option wirkt nur bei aktiver Zahlwort-Erkennung unter Mengen.

![Vollständiger Tab Einheiten mit Erkennung, Abhängigkeitshinweis, mitgelieferten Einheiten und eigenen Zuordnungen](images/de/alexa-units-b10.jpg)

| Eintrag | Artikelname | Artikelanzahl | Mengenbeschreibung |
| --- | --- | --- | --- |
| `zwei Gurken` | Gurken | 2 | — |
| `fünfhundert Gramm Tomaten` | Tomaten | 1 | 500 g |
| `dreihundert Milliliter Sahne` | Sahne | 1 | 300 ml |

Die mitgelieferten Einheitenregeln enthalten Ausdrücke für **g, kg, l und ml**. Sieh die enthaltenen Regeln an oder ergänze **Eigene Einheiten-Zuordnungen**:

```text
g=gramm
l=liter
ml=milliliter
ml=milli liter
```

Dadurch wird ein erkannter Ausdruck durch ein Kürzel ersetzt. Es werden weder Einheiten umgerechnet noch Mengen durch eine gespeicherte Packungsgröße geteilt oder Packungsanzahlen berechnet. Eine erkannte Bestellung **500 g Reis** bleibt ein freier Artikel, auch wenn ein Produkt Reis mit 1 kg existiert.

Ohne aktive Einheitenerkennung kann `zwei Liter Milch` zu einem Artikel namens **Liter Milch** mit Anzahl 2 werden. Ist auch die Zahlwort-Erkennung aus, bleibt der ganze Eintrag als Name erhalten. Prüfe eine neue Formulierung mit den wirksamen Einstellungen im Test.

## 5. Ohne Amazon-Verbindung testen

Öffne **Test** und gib den Text so ein, wie er in Alexas Liste stehen würde. Für diesen Test ist **keine Amazon-Verbindung erforderlich**.

![Vollständiger Testtab mit wirksamen Erkennungsoptionen, ungespeicherten Entwürfen und Vorschau einer Produktmengenerhöhung](images/de/alexa-test-b10.jpg)

Der Test verwendet die **aktuellen Einstellungen aus allen drei Konfigurationstabs**, einschließlich ungespeicherter Änderungen. Er zeigt aktive Optionen, Tabs mit offenen Änderungen, erkannten Namen/Anzahl/Beschreibung, einen möglichen Produkttreffer und die vorgeschlagene Zielaktion.

- Es wird nichts hinzugefügt, erhöht, abgehakt oder gelöscht.
- Einstellungen, Verarbeitungsstatus und Quelleintragskennungen werden nicht gespeichert.
- Es wird keine Alexa-Liste gelesen und nichts an Amazon gesendet.

Du kannst einen genauen Produktnamen wie **Pepsi Lemon Zero** auch ohne Zielliste testen. Die Produkterkennung funktioniert weiterhin; der Aktionsbereich erklärt, dass zum Hinzufügen oder Erhöhen ein Ziel benötigt wird. Mit Zielliste fließt eine vorhandene Einkaufsanzahl in die Vorschau ein. Die echte Übernahme prüft den aktuellen Datenbankstand erneut, statt das Vorschauergebnis zu reservieren.

Ausgeschaltete Optionen werden für den Test nicht heimlich eingeschaltet. Ist die Mengenerkennung aus, bleibt `zwei Pepsi Lemon Zero` der vollständige Artikelname und passt möglicherweise nicht zum Produkt **Pepsi Lemon Zero**. Eine ausgewählte Einheitenerkennung bleibt ohne Mengenerkennung inaktiv. Führe den Test nach Optionsänderungen erneut aus. Wenn das Ergebnis passt, speichere die gewünschten Einstellungen in den jeweiligen Tabs.

## 6. Häufige Fragen

| Situation | Prüfen |
| --- | --- |
| Keine Alexa-Quelle auswählbar | Alexa Devices in dieser HA-Installation einrichten und dessen verfügbare To-do-Entitäten prüfen. |
| Test findet ein Produkt, verlangt aber eine Zielliste | Die Erkennung war erfolgreich. Unter Verbindung eine aktive lokale Einkaufsliste wählen, um deren Hinzufügen-/Erhöhen-Aktion zu prüfen. |
| Eine Zahl bleibt im Namen | Aktive Mengenerkennung, ausgewählte Sprachen und genauen Anfangsausdruck prüfen. Die Sprachwahl im Regelpopup dient nur zum Nachschlagen. |
| Ein scheinbar passendes Produkt bleibt frei | Produktabgleich, vollständigen gespeicherten Namen, doppelte Produktnamen und eine eventuell erkannte Einheit prüfen. |
| Derselbe Name erscheint getrennt | Singular/Plural und Mengenbeschreibung einheitlich verwenden; verknüpfte Produkte und freie Einträge bleiben getrennt. |
| Ein übernommener Eintrag steht weiterhin bei Alexa | Behalten ist der Standard. Bei Abhaken/Löschen ausstehende Bereinigung und letzten Fehler prüfen. |
| Test erfolgreich, aber die Einkaufsliste ändert sich nicht | Erwartet: Der Test liest nur. Der echte Eingang benötigt eine gespeicherte aktive Quell-/Zielverbindung und einen neuen oder ausdrücklich bestätigten vorhandenen Quelleintrag. |

Übernommene Einträge verwenden die normalen Eintragsänderungen der Ziel-Einkaufsliste. Optionale [Skripte](Script-Connection-DE) und [automatische Benachrichtigungen](Notifications-DE) können darauf reagieren. Offline-Test und Regelanzeige erzeugen keine solchen Änderungen.

**Weiter:** [Einkaufslisten](Shopping-Lists-DE) · [Produkte](Products-DE) · [Datensicherung](Backup-and-Restore-DE).
