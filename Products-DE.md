# Produkte

[English](Products) · **Deutsch**

[Startseite](Home-DE) · [Grundlagen](Concepts-DE) · [Schnellstart](Quick-Start-DE)

Ein Produkt ist ein wiederverwendbarer Datensatz für Einkauf und Inventar. Er beschreibt, **was ein Artikel ist**, nicht wie viel du besitzt oder kaufen möchtest. To-do-Aufgaben verwenden die Produktdatenbank nicht.

Der optionale [Alexa-Produktabgleich](Alexa-DE#optionaler-abgleich-mit-der-gemeinsamen-produktdatenbank) kann einen genauen, eindeutigen Produktnamen für den Einkauf verwenden. Die feste Packungsgröße bleibt erhalten. Erkannte Maßmengen bleiben freie Artikel. Der Offline-Test für Alexa prüft den Produktabgleich auch ohne Zielliste oder Amazon-Verbindung. [Aliasse](Alexa-DE#5-aliasse-für-produkte-und-namen) können mehrere gesprochene Namen ausdrücklich einem Produkt zuordnen, auch ohne automatischen Namensabgleich. Erkannte Einheiten bleiben trotzdem freie Artikel. Ein Namensersatz-Alias folgt dagegen dem optionalen normalen Produktabgleich.

## Drei getrennte Angaben

| Wo? | Beispiel | Bedeutung |
| --- | --- | --- |
| Produkte | Milch, 1 l | Wiederverwendbarer Name, Barcode und weitere Produktangaben. |
| Inventar → Vorrat | Bestand 3, Mindestbestand 2 | Bestand und Einstellungen in dieser Inventarliste. |
| Einkaufskarte → Einkauf | 2 × Milch | Gewünschte Anzahl auf dieser Einkaufsliste. |

Das Löschen eines Einkaufsartikels lässt das Produkt für spätere Suchvorgänge erhalten. Ein Produkt allein zu speichern bucht weder Bestand noch eine Bestellung.

## Ein Produkt anlegen oder auswählen

Normale angemeldete Benutzer können Produkte über die Einkaufslisten- und Inventarkarten anlegen und bearbeiten. Die Bereiche **Produkte** und **Inventar** der Verwaltung erfordern einen Administrator. Produktänderungen über eine Karte ändern trotzdem den gemeinsamen Produktdatensatz. Siehe [Berechtigungen](Backend-Settings-DE).

Du kannst an folgenden Stellen beginnen:

| Ausgangspunkt | Vorgehen |
| --- | --- |
| Verwaltung → Produkte | Wähle **Produkt anlegen** und speichere seine Angaben. Ordne es bei Bedarf anschließend getrennt einem Inventar zu. |
| Verwaltung → Inventar | Wähle **Produkt hinzufügen**. Suche ein vorhandenes Produkt oder nutze zunächst **Neues Produkt erfassen**. Speichere danach Bestand und Inventareinstellungen. |
| Inventarkarte → Einlagern / Erfassen | Wähle ein vorhandenes Produkt oder prüfe und speichere ein neues Produkt mit seiner Inventarzuordnung. |
| Einkaufskarte → Artikel bearbeiten | Wähle **In Produkt-DB übernehmen**. Prüfe die Produktangaben und wähle **Produkt anlegen und verknüpfen**. |

![Vollständiger Inventarzuordnungsdialog mit Produktsuche und Bestandsangaben](images/de/backend-inventory-add-b7.jpg)

*Der Inventardialog verknüpft ein Produkt mit einer Inventarliste. Die Produktsuche zeigt höchstens 100 Treffer; grenze die Suche bei Bedarf ein. Der Button im Feld öffnet die Auswahl.*

Die Inventarkarte bietet außerdem über **Erfassen** ein Neuproduktformular:

![Vollständiges Neuproduktformular der Inventarkarte mit Haferdrink, Anfangsbestand 1 und ohne Mindestbestand](images/de/inventory-add-b7.jpg)

*Dieses Formular erstellt ein Produkt mit seiner Inventarzuordnung. Es unterscheidet sich von der Backend-Produktsuche weiter oben, die ein ausgewähltes Produkt zuordnet. Das ungespeicherte Haferdrinkbeispiel verwendet Anfangsbestand 1 und keinen Mindestbestand.*

Suche vor dem Anlegen eines weiteren Produkts nach Name, Marke oder EAN. Gleichnamige Produkte können unterschiedliche Marken oder Packungsgrößen darstellen. Prüfe diese Angaben vor der Auswahl. Der Ablauf in der Einkaufskarte bietet passende vorhandene Produkte an, damit du einen Datensatz verknüpfen kannst, anstatt eine Dublette anzulegen.

### Direkt in die Produktdatenbank scannen

Seit **1.1.0 Beta 2** kannst du unter **HA List Manager → Produkte** die Kamera öffnen oder die Produktdatenbank als Ziel eines aktiven Scanners wählen. Ein Scan öffnet den Produkteditor. Prüfe Name und Angaben und speichere. Offene Scans lassen sich nach dem Schließen des Editors wieder öffnen. Pro wartendem Scan kann jeweils ein Editor die Daten bearbeiten.

Für lokal unbekannte Barcodes greift die Integration auf die [konfigurierte Produktdatenquelle](Backend-Settings-DE#produktdatenquelle) zu. Seit **1.1.0 Beta 6** können Admins dafür einen kompatiblen eigenen Server wählen.

## Eine alte EAN-Datenbank übernehmen

Ein Administrator kann beim [Import einer alten Karte als Inventar](Data-Import-DE#optionale-ean-datenbank) **EAN-Datenbank übernehmen** aktivieren. Wähle die bisherige eigene EAN-To-do-Entität. Ein konfiguriertes `ean_database_entity` schlägt die Quelle vor, schaltet die Übernahme aber nicht automatisch ein.

Der gesamte ausgewählte Katalog landet zentral unter Produkte, auch Produkte ohne Inventarbestand. Dieselben Produkte lassen sich anschließend über Name oder EAN in Einkaufslisten auswählen. Eine identische EAN verwendet das vorhandene Produkt unverändert weiter. Ein gleicher Name allein führt keine Produktdatensätze zusammen. Übernommene Kategorievorgaben gehören zur neuen Inventarliste und nicht zum globalen Bereich.

Inventare verknüpfen ihren Bestand über eine ausdrückliche EAN oder einen eindeutig passenden Namen. Wähle bei mehrdeutigen Namen in der Vorschau ein Produkt oder behalte einen einfachen Datensatz und prüfe die Zuordnungen erneut. Bestände werden nicht auf alle möglichen Produkte kopiert. Auch mit **Ohne Listeneinträge** lässt sich der Katalog übernehmen: Es entstehen Produkte ohne Bestandsdatensätze. Den vollständigen Ablauf mit Vorschau und Bestätigung erklärt die [Datenübernahme](Data-Import-DE).

## Produktangaben

| Feld | Zweck |
| --- | --- |
| Eigener Produktname | Der Name, den du verwenden möchtest. |
| Originaler Produktname | Der von Open Food Facts gelieferte Originalname, sofern verfügbar. |
| EAN | Optionaler Barcode. Auch Bananen oder selbstgemachte Lebensmittel lassen sich ohne EAN speichern. |
| Marke | Optionaler separater Markenwert. |
| Packungsmenge | Größe einer Einheit, etwa 1 l oder 500 g. Sie ist unabhängig von Bestand und Einkaufsanzahl. |
| Bild-URL | Optionales Produktbild. |
| Kategoriezuordnung | Gespeicherte Kategorie-Vorgaben für die jeweiligen Geltungsbereiche und Listen. |
| Labels | Weitere Eigenschaften, etwa Frühstück oder Bio. |

Im Produktdialog der Verwaltung prüft **Aktualisieren**, ob die EAN bereits einem Produkt zugeordnet ist, und ruft Produktangaben von der [konfigurierten Quelle](Backend-Settings-DE#produktdatenquelle) ab. Prüfe das Ergebnis; der Abruf speichert das Formular noch nicht. Fehlende externe Daten verhindern die manuelle Eingabe des Produkts nicht.

Der Produkteditor bietet in Einkauf, Inventar und Verwaltung dieselben Produktfelder und denselben Abrufablauf. Die umgebende Kategorieauswahl und die Speicheraktionen richten sich danach, wo du ihn geöffnet hast.

![Vollständiger Produkteditor mit gemeinsamen Produktangaben und Rückweg zum Inventarartikel](images/de/product-editor-b8.jpg)

Aus einer Bestandskorrektur führt **Zurück zum Inventarartikel** zu deren offenem Formular zurück. **Speichern** aktualisiert vorher das Produkt und führt ebenfalls zurück. Offene Angaben zu Bestand, Mindestbestand und Inventar bleiben im übergeordneten Entwurf; das Speichern des Produkts bucht sie nicht. Aus einem Einkaufsartikel erhält **Zurück zum Artikel** dessen Entwurf. In der Verwaltung aktualisiert Speichern das Produkt direkt.

Geänderte Produktfelder zeigen **Noch nicht gespeichert**, auch bei der ersten Übernahme eines Einkaufsartikels in die Produktdatenbank. Zurück oder Abbrechen fragt vor dem Verwerfen ungespeicherter Änderungen. Das Produkt zu speichern bleibt vom Speichern offener Änderungen seines Einkaufs- oder Inventareintrags getrennt.

Darstellungsoptionen der Karten können Marke und Packungsmenge ergänzen. Bei **Beispiel-Milch – 1 l** muss die separate Marke „Beispiel“ beispielsweise nicht nochmals angehängt werden, wenn sie bereits im Namen enthalten ist.

## Externe Produktaktualisierungen prüfen

Beim Abrufen oder Aktualisieren von Open-Food-Facts-Daten in der Verwaltung und den Produktdialogen der Einkaufslisten-/Inventarkarte gilt:

- Ein fehlender oder leerer externer Wert leert kein ausgefülltes lokales Feld. Zum Beispiel bleiben manuell eingetragene **500 ml** erhalten, wenn der Abruf keine Packungsmenge liefert.
- Leere lokale Felder können aus dem Abruf ergänzt werden. Für einen abweichenden nicht leeren Wert zeigt **Änderungen aus Open Food Facts** bisherigen und vorgeschlagenen Wert mit einer zunächst nicht ausgewählten Checkbox.
- Wähle nur die gewünschten Ersetzungen aus. Dein eigener Produktname bleibt erhalten. Das Formular bleibt ein Entwurf, bis du **Speichern** beziehungsweise die entsprechende Anlegen-/Verknüpfen-Aktion verwendest.

![Vollständiger deutscher Produktdialog mit optionalen Open-Food-Facts-Ersetzungen vor dem Speichern](images/de/product-refresh-b6.jpg)

*Prüfe jeden Änderungsvorschlag. Ein erfolgreicher Abruf bestätigt nicht, dass der externe Wert genauer ist als deine eigene Angabe.*

## Produktkategorien als Vorgabe

Ein Produkt kann je nach Kontext unterschiedliche Kategorie-Vorgaben haben. Öffne **Kategoriezuordnung** in seinem Verwaltungsdialog. **Global** liefert eine allgemeine Vorgabe; klappe **Abweichende Zuordnungen** für spezifischere Einstellungen auf.

**Global → Listentyp → Diese Liste** — die Priorität steigt nach rechts, innerhalb der für die ausgewählte Liste aktivierten Geltungsbereiche.

Milch kann zum Beispiel global **Getränke** und speziell in Vorrat **Kühlprodukte** verwenden. **Produktvorgabe verwenden** im Inventardialog nutzt die für Vorrat wirksame Vorgabe. Eine ausdrücklich beim Inventareintrag ausgewählte Kategorie überschreibt sie nur dort.

Beim **Anlegen oder Bearbeiten eines Produkts** aus einem Einkaufsartikel behält die ausgewählte gespeicherte Kategorie ihren Geltungsbereich. Eine globale Kategorie legt die globale Produktzuordnung an oder ersetzt sie. Eine Kategorie für den Listentyp Einkauf ändert die entsprechende Typ-Zuordnung. Eine Kategorie dieser einzelnen Liste ändert deren listenspezifische Zuordnung. Andere Kontexte bleiben erhalten. Prüfe den in der Auswahl angezeigten Bereich; eine globale Vorgabe wird nicht automatisch auf die aktuelle Liste begrenzt.

Die Checkbox gilt **nur für den aktuellen Einkaufsartikel**, sowohl bei der ersten Übernahme eines freien Artikels als Produkt als auch beim Bearbeiten eines bereits verknüpften Produkts:

- **Ohne Häkchen:** Die Produktvorgabe wird gespeichert, ohne vorhandene Einkaufsartikel zu verschieben.
- **Mit Häkchen:** Zusätzlich wird dieser eine Einkaufsartikel in die gewählte Kategorie verschoben. Andere Einträge desselben Produkts in dieser oder einer anderen Liste bleiben unverändert.

Das Entfernen einer listenspezifischen Produktzuordnung entfernt keine allgemeineren Vorgaben. Sie können bei späteren Ergänzungen weiterhin greifen. Verwende den vollständigen Kategoriezuordnungseditor der Verwaltung, um alle Kontexte zu prüfen.

Die Verwaltung **Kategorie → Produktzuordnungen** behält bewusst ihr anderes Verhalten: Eine feste listenspezifische Neuzuordnung dort synchronisiert verknüpfte Einträge dieser Liste. Diese Sammelzuordnung wird im Produktdialog der Einkaufskarte nicht verwendet.

**Dynamische Kategorien können nicht als gespeicherte Produktvorgabe dienen.** Im Übernahmedialog der Einkaufskarte führt ein nicht dauerhaft angelegter Kategoriename zu einer Warnung und verhindert das Speichern. Wähle eine gespeicherte Kategorie, lasse die Kategorie leer oder lass sie vorher durch einen Administrator dauerhaft anlegen. Siehe [Kategorien und dynamische Kategorien](Categories-DE#dynamische-kategorien).

Die Kategorie-/Labelsuchfelder eines Produkts bieten den Ausklappbutton und einen Rasterbutton für ein Chip-Popup. Die Produktverwaltung behält getrennte Kategoriezuordnungen für Global, Listentyp und einzelne Listen; das Popup eines Felds bietet nur dessen Kategorien an. Produktlabels können aus mehreren Bereichen mit Bereichs-/Listenhinweisen angezeigt werden, weil sie zum gemeinsamen Produkt gehören. **Auswahl übernehmen** im Popup ändert den Formularentwurf; **Speichern** speichert das Produkt.

![Vollständiger Backend-Produkteditor mit Kategoriezuordnungen und beiden Aktionen im Labelsuchfeld](images/de/backend-product-editor-b8.jpg)

Die bebilderten Anleitungen zu [Kategorien](Categories-DE#eine-kategorie-beim-eintrag-auswählen) und [Labels](Labels-DE#labels-zuweisen) erklären die Auswahl. Die oben beschriebene Checkbox bei der Einkaufsproduktübernahme bestimmt weiterhin, ob nur der aktuelle Einkaufsartikel mitverschoben wird.

### Produktvorgaben direkt aus dem Einkaufsartikel speichern

Das **Artikelformular** einer lokalen Einkaufsliste bietet zwei zunächst ausgeschaltete Abkürzungen, wenn es mit einem gespeicherten Produkt verknüpft ist:

- **Für dieses Produkt in dieser Liste als Vorgabe speichern** merkt sich die gewählte dauerhaft angelegte Kategorie nur für diese Liste. Globale/typbezogene Produktvorgaben und andere vorhandene Einkaufsartikel bleiben erhalten. Das unterscheidet sich von der Bereichsauswahl im oben beschriebenen getrennten Produkteditor.
- **Labels auch am Produkt speichern** übernimmt die in dieser Liste angebotenen Labels am gemeinsamen Produkt. Die Vorschau nennt Ergänzungen und Entfernungen samt Geltungsbereich. Eine globale oder typbezogene Produktzuordnung zu ändern kann Vorgaben anderer Listen betreffen; andere vorhandene Einkaufsartikel werden nicht umgeschrieben. Nicht verfügbare oder überlagerte Produktzuordnungen bleiben erhalten.

Beide Optionen wirken erst mit **Speichern** des Artikels. Ohne gespeichertes Produkt sind sie deaktiviert und verweisen auf die vorherige Übernahme in die Produktdatenbank. Das ist eine bewusste Auswahl, keine automatische Produktanlage. Siehe [Einkaufsablauf mit Screenshot](Shopping-Lists-DE#kategorie-und-labels-als-produktvorgabe-merken) und [Labelbeispiel](Labels-DE#einkaufslabels-am-produkt-speichern).

## Was du wo bearbeitest

- Gemeinsame Produktangaben bearbeitest du im Produktdialog der Einkaufslisten-/Inventarkarte oder unter **Produkte** in der Admin-Verwaltung. Sie gehören zum wiederverwendbaren Produktdatensatz.
- Bestand, Mindestbestand und Nachbestelleinstellungen bearbeitest du am **Inventareintrag** der entsprechenden Inventarliste.
- Einkaufsanzahl und eintragsspezifische Angaben bearbeitest du am **Einkaufsartikel**.

Eine Änderung des Produktdatensatzes ist keine Bestandsbuchung. Auch das Erledigen eines Einkaufs ist keine Bestandsbuchung. Nutze den Inventarablauf, wenn du die Einkäufe einlagerst.

## Suche und Namensoptionen im Backend

Die Produktseite durchsucht eigenen und originalen Namen, EAN, Marke, Kategorie und Labels. Zusätzlich gibt es einen Label-Filter und seitenweise Ergebnisse. Diese Ansicht ist von der auf 100 Treffer begrenzten Inventarzuordnungsauswahl getrennt. Ein Produktbild lässt sich über die Zeile vergrößert öffnen.

Die Buttons **Marke** und **Menge** im Produktdialog können diese Angaben an den eigenen Produktnamen anhängen. Zentrale [Einstellungen](Backend-Settings-DE) geben die Vorgaben für neue Open-Food-Facts-Ergebnisse vor. Die Darstellungsoptionen einer Karte steuern unabhängig davon ergänzende Angaben in ihrer Anzeige. Der originale Produktname ist in der Verwaltung ein schreibgeschützter Abrufwert. Eine optionale EAN muss aus 4 bis 32 Ziffern bestehen; prüfe gegebenenfalls die Warnung zu einer bereits vergebenen EAN vor dem Speichern.

Inventarlabels sind Produkteigenschaften. Das Ändern im Produktdialog des Inventars ändert das gemeinsame Produkt. Einkaufs- und To-do-Einträge haben getrennte Zuordnungen; die optionale Produkt-Checkbox der Einkaufskarte ändert zusätzlich das gemeinsame Produkt. Siehe [Labels](Labels-DE#labels-zuweisen).

Beim Bearbeiten über eine Inventarkarte bleiben Labels außerhalb der dort aktivierten Bereiche am gemeinsamen Produkt erhalten, obwohl diese Karte sie nicht zur Auswahl anbietet.

## Zuordnung entfernen oder Produkt löschen?

Das Entfernen einer Inventarzuordnung erhält das Produkt. Beim Löschen des **Produkts selbst** unter Produkte werden seine Inventardatensätze und Produktzuordnungen entfernt. Verknüpfte Einkaufsartikel verlieren den Produktbezug, statt selbst zu Produkten zu werden. Gespeicherte Artikel-Chips können ihren Namen behalten und den Verweis auf das gelöschte Produkt verlieren. Lies die Bestätigung und verwende vor einer Bereinigung, die rückgängig gemacht werden können soll, eine [Datensicherung](Backup-and-Restore-DE).

**Weiter:** [Einkaufslisten](Shopping-Lists-DE) · [Inventar](Inventory-DE) · [Kategorien](Categories-DE) · [Labels](Labels-DE) · [Durchgängiges Beispiel](Categories-and-Labels-Example-DE).
