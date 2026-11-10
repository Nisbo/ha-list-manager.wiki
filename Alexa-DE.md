# Alexa: Einkaufseingang und gekoppelte Listen

[English](Alexa) · **Deutsch**

[Startseite](Home-DE) · [Einkaufslisten](Shopping-Lists-DE) · [Produkte](Products-DE) · [Backend-Einstellungen](Backend-Settings-DE)

Administratoren können eine Alexa-Liste mit genau einer **lokalen Einkaufsliste in HA List Manager** verbinden. Neue Einträge kommen über die Home-Assistant-Integration **Alexa Devices** an und werden im Backend verarbeitet, auch wenn kein Dashboard geöffnet ist. Der Alexa-Eingang wurde mit **1.0.0b10** eingeführt; die folgenden Modi, Beispiele und Optionen beschreiben **1.0.0b11**.

```text
Alexa-Liste → Home Assistant Alexa Devices → HA List Manager → Einkauf
```

**One Way – empfohlen** übernimmt Einträge und löscht danach standardmäßig den jeweils erfolgreich übernommenen Alexa-Quelleintrag. **Listen gekoppelt – experimentell** koppelt zusätzlich Status und Löschung verknüpfter Artikel und kann deren Mengen bei Alexa aktualisieren. Wähle den Modus bewusst; ihre Auswirkungen unterscheiden sich.

Die Screenshots zeigen neutrale Beispiele aus einem Test-Home-Assistant **ohne Amazon-Verbindung**. Sie zeigen die Konfiguration und den lesenden Erkennungstest, keinen Live-Synchronisationstest mit Amazon.

## 1. Eine vorhandene Alexa-Liste verbinden

Richte zuerst die offizielle [Home-Assistant-Integration Alexa Devices](https://www.home-assistant.io/integrations/alexa_devices/) ein und prüfe, ob ihre gewünschte `todo.*`-Liste verfügbar ist. HA List Manager verwendet diese vorhandene Verbindung. Hier werden weder Amazon-Zugangsdaten eingetragen noch zusätzliche Skills installiert.

Öffne als Administrator **HA List Manager → Alexa → Verbindung**.

![Vollständige One-Way-Konfiguration mit ausgewählter empfohlener Löschen-Aktion](images/de/alexa-connection-b11.jpg)

*Ohne Listenentitäten aus Alexa Devices bleibt die Quellauswahl leer und die Seite erklärt die Voraussetzung. Die übrigen Optionen und der Offline-Test lassen sich trotzdem ausprobieren.*

| Option | Startwert / Bedeutung |
| --- | --- |
| Alexa-Eingang aktivieren | **Aus**. Aktiviere und speichere ihn, wenn Quelle und Ziel bereit sind. |
| Alexa-Quellliste | Eine verfügbare To-do-Liste aus Alexa Devices. |
| Feste Zielliste | Eine aktivierte **lokale Einkaufsliste**, etwa Einkauf. Bring!-, Inventar- und Aufgabenlisten sind keine Ziele. |
| Betriebsmodus | Zunächst **One Way – empfohlen**. Listen gekoppelt ist ein optionaler experimenteller Modus. |
| Alexa-Eintrag nach erfolgreicher Übernahme | **Löschen – Standard, empfohlen** bei One Way. Behalten und Abhaken sind für eine zusätzliche, anderweitige Nutzung der Alexa-Liste verfügbar. Der gekoppelte Modus behält seine Quelleinträge. |

Die Zuordnung gilt zentral, nicht pro Browser oder Karte. Mehrere geöffnete Dashboards zeigen dieselben Zieldaten und übernehmen nicht jeweils eine eigene Kopie.

Nutze **Einstellungen speichern** in jedem geänderten Konfigurationstab. Das Speichern von Verbindung übernimmt keinen unfertigen Entwurf aus Mengen oder Einheiten. Der Test kann diese Entwürfe ohne Speichern verwenden.

### Vorhandene Einträge getrennt prüfen

Einträge, die beim Aktivieren bereits vorhanden sind, werden nicht automatisch hinzugefügt. Diese erste Prüfung gilt auch beim Wechsel der Quell-/Zielzuordnung oder erneutem Aktivieren.

1. Speichere die gewünschten Einstellungen in jedem geänderten Konfigurationstab.
2. Wähle unter Verbindung **Vorhandene Einträge prüfen**.
3. Kontrolliere erkannte Namen, Anzahlen, Beschreibungen und vorgeschlagene Produktzuordnungen.
4. Bestätige die angezeigte Anzahl, wenn du diese Einträge übernehmen möchtest.

Diese Vorschau verwendet **gespeicherte Einstellungen**, einschließlich Modus und Aktion für den Alexa-Quelleintrag. Die Bestätigung nennt Ziel, übernehmbare Anzahl und die Wirkung bei Alexa. Bereits aus derselben Quelle übernommene Einträge werden gekennzeichnet. Ein anderes Ziel oder eine geänderte Erkennungsoption übernimmt sie nicht erneut.

## 2. Den Betriebsmodus wählen

### One Way – empfohlen

Ein neuer Alexa-Eintrag wird in der Ziel-Einkaufsliste gespeichert. **Löschen – Standard, empfohlen** entfernt anschließend diesen erfolgreich übernommenen Quelleintrag bei Alexa. Spätere lokale Mengenänderungen, Abhaken, Wiederöffnen und Löschen werden nicht an Alexa gesendet. Für eine erneute Übernahme fügst du einen neuen Alexa-Eintrag hinzu.

Bei aktiver Mengenerkennung ergänzt **zwei Gurken** lokal die Anzahl 2; der Quelleintrag wird gelöscht. Ein späteres **Gurken** ergänzt beim passenden offenen lokalen Artikel eine weitere Gurke, insgesamt also 3.

| Alexa-Eintrag nach erfolgreicher Übernahme | Wirkung |
| --- | --- |
| Löschen – Standard, empfohlen | Diesen übernommenen Alexa-Eintrag entfernen; der lokale Einkaufsartikel bleibt erhalten. |
| Behalten – nicht empfohlen | Den Alexa-Eintrag für eine zusätzliche, anderweitige Nutzung der Alexa-Liste unverändert behalten. |
| Abhaken – nicht empfohlen | Den übernommenen Alexa-Eintrag unter Erledigt behalten, ebenfalls für eine zusätzliche anderweitige Nutzung. |

Behalten und Abhaken aktivieren **keine** Statussynchronisation. Erneutes Öffnen desselben Alexa-Eintrags übernimmt ihn bei One Way nicht nochmals, erhöht die lokale Anzahl nicht und öffnet den lokalen Artikel nicht wieder. Lokale Änderungen aktualisieren Alexa ebenfalls nicht. Ein tatsächlich neuer Quelleintrag kann weiterhin übernommen werden.

### Listen gekoppelt – experimentell

**Dieser Modus kann bei gleichzeitigen Änderungen oder verzögerten beziehungsweise fehlgeschlagenen Amazon-Anfragen fehleranfällig sein. One Way wird empfohlen.** Probiere den gekoppelten Ablauf zunächst mit wenigen neutralen Artikeln aus, bevor du ihn für eine wichtige Liste verwendest.

Der gekoppelte Modus behält Alexa-Einträge nach der Übernahme und wirkt auf **bereits verknüpfte Einkaufsartikel**. Ein rein lokal neu erstellter Artikel wird nicht neu an Alexa gesendet. Wird ein späterer Alexa-Eintrag mit einem passenden vorhandenen Artikel zusammengeführt, ist dieser gesamte lokale Artikel verknüpft, einschließlich zuvor lokal ergänzter Mengen.

![Vollständige gekoppelte Konfiguration mit Abhakregel, Risikohinweis und optionalem Mengenabgleich](images/de/alexa-coupled-b11.jpg)

Beim Aktivieren für vorhandene Verknüpfungen gilt **zunächst der lokale Erledigt-Status**. Ein bereits bei Alexa abgehakter Eintrag kann deshalb wieder geöffnet werden, wenn er lokal offen ist. Dieser anfängliche Abgleich addiert seine Anzahl nicht erneut.

Für **Wenn ein Artikel bei Alexa abgehakt wird** gibt es zwei Möglichkeiten:

| Auswahl | Wirkung des Abhakens bei Alexa |
| --- | --- |
| Auch in HA List Manager abhaken | Den verknüpften lokalen Artikel erledigen; seine Anzahl bleibt erhalten. Das ist der Standard. |
| Artikel in beiden Listen endgültig löschen | Den gesamten lokalen Artikel und alle zugehörigen Alexa-Einträge dauerhaft löschen, einschließlich manuell ergänzter Mengen. Es bleibt kein erledigter Eintrag zum Wiederöffnen zurück. |

Ein Sprachbefehl wie **„Lösche Gurken“** wird bei Alexa häufig als **Abhaken** behandelt. Für diesen Ablauf gibt es die zweite Auswahl. **Endgültiges Löschen über Alexas Webseite oder App ist ein eigener Vorgang:** Nach bestätigter Quelllöschung werden der gesamte verknüpfte lokale Artikel und seine weiteren zugehörigen Alexa-Einträge gelöscht, unabhängig von der Abhakregel.

**Lokales Abhaken bedeutet immer Erledigen**, auch mit der Löschoption oben. Die dadurch ausgelöste Alexa-Aktualisierung wird als Synchronisation erkannt und löst keine zurücklaufende Löschung des lokalen Artikels aus.

### Den beiden Beispieltabellen folgen

Auf der Verbindungsseite stehen **zwei getrennte Tabellen**, einmal mit Ausgangspunkt Alexa und einmal mit Ausgangspunkt HA List Manager. Sie reagieren auf den aktuellen Entwurfsmodus, die Erkennungsschalter und den Mengenabgleich, einschließlich ungespeicherter Änderungen anderer Tabs. Ein Hinweis nennt diese Tabs; speichere jeden geänderten Tab getrennt, um die Einrichtung anzuwenden. Das Lesen der Beispiele speichert keine Einstellung und führt keine Aktion aus. Die ersten beiden Hinzufügen-Schritte bei Alexa bauen aufeinander auf; weitere Zeilen zeigen alternative Aktionen.

![Beide vollständigen dynamischen Ablauftabellen, getrennt nach Ausgangspunkt](images/de/alexa-flows-b11.jpg)

Das sind die wichtigsten Fälle im gekoppelten Modus, ausgehend von bereits verknüpften **Gurken** mit lokaler Anzahl **5**:

| Ausgangspunkt Alexa | Ergebnis in HA List Manager |
| --- | --- |
| Gurken abhaken | Lokal mit erhaltener Anzahl 5 erledigen oder die gesamte verknüpfte Position endgültig löschen, falls diese Alexa-Abhakregel gewählt ist. |
| Erledigte Gurken wieder öffnen | Dieselbe lokale Position mit ihrer vorhandenen Anzahl wieder öffnen, keine weiteren 5 addieren. Dafür muss eine erledigte Position erhalten sein. |
| Gurken über Webseite/App endgültig löschen | Nach bestätigter Quelllöschung die gesamte verknüpfte lokale Position und ihre weiteren zugehörigen Alexa-Einträge löschen. |

| Ausgangspunkt HA List Manager | Ergebnis bei Alexa |
| --- | --- |
| Gurken abhaken | **Alle** zugehörigen Alexa-Einträge abhaken. |
| Gurken wieder öffnen | Alle zugehörigen Alexa-Einträge wieder öffnen; keine Anzahl erneut addieren. |
| Gurken endgültig löschen | Alle zugehörigen Alexa-Einträge endgültig löschen. |
| Einen neuen Artikel ohne Alexa-Verknüpfung anlegen | Keinen Alexa-Eintrag erstellen. |

Mehrere Alexa-Einträge können auf einen lokalen Artikel zeigen. Haben fünf einzelne Alexa-Einträge **Gurken** zu einer später lokal auf **8** erhöhten Anzahl beigetragen, betrifft eine gekoppelte Status- oder Löschaktion die **gesamte Position und alle zugehörigen Quelleinträge**, nicht nur eine Gurke. Andere Artikel oder unterschiedliche Mengenbeschreibungen werden nicht allein wegen ähnlicher Namen zusammengeführt.

### Optionaler Mengenabgleich

**Mengen bei Alexa zusammenfassen und aktualisieren** ist bei einer neuen Einrichtung des gekoppelten Modus standardmäßig aktiv und abschaltbar. Eine ausdrücklich gespeichert ausgeschaltete Auswahl bleibt ausgeschaltet. Die Option verwendet die **aktuelle lokale Anzahl**, behält einen zugehörigen Alexa-Eintrag, benennt ihn um und entfernt die übrigen erfolgreich zusammengeführten Quelleinträge.

**Für gesprochene Mengen die Zahlwort-Erkennung aktivieren.** Das sind voneinander unabhängige Einstellungen. Ohne Erkennung bleibt **fünf Gurken** der gesamte Name mit Anzahl 1. Erhöhst du die lokale Anzahl dieses Artikels auf 5, kann bei Alexa folglich **5 fünf Gurken** entstehen.

Bei aktiver Zahlwort-Erkennung und aktivem Mengenabgleich:

| Aktion | Lokales Ergebnis | Alexa nach erfolgreichem Abgleich |
| --- | --- | --- |
| `fünf Gurken` hinzufügen | Gurken, Anzahl 5 | Ein Eintrag `5 Gurken`. |
| Danach einen neuen Quelleintrag `Gurken` hinzufügen | Anzahl steigt auf 6 | Der bisherige Haupteintrag wird zu `6 Gurken`; der zusätzliche Quelleintrag wird entfernt. |
| Lokale Anzahl auf 8 erhöhen | Anzahl 8 | Der Haupteintrag bei Alexa wird zu `8 Gurken`. |
| In einem getrennten Beispiel zweimal `Gurken` zur zunächst leeren Liste hinzufügen | Ein lokaler Artikel, Anzahl 2 | Ein Eintrag `2 Gurken`. |

Schnelle lokale Mengenänderungen werden vor dem Aktualisieren bei Alexa gebündelt. Es ist kein zusätzlicher Alexa-Eintrag pro Einheit nötig. Ist der Mengenabgleich aus, bleiben Status und Löschung gekoppelt, während Alexa-Namen und -Anzahlen unverändert bleiben. Bereits vorhandene Namen werden beim Ausschalten nicht automatisch zurückgesetzt.

Namen und Mengenbeschreibungen bleiben getrennt. Ein Auftrag `fünfhundert Gramm Mehl` kann bei Alexa als **500 g Mehl** erscheinen; zwei passende lokale Einheiten als **2 × 500 g Mehl**. Das ändert den Text des Alexa-Eintrags, nicht die feste Packungsgröße eines Produkts. **523 g Mehl** und **323 g Mehl** haben unterschiedliche Beschreibungen und bleiben getrennte Artikel, statt zu 846 g Mehl zu werden.

Die Option ändert den Text, den Alexa vorliest und durchsucht. Dadurch können sich Sprachbefehle wie das Entfernen anhand des Grundnamens anders verhalten. Probiere die Formulierungen mit deinen eigenen Alexa-Geräten aus. Der Offline-Test prüft nicht Amazons Sprachverhalten.

### Verarbeitung, Wiederholungen und die letzten 20 Übernahmen

Jeder Alexa-Quelleintrag hat eine eigene interne Kennung. Zwei neue Einträge mit gleichem sichtbarem Namen können jeweils einmal beitragen. Aktualisierungen oder eigene Umbenennungen **desselben** Eintrags übernehmen seine Anzahl nicht erneut. Eigene Abhak- und Löschmeldungen werden erkannt, damit keine Synchronisationsschleife entsteht.

**Letzte Übernahmen anzeigen – maximal 20** zeigt einen begrenzten Verlauf. Aktive Quellverknüpfungen sind davon getrennt. Sie bleiben erhalten, solange der zugehörige Alexa-Eintrag existiert, einschließlich erledigter Einträge. Nach bestätigter Quelllöschung und abgeschlossener ausstehender Verarbeitung wird seine aktive Verarbeitungszuordnung entfernt. Minimale technische Kennungen bleiben **höchstens zehn Minuten** gegen verspätete Doppelübernahmen erhalten; daraus entsteht kein unbegrenztes Quelleintragsarchiv. Ein Verbindungsfehler oder eine nicht verfügbare Liste gilt nicht als Löschung.

Der Statusbereich zeigt letzte Prüfung/Übernahme, ausstehende Alexa-Aktionen und Fehler. Lokales Speichern erfolgt vor der Bereinigung; Wiederholungsversuche erhöhen die Anzahl nicht nochmals. Fehlgeschlagene oder widersprüchliche Fernaktionen bleiben zur Wiederholung/Prüfung sichtbar. **Ausstehende Verarbeitung erneut versuchen** verwendet gespeicherte Einstellungen und ist nicht der Offline-Erkennungstest.

Bereits ausstehende One-Way-Bereinigungen behalten die bei der Übernahme ausgewählte Aktion. Eine geänderte Quelleintragsoption macht frühere Übernahmen nicht rückgängig und schreibt ihre ausstehende Bereinigungsaktion nicht um. Ankunft und Abgleich hängen von Aktualisierungen aus Alexa Devices und der Verfügbarkeit von Amazon, HA und Zielliste ab. Es gibt keine garantierte Übertragungszeit.

## 3. Optionale Anzahlen und Produktabgleich

Öffne **Mengen**. Zahlwort-Erkennung und Produktabgleich sind getrennte Optionen und beide **standardmäßig aus**.

![Vollständiger Tab Mengen mit Zahlwort-Erkennung, mitgelieferten Sprachen, eigenen Regeln, Ausnahmen und optionalem Produktabgleich](images/de/alexa-quantities-b11.jpg)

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

Die mitgelieferten deutschen und englischen Regelsätze decken derzeit **1–1.000** ab. Ab b11 toleriert der Abgleich mitgelieferter Zahlwörter Leerzeichen und Bindestriche: **fünfhundertdreiundzwanzig**, **fünf hundert drei und zwanzig** und **fünf-hundert-drei-und-zwanzig** ergeben jeweils 523. Englisch unterstützt beispielsweise **five hundred twenty-three**. Der verbleibende Artikelname wird an seiner ursprünglichen Wortgrenze erhalten.

Das Popup zeigt Grundausdrücke, statt jede Leerzeichen-/Bindestrichvariante einzeln aufzulisten. Du musst diese Varianten nicht als eigene Zuordnungen eintragen. Doppelte Schreibvarianten sind bereinigt; eigenständige Wörter wie englisch **and** behalten ihre unterstützten Alternativen. Die flexible Trennzeichenerkennung gilt für mitgelieferte Zahlwörter. Eigene Zuordnungen und vollständige Namensausnahmen behalten ihre hinterlegte Schreibweise.

Die verfügbaren Erkennungssprachen und Bereiche werden auf der Seite aus den installierten Regelsätzen angezeigt. Die erste Auswahl folgt der HA-Systemsprache, sofern ein passender Satz vorhanden ist. Mehrere Erkennungssprachen lassen sich gemeinsam auswählen, ohne die Oberflächensprache zu ändern.

**Mitgelieferte Zahlwörter ansehen** öffnet ein durchsuchbares Popup. Suche nach Ausdruck oder Zahl, wähle eine Regelsprache und lade mit **Weitere laden** zusätzliche Treffer. Diese Sprachwahl zeigt nur Regeln an; sie ändert **nicht** die aktivierten Erkennungssprachen.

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

![Vollständiger Offline-Test mit fünf hundert drei und zwanzig Gramm Mehl als Anzahl 1 und 523 g](images/de/alexa-test-b11.jpg)

Der Test verwendet die **aktuellen Einstellungen aus allen drei Konfigurationstabs**, einschließlich ungespeicherter Änderungen. Er prüft Erkennung und vorgeschlagene lokale Übernahme, nicht Status-/Lösch-/Mengensynchronisation oder Alexas Sprachverhalten. Er zeigt aktive Optionen, Tabs mit offenen Änderungen, erkannten Namen/Anzahl/Beschreibung, einen möglichen Produkttreffer und die vorgeschlagene Zielaktion.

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
| Ein übernommener Eintrag steht weiterhin bei Alexa | One Way verwendet standardmäßig Löschen; ausstehende Aktionen/Fehler prüfen. Der gekoppelte Modus behält Quelleinträge, sofern sie nicht zusammengefasst oder ausdrücklich gekoppelt gelöscht werden. |
| Wiederöffnen bei Alexa ergänzt keine weitere Anzahl | Der gekoppelte Modus öffnet denselben Artikel mit erhaltener Anzahl. One Way übernimmt denselben Quelleintrag nicht erneut; für eine weitere Übernahme einen neuen Eintrag hinzufügen. |
| Alexa liest „5 fünf Gurken“ | Die Anzahl wurde abgeglichen, aber „fünf“ blieb im Namen. Für künftige gesprochene Mengen die Zahlwort-Erkennung aktivieren und den bestehenden Namen getrennt korrigieren. |
| Test erfolgreich, aber die Einkaufsliste ändert sich nicht | Erwartet: Der Test liest nur. Der echte Eingang benötigt eine gespeicherte aktive Quell-/Zielverbindung und einen neuen oder ausdrücklich bestätigten vorhandenen Quelleintrag. |

Die optionale Großschreibung **freier Artikelnamen beim Anlegen oder Bearbeiten** wird in der [Liste eingestellt](Shopping-Lists-DE#freie-namen-großschreiben). Sie gilt auch für Alexa-Eingänge ohne geöffnete Karte. Namen zugeordneter Produkte bleiben unverändert.

Übernommene Einträge verwenden die normalen Eintragsänderungen der Ziel-Einkaufsliste. Optionale [Skripte](Script-Connection-DE) und [automatische Benachrichtigungen](Notifications-DE) können darauf reagieren. Offline-Test und Regelanzeige erzeugen keine solchen Änderungen.

**Weiter:** [Einkaufslisten](Shopping-Lists-DE) · [Produkte](Products-DE) · [Datensicherung](Backup-and-Restore-DE).
