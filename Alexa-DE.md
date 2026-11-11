# Alexa: Einkaufseingang, Aliasse und Abgleich

[English](Alexa) · **Deutsch**

[Startseite](Home-DE) · [Einkaufslisten](Shopping-Lists-DE) · [Produkte](Products-DE) · [Flowdiagramme](Alexa-Flow-DE)

Artikel per Alexa zur Einkaufsliste hinzufügen und Listen abgleichen. Ein Administrator wählt eine vorhandene **Alexa-Devices-Liste** und eine **lokale Einkaufsliste in HA List Manager**. Die Verarbeitung läuft im Backend, auch ohne geöffnetes Dashboard. Diese Seite beschreibt **1.0.0b12**.

Am einfachsten ist **Alexa als Eingang – empfohlen**: Neue Alexa-Einträge übernehmen und ihre Quelle nach erfolgreichem Speichern löschen. Zwei optionale Abgleichmodi halten verknüpfte Artikel synchron; der dritte Modus sendet zusätzlich neue lokale Artikel an Alexa. Die [Flowdiagramme](Alexa-Flow-DE) zeigen Erkennung, Aliasse und die drei Modi Schritt für Schritt.

Die Screenshots zeigen neutrale Beispiele in einem Test-Home-Assistant **ohne Amazon-Verbindung**. In den Verbindungsbildern ist **Verknüpfte Artikel abgleichen** ausgewählt, nicht die anfängliche Vorgabe. Zu sehen sind Oberfläche und lesende Erkennungsvorschau, kein Live-Abgleich mit Amazon.

## 1. Status finden und Verbindung einrichten

Der Alexa-Bereich öffnet zuerst **Status**. Seine sechs Tabs heißen **Status**, **Verbindung**, **Mengen**, **Einheiten**, **Aliasse** und **Test**.

![Vollständiger Status-Tab mit Status oben, Übernahmefunktionen und letzten Übernahmen darunter](images/de/alexa-status-b12.jpg)

Die obere Karte zeigt Verfügbarkeit, letzte Prüfung/Übernahme, ausstehende Alexa-Aktionen und Fehler. Darunter stehen in **Übernahme und Alexa-Liste** die Aktionen **Vorhandene Einträge prüfen**, **Ausstehende Verarbeitung erneut versuchen** und **Letzte Übernahmen anzeigen – maximal 20**. Klappe den Verlauf für die begrenzte Historie und den Bereinigungshinweis auf.

Richte zuerst die offizielle [Home-Assistant-Integration Alexa Devices](https://www.home-assistant.io/integrations/alexa_devices/) ein und prüfe, ob ihre gewünschte `todo.*`-Liste verfügbar ist. HA List Manager verwendet diese Verbindung; hier werden weder Amazon-Zugangsdaten eingetragen noch zusätzliche Skills installiert.

Öffne als Administrator **HA List Manager → Alexa → Verbindung**.

![Vollständiger Verbindungstab mit Quelle, festem lokalem Ziel, drei Modi und eingeklappten erweiterten Einstellungen](images/de/alexa-connection-b12.jpg)

| Option | Startwert / Bedeutung |
| --- | --- |
| Alexa-Eingang aktivieren | **Aus**. Aktiviere und speichere ihn, wenn Quelle und Ziel bereit sind. |
| Alexa-Quellliste | Eine verfügbare To-do-Liste aus Alexa Devices. Ohne eine solche Liste bleibt die Quellauswahl leer. |
| Feste Zielliste | Eine aktivierte **lokale Einkaufsliste**, etwa Einkauf. Bring!-, Inventar- und Aufgabenlisten sind keine Ziele. |
| Betriebsmodus | Zunächst **Alexa als Eingang – empfohlen**. Die beiden Abgleichmodi sind optional. |
| Erweiterte Einstellungen | Bereinigung der Quelle beim Alexa-Eingang beziehungsweise Alexa-Abhakregel und Mengenabgleich im Abgleichmodus. |

Die Zuordnung gilt zentral, nicht pro Browser oder Karte. Mehrere geöffnete Dashboards zeigen dieselben Zieldaten und übernehmen nicht jeweils eine weitere Kopie.

Nutze **Einstellungen speichern** in jedem geänderten Tab **Verbindung**, **Mengen** oder **Einheiten**. Das Speichern eines Tabs erhält unfertige Entwürfe in den anderen. **Aliasse** werden direkt in ihrem eigenen Editor gespeichert. **Status** dient Prüfung und Verarbeitung; **Test** nutzt den aktuellen Einstellungsentwurf, ohne ihn zu speichern.

### Vorhandene Einträge getrennt prüfen

Beim Aktivieren bereits vorhandene Einträge werden nicht automatisch hinzugefügt. Die Prüfung gilt auch beim Wechsel der Quell-/Zielzuordnung oder erneutem Aktivieren.

1. Speichere die gewünschten Einstellungen in jedem geänderten Konfigurationstab.
2. Öffne **Status → Übernahme und Alexa-Liste → Vorhandene Einträge prüfen**.
3. Kontrolliere erkannte Namen, Anzahlen, Beschreibungen und vorgeschlagene Produktzuordnungen.
4. Bestätige die angezeigte Anzahl, wenn du diese Einträge übernehmen möchtest.

Diese Vorschau nutzt **gespeicherte Einstellungen**, einschließlich Modus und Quellaktion. Die Bestätigung nennt Ziel, übernehmbare Anzahl und Wirkung bei Alexa. Bereits aus derselben Quelle übernommene Einträge werden markiert; eine andere Zielliste oder Erkennungseinstellung übernimmt sie nicht erneut.

## 2. Einen von drei Modi wählen

| Betriebsmodus | Neue Einträge bei Alexa | Änderungen an bereits verknüpften Artikeln | Neu angelegte, offene lokale Artikel |
| --- | --- | --- | --- |
| **Alexa als Eingang – empfohlen** | Lokal übernehmen; Quelle standardmäßig löschen. | Kein fortlaufender Abgleich. | Nicht an Alexa senden. |
| **Verknüpfte Artikel abgleichen** | Lokal übernehmen und verknüpfen. | Status/Löschung und standardmäßig Mengen abgleichen. | Nicht an Alexa senden. |
| **Abgleich mit neuen lokalen Artikeln** | Lokal übernehmen und verknüpfen. | Dieselben Abgleichregeln wie oben. | Künftige neue Artikel an Alexa senden und verknüpfen. |

Ein Moduswechsel **überträgt keine vorhandenen lokalen Artikel**. Einen alten, unverknüpften Artikel zu erhöhen ist nicht dasselbe wie einen neuen anzulegen. Wird später ein Alexa-Eintrag mit ihm zusammengeführt, entsteht darüber eine Verknüpfung.

### Alexa als Eingang – empfohlen

Dies ist der am wenigsten fehleranfällige Modus. Neue Alexa-Einträge werden lokal gespeichert. Unter **Erweiterte Einstellungen → Alexa-Eintrag nach erfolgreicher Übernahme** entfernt **Löschen – Standard, empfohlen** nur die erfolgreich übernommene Quelle bei Alexa. Der lokale Einkaufsartikel bleibt erhalten. **In diesem Modus werden Änderungen in HA List Manager nicht an Alexa gesendet.**

| Quellaktion nach erfolgreicher Übernahme | Wirkung |
| --- | --- |
| Löschen – Standard, empfohlen | Diesen Quelleintrag bei Alexa entfernen; lokalen Artikel behalten. |
| Behalten – nicht empfohlen | Quelle für eine zusätzliche anderweitige Nutzung der Alexa-Liste unverändert behalten. |
| Abhaken – nicht empfohlen | Quelle für eine zusätzliche anderweitige Nutzung unter Erledigt behalten. |

Behalten und Abhaken aktivieren keinen Abgleich. Späteres Abhaken, Löschen oder Wiederöffnen der Quelle ändert den bereits übernommenen lokalen Artikel nicht und addiert seine Anzahl nicht erneut. Für eine weitere Übernahme wird ein **neuer** Alexa-Eintrag benötigt.

### Die zwei Abgleichmodi

**Gleichzeitige Änderungen oder verzögerte/fehlgeschlagene Amazon-Anfragen können den Abgleich fehleranfällig machen. Alexa als Eingang ist die empfohlene Einstellung.** Beide Modi gleichen Artikel mit Alexa-Verknüpfung ab. Wird eine Übernahme mit einem passenden vorhandenen lokalen Artikel zusammengeführt, ist der ganze Artikel verknüpft, einschließlich zuvor lokal ergänzter Mengen.

![Vollständige Abgleichkonfiguration mit geöffneten erweiterten Einstellungen und zwei getrennten dynamischen Beispieltabellen](images/de/alexa-coupled-b12.jpg)

Unter **Erweiterte Einstellungen → Wenn ein Artikel bei Alexa abgehakt wird** gibt es:

| Auswahl | Wirkung des Abhakens bei Alexa |
| --- | --- |
| **Artikel in beiden Listen endgültig löschen – empfohlen, Standard** | Den gesamten lokalen Artikel und alle zugehörigen Alexa-Einträge dauerhaft löschen, einschließlich manuell ergänzter Mengen. Es bleibt nichts zum Wiederöffnen. |
| Auch in HA List Manager abhaken | Den verknüpften lokalen Artikel mit erhaltener Anzahl erledigen. Er kann später wieder geöffnet werden. |

Alexa behandelt einen Sprachbefehl wie **„Lösche Gurken“** häufig als **Abhaken**. Die empfohlene Löschoption macht daraus eine Löschung auf beiden Seiten. **Endgültiges Löschen über Alexas Webseite/App ist ein eigener Vorgang:** Nach bestätigter Quelllöschung werden der ganze verknüpfte lokale Artikel und seine weiteren zugehörigen Alexa-Einträge gelöscht, unabhängig von der Abhakregel.

**Lokales Abhaken bedeutet immer Erledigen**, auch mit der Alexa-Löschregel. Seine Synchronisationsmeldung löst keine zurücklaufende Löschung aus. Beim Aktivieren des Abgleichs für vorhandene Verknüpfungen gilt **zunächst der lokale Erledigt-Status**: Ein bei Alexa erledigter Eintrag kann anfangs wieder geöffnet werden, wenn er lokal offen ist, ohne seine Anzahl erneut zu addieren.

### Den beiden Beispieltabellen folgen

Verbindung zeigt zwei getrennte Tabellen: **Ausgangspunkt: Alexa** und **Ausgangspunkt: HA List Manager**. Sie folgen aktuellem Entwurfsmodus, Erkennung und Mengenabgleich. Ungespeicherte Tabs werden genannt; speichere jeden geänderten Tab getrennt. Die Tabellen führen nichts aus. Die ersten beiden Alexa-Hinzufügen-Schritte bauen aufeinander auf, weitere Zeilen zeigen Alternativen.

Für bereits verknüpfte **Gurken** mit lokaler Anzahl **5**:

| Ausgangspunkt Alexa | Ergebnis in HA List Manager |
| --- | --- |
| Gurken abhaken / „Lösche Gurken“ sagen | Standardmäßig den ganzen verknüpften Artikel und zugehörige Alexa-Einträge löschen; mit der anderen Regel mit erhaltener Anzahl 5 erledigen. |
| Erledigte Gurken wieder öffnen | Dieselbe erhaltene lokale Position mit ihrer vorhandenen Anzahl öffnen, keine weiteren 5 addieren. |
| Gurken über Webseite/App endgültig löschen | Nach bestätigter Löschung den ganzen verknüpften lokalen Artikel und weitere zugehörige Quellen löschen. |

| Ausgangspunkt HA List Manager | Ergebnis bei Alexa |
| --- | --- |
| Gurken abhaken | Alle zugehörigen Alexa-Einträge abhaken. |
| Gurken wieder öffnen | Alle zugehörigen Einträge wieder öffnen; nichts erneut addieren. |
| Gurken endgültig löschen | Alle zugehörigen Alexa-Einträge endgültig löschen. |
| Neuen offenen Artikel unter **Verknüpfte Artikel abgleichen** anlegen | Kein neuer Alexa-Eintrag. |
| Neuen offenen Artikel unter **Abgleich mit neuen lokalen Artikeln** anlegen | Einmal senden, angelegte Quelle bestätigen und verknüpfen. Ein Moduswechsel überträgt keine vorhandenen Artikel. |

Mehrere Alexa-Einträge können auf einen lokalen Artikel zeigen. Haben fünf einzelne **Gurken**-Quellen zu einer später lokal auf **8** erhöhten Anzahl beigetragen, betrifft eine gekoppelte Status-/Löschaktion die **ganze Position und alle zugehörigen Quellen**, nicht nur eine Gurke.

### Mengenabgleich

**Mengenabgleich (empfohlen, standardmäßig an)** liegt in beiden Abgleichmodi unter **Erweiterte Einstellungen**. Eine ausdrücklich ausgeschaltet gespeicherte Auswahl bleibt aus. Verwendet wird die **aktuelle lokale Anzahl**. Ein zugehöriger Alexa-Eintrag bleibt erhalten, wird umbenannt und erfolgreich zusammengeführte überzählige Quellen werden entfernt.

**Für gesprochene Mengen die Zahlwort-Erkennung aktivieren.** Ohne sie bleibt **fünf Gurken** der vollständige Name mit Anzahl 1. Erhöhst du die lokale Anzahl dieses Artikels auf 5, kann bei Alexa folglich **5 fünf Gurken** entstehen.

Mit aktiver Zahlwort-Erkennung und aktivem Mengenabgleich:

| Aktion | Lokales Ergebnis | Alexa nach erfolgreichem Abgleich |
| --- | --- | --- |
| `fünf Gurken` hinzufügen | Gurken, Anzahl 5 | Ein Eintrag `5 Gurken`. |
| Danach neue Quelle `Gurken` hinzufügen | Anzahl steigt auf 6 | Haupteintrag wird `6 Gurken`; zusätzliche Quelle wird entfernt. |
| Lokale Anzahl auf 8 erhöhen | Anzahl 8 | Haupteintrag wird `8 Gurken`. |
| In einem getrennten Beispiel zweimal `Gurken` hinzufügen | Ein lokaler Artikel, Anzahl 2 | Ein Eintrag `2 Gurken`. |

Schnelle lokale Mengenänderungen werden vor der Alexa-Aktualisierung gebündelt; es braucht keinen Quelleintrag pro Einheit. Ohne Mengenabgleich bleiben Status/Löschung gekoppelt, Alexa-Namen und -Anzahlen aber unverändert. Bereits umbenannte Quellen werden nicht automatisch zurückbenannt.

Mengenbeschreibungen bleiben getrennt. **500 g Mehl** und **323 g Mehl** bleiben zwei Artikel statt 823 g. Zwei lokale Einheiten eines Artikels **500 g Mehl** können bei Alexa als **2 × 500 g Mehl** erscheinen. Das ändert Quelltext, nie eine feste Produktpackungsgröße. Vorlesen und gesprochene Namenssuche können sich dadurch ändern; der Offline-Test prüft Amazons Sprachverhalten nicht.

### Ausgehende Aufträge, Wiederholungen und letzte Übernahmen

**Abgleich mit neuen lokalen Artikeln** speichert ausgehende Aufträge in der Datenbank. Ein neuer offener Artikel kann aus Karte, Backend, Scanner, Transfer oder API kommen. Seine erste Alexa-Neuanlage enthält die numerische Anzahl auch bei ausgeschaltetem späterem Mengenabgleich. Alexa-Übernahmen werden als solche erkannt und nicht als neue Bestellung zurückexportiert. Nach der Verknüpfung laufen weitere Änderungen über dieselbe Verbindung.

Die **Status**-Karte zeigt bei offenen Vorgängen **Ausgehende Übertragungen**, höchstens 50 Aufträge auf einmal. Ist eine Neuanlage nicht sicher bestätigt, etwa wegen verlorener Fernantwort, sendet HA List Manager **nicht blind erneut**. Prüfe unter **Übertragung prüfen** die tatsächliche Alexa-Liste und verknüpfe die passende neu erschienene Quelle. Angeboten werden Einträge nach dem Sendeversuch; allein ihr Auftauchen beweist noch nicht, dass sie zu diesem Auftrag gehören.

Ein noch ungesendeter Auftrag kann abgebrochen werden. **Nicht erneut senden** bei einem unklaren Auftrag erhält lokalen Artikel und möglichen Alexa-Eintrag. Unverknüpfte Quellen und weitere ausgehende Aufträge mit gleichem Text bleiben bis zur manuellen Verknüpfung zurückgehalten; andere Artikel laufen weiter. Lege nicht nur zum Wiederholen einer unklaren Sendung eine zweite lokale Kopie an. Siehe den [ausgehenden Ablauf](Alexa-Flow-DE#3-ein-neuer-lokaler-artikel-an-alexa).

Jede Alexa-Quelle hat eine eigene interne Kennung. Zwei tatsächlich neue Quellen mit gleichem Namen können jeweils einmal beitragen. Umbenennungen oder Aktualisierungen **derselben** Quelle addieren ihre Anzahl nicht erneut. Eigene Status-/Löschmeldungen werden erkannt, damit keine Schleife entsteht.

Unter **Status → Übernahme und Alexa-Liste** zeigt **Letzte Übernahmen anzeigen – maximal 20** den begrenzten Verlauf. Verknüpfungen bleiben erhalten, solange Quellen existieren, auch erledigte. Nach bestätigter Löschung und abgeschlossener ausstehender Verarbeitung werden aktive Zuordnungen entfernt. Minimale technische Kennungen bleiben **höchstens zehn Minuten** gegen verspätete Doppelübernahmen erhalten. Ein Verbindungsfehler oder eine nicht verfügbare Liste gilt nicht als Quelllöschung.

Vor der Quellenbereinigung wird lokal gespeichert. Wiederholungen einer fehlgeschlagenen Bereinigung addieren nichts erneut. **Ausstehende Verarbeitung erneut versuchen** nutzt gespeicherte Einstellungen, keine Testentwürfe. Bereits offene Eingangsbereinigungen behalten die bei der Übernahme gewählte Aktion; eine geänderte Option macht weder die Übernahme rückgängig noch schreibt sie den offenen Auftrag um. Die Ankunft hängt von Alexa-Devices-Aktualisierungen sowie der Verfügbarkeit von Amazon, HA und Ziel ab; eine feste Zeit ist nicht garantiert.

## 3. Optionale Anzahlen und Produktabgleich

Öffne **Mengen**. Zahlwort-Erkennung und Produktabgleich sind getrennte Optionen und beide **standardmäßig aus**.

![Vollständiger Tab Mengen mit Zahlwort-Erkennung, mitgelieferten Sprachen, eigenen Regeln, Ausnahmen und optionalem Produktabgleich](images/de/alexa-quantities-b12.jpg)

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

Aktiviere **Namen mit Produkten aus der Produktdatenbank abgleichen**, wenn erkannte Namen vorhandene Produkte verwenden sollen. Ohne ausdrückliches Produktziel eines [Alias](#5-aliasse-für-produkte-und-namen) verwendet der Abgleich den **gespeicherten Produktnamen** und ignoriert Groß-/Kleinschreibung sowie unterschiedliche Leerzeichen. Er rät nicht anhand eines Barcodes, eines Markenausschnitts oder einer Singular-/Pluralform.

| Situation | Ergebnis |
| --- | --- |
| Genau ein Produkt mit diesem Namen, noch kein passender offener Produkteintrag | Dieses Produkt zur Zielliste hinzufügen. |
| Genau ein Produkt und ein passender offener Produkteintrag | Dessen Anzahl erhöhen. Seine bestehenden Details bleiben erhalten. |
| Kein Produkt, mehrere Produkte mit demselben Namen oder mehrere passende offene Produkteinträge | Einen freien Einkaufsartikel verwenden. |
| Eine Maßeinheit wurde erkannt | Einen freien Artikel verwenden, auch bei exakt passendem Produktnamen. |

Ein neuer verknüpfter Eintrag verwendet die wirksame Produktkategorie und die für die Zielliste erlaubten Labels. Der Abgleich legt kein Produkt an und ändert das gemeinsame Produkt nicht. Seine **feste Packungsgröße bleibt erhalten**.

Beispiel: **Pepsi Lemon Zero** hat die feste Packungsgröße **1,25 l** und die Einkaufsanzahl **3**. Mit aktiver Zahlwort-Erkennung und aktivem Produktabgleich schlägt `zwei Pepsi Lemon Zero` die Anzahl **5** vor. Die Packungsgröße wird nicht in 2 l geändert.

Ohne Produktabgleich bleiben Einträge freie Artikel. Passende offene freie Artikel werden nur bei gleichem **Namen und gleicher Mengenbeschreibung** zusammengefasst. Ein gleichnamiger verknüpfter Produkteintrag wird nicht unbemerkt überschrieben. Eine spätere lokale Erhöhung bleibt erhalten; ein neuer Alexa-Eintrag ergänzt die dann aktuelle Anzahl.


Ein vorhandener offener Eintrag mit dem gewählten Produkt wird über seine **Produktverknüpfung** gefunden, auch wenn sein Anzeigename in dieser Liste geändert wurde. Beim Erhöhen bleiben Name und Details erhalten. Ein gleichnamiger freier Artikel bleibt davon getrennt. Bei mehreren passenden offenen Produkteinträgen wird ein freier Artikel verwendet, statt einen Eintrag willkürlich auszuwählen.

## 4. Optionale Maßeinheiten

Öffne **Einheiten** und aktiviere bei Bedarf **Maßeinheiten erkennen**. Die Option wirkt nur bei aktiver Zahlwort-Erkennung unter Mengen.

![Vollständiger Tab Einheiten mit Erkennung, Abhängigkeitshinweis, mitgelieferten Einheiten und eigenen Zuordnungen](images/de/alexa-units-b12.jpg)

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


## 5. Aliasse für Produkte und Namen

Öffne **Aliasse**, um mehrere vollständige Alexa-Ausdrücke einem Ziel zuzuordnen. Die Liste ist alphabetisch nach **Zielprodukt/Ersatzname** sortiert. Auf breiten Bildschirmen stehen Ausdrücke und Ziel nebeneinander. Die Suche findet Ausdrücke, Zielnamen, Marke oder EAN.

![Vollständige Aliasliste mit Suche, gleich breiter Zielspalte, direktem Bearbeiten/Löschen und blauem Hinzufügenbutton](images/de/alexa-aliases-b12.jpg)

Wähle **Alias hinzufügen** oder den Stift. Trage **einen vollständigen Ausdruck pro Zeile ohne Anzahl oder Einheit** ein und wähle ein Ziel:

| Ziel | Beispiel | Ergebnis |
| --- | --- | --- |
| Produkt aus der Datenbank | `Milch`, `Frühstücksmilch` → ausgewählte **Fettarme Milch 1,5 %** | Dieses Produkt auch bei ausgeschaltetem automatischem Produktabgleich verwenden. Die feste Packungsgröße bleibt erhalten. |
| Anderer Artikelname | `leckeres Bier`, `Bier aus Augsburg` → **Augustiner** | Namen einmal ersetzen. Bei aktivem Produktabgleich nach eindeutigem Produkt Augustiner suchen; sonst einen freien Artikel verwenden. |

![Vollständiger Aliaseditor mit mehreren Ausdrücken und ausgewähltem Produkt](images/de/alexa-alias-edit-b12.jpg)

**Speichern** im Editor wendet den Alias sofort an. Ein weiteres Einstellungen speichern gibt es in diesem Tab nicht. Bestätigtes Löschen entfernt nur den Alias, keine Produkte oder Einkaufsartikel. Einstellungsentwürfe anderer Tabs bleiben erhalten.

Die Reihenfolge ist **Anzahl/Einheit → ein vollständiger Namensalias → Produktauflösung → passender offener/neuer Artikel**. Groß-/Kleinschreibung und mehrfache Leerzeichen werden ignoriert. Es gibt keine Teilwortsuche, Alias-Ketten, automatische Singular-/Pluralanpassung oder Übersetzung. Trage `Gurke` und `Gurken` beide als Ausdrücke ein, wenn sie dasselbe Ziel nutzen sollen. Jeder Ausdruck darf nur einer Zuordnung gehören; doppelte Ausdrücke werden abgelehnt.

Ein Alias für **Gurke** schaltet die normale Erkennung von **Gurken** nicht ab. Ohne Alias für diesen Namen gilt weiterhin der optionale normale Produktabgleich. Ein direktes Produktziel hat Vorrang vor einem gleichnamigen freien Einkaufsartikel. Das verknüpfte Produkt wird auch nach lokalem Umbenennen gefunden; bei mehreren offenen Einträgen für dasselbe Produkt greift der sichere Rückfall auf freie Artikel.

Erkannte Maßeinheiten ergeben immer einen **freien Artikel**, auch mit Produktalias: `zwei hundert Gramm Gurke` kann zu **Gurken**, Anzahl 1, Beschreibung **200 g** werden. Die Produktpackungsgröße wird weder verändert noch umgerechnet. Ein Produktalias nutzt dabei den Namen seines Ziels für den freien Artikel. Ein gelöschtes Zielprodukt wird markiert; wähle ein gültiges Ziel, bevor dieser Ausdruck wieder übernommen werden kann.

Erlaubt sind bis zu **200 Zuordnungen**, **20 Ausdrücke je Zuordnung**, insgesamt **1.000 Ausdrücke**. Ausdrücke und Ersatznamen dürfen bis zu **200 Zeichen** lang sein. Geänderte Aliasse deuten vorhandene Übernahmen nicht nachträglich um. Probiere eine Formulierung im Test, bevor du sie für neue Alexa-Einträge nutzt. Siehe den [Erkennungsablauf](Alexa-Flow-DE#1-vom-alexa-ausdruck-zum-einkaufsartikel).

## 6. Ohne Amazon-Verbindung testen

Öffne **Test** und gib den Text so ein, wie Alexa ihn in der Liste speichern würde. Die Vorschau braucht **keine Amazon-Verbindung**.

![Vollständiger lesender Test mit wirksamen Optionen und zwei leckeres Bier als Alias für Augustiner](images/de/alexa-test-b12.jpg)

Der Test nutzt aktuelle Einstellungen aus **allen Konfigurationstabs**, einschließlich ungespeicherter Änderungen, sowie sofort gespeicherte Aliasse. Er zeigt wirksame Schalter, ungespeicherte Tabs, erkannten Namen/Anzahl/Beschreibung, Alias, mögliches Produkt und die **Vorschau der Aktion**. Status-/Lösch-/Mengenabgleich und Amazons Sprachverhalten werden nicht getestet.

- Es wird nichts hinzugefügt, erhöht, abgehakt oder gelöscht—auch mit ausgewählter Zielliste nicht.
- Einstellungen, Verarbeitungsstatus und Quellkennungen werden nicht gespeichert.
- Es wird keine Alexa-Liste gelesen und nichts an Amazon gesendet.

**Ohne Zielliste:** Erkennung, Aliasse und Produkttreffer prüfen. **Mit Zielliste:** zusätzlich sehen, ob ein passender Artikel dort hinzugefügt oder seine vorhandene Anzahl erhöht würde. Beides sind lesende Vorschauen. Die echte Übernahme prüft die aktuelle Datenbank später erneut, statt das Ergebnis zu reservieren.

Ausgeschaltete Optionen werden nicht heimlich aktiviert. Ohne Mengenerkennung bleibt `zwei Pepsi Lemon Zero` der ganze Name und passt möglicherweise nicht zum Produkt Pepsi Lemon Zero. Einheitenerkennung bleibt ohne Mengenerkennung wirkungslos. Teste nach Optionsänderungen erneut und speichere die gewünschten Einstellungen in ihren Tabs.

## 7. Häufige Fragen

| Situation | Prüfen |
| --- | --- |
| Keine Alexa-Quelle auswählbar | Alexa Devices in diesem HA einrichten und dessen verfügbare To-do-Entitäten prüfen. |
| Test findet ein Produkt, aber keine Listenaktion | Ohne Ziel gibt es nur die Erkennungsvorschau. Wähle ein lokales Einkaufsziel für die Hinzufügen-/Erhöhen-Vorschau; auch dann ändert Test nichts. |
| Eine Zahl bleibt im Namen | Mengenerkennung aktivieren, passende Sprachen und Ausdruck prüfen. Die Regelsprache im Popup dient nur zum Nachschlagen. |
| Ein scheinbar passendes Produkt bleibt frei | Vollständigen Produktnamen, doppelte Produkte/offene Produkteinträge und erkannte Einheiten prüfen. Direkte Produktaliase umgehen den Automatikschalter, nicht die Einheiten-Sicherheitsregel. |
| Gurke und Gurken bleiben getrennt | Beide Ausdrücke einem Alias zuordnen oder Namen einheitlich verwenden. |
| Neuer lokaler Artikel wird nicht übertragen | **Abgleich mit neuen lokalen Artikeln** wählen und speichern, Eingang aktivieren und zugeordnete Zielliste nutzen. Vorhandene unverknüpfte Artikel werden nicht nachträglich übertragen. Status auf offene/unklare Aufträge prüfen. |
| Eine ausgehende Neuanlage ist unklar | Tatsächliche Alexa-Liste prüfen und richtige neue Quelle manuell verknüpfen. Es wird nicht blind erneut gesendet. |
| Wiederöffnen addiert keine neue Anzahl | Bei derselben Quelle gewollt: Abgleich öffnet den erhaltenen verknüpften Artikel; Eingangsmodus übernimmt ihn nicht erneut. |
| Alexa liest „5 fünf Gurken“ | Mengenabgleich war aktiv, das Zahlwort blieb im Namen. Für künftige Aufträge Mengenerkennung aktivieren und bisherigen Namen getrennt korrigieren. |
| Test funktioniert, Einkaufsliste bleibt unverändert | Gewollt: Test zeigt nur Vorschau. Echte Übernahme braucht gespeicherte aktive Quell-/Zielverbindung und neue oder bestätigte vorhandene Quelle. |

[Freie Namen großschreiben](Shopping-Lists-DE#freie-namen-großschreiben) ist eine Listenoption und gilt auch für Alexa-Eingänge ohne Dashboard. Verknüpfte Produktnamen bleiben unverändert. Übernahmen verwenden normale Zielartikeländerungen; konfigurierte [Skripte](Script-Connection-DE) und [Benachrichtigungen](Notifications-DE) können reagieren. Offline-Test und Regelanzeige ändern keine solchen Daten.

**Weiter:** [Flowdiagramme](Alexa-Flow-DE) · [Einkaufslisten](Shopping-Lists-DE) · [Produkte](Products-DE) · [Datensicherung](Backup-and-Restore-DE).
