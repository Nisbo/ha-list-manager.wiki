# To-do-Listen

[English](To-do-Lists) · **Deutsch**

[Startseite](Home-DE) · [Schnellstart](Quick-Start-DE) · [Kategorien](Categories-DE) · [Skript-Anbindung](Script-Connection-DE)

Eine To-do-Liste erfasst, **was zu erledigen ist**: Müll rausbringen, Rauchmelder prüfen oder einen Server aktualisieren. Aufgaben haben eigene Beschreibungen, Kategorien, Labels, Termine und Wiederholungsintervalle. Sie erzeugen keine Produkteinträge, buchen keinen Inventarbestand und brauchen keine Barcodes.

Normale angemeldete Benutzer können Aufgaben in der Karte anlegen, bearbeiten, erledigen, neu terminieren und entfernen. Backend-Listenkonfiguration sowie Skript- und Benachrichtigungseinrichtung bleiben Admins vorbehalten. Siehe [Berechtigungen](Backend-Settings-DE).

Diese Anleitung verwendet **Aufgaben** als Beispiel. Die Screenshots zeigen die deutsche Oberfläche mit neutralen Aufgaben und Vorlageneinstellungen.

Aufgaben der ursprünglichen Karte lassen sich mit Kategorien, konfigurierten Chips, Terminen und unterstützten Wiederholungsintervallen per [Datenübernahme](Data-Import-DE) kopieren. Das Ergebnis ist eine neue lokale To-do-Liste ohne Produkteinträge.

## 1. Backend-Liste anlegen und konfigurieren

Öffne als Administrator **HA List Manager → Listen → Liste anlegen** und wähle **Aufgabenliste**. Gib einen Namen ein, prüfe die angebotenen Inhalte und speichere.

![Vollständiger deutscher Aufgabenlisten-Dialog mit Kategorie-, Label- und Vorlagenfreigaben](images/de/todo-list-b11.jpg)

### Optionen der Backend-Liste

| Option | Wirkung |
| --- | --- |
| Name | Gemeinsamer Listenname. Eine Dashboard-Karte kann einen abweichenden Anzeigetitel verwenden. |
| Listentyp | Beim Anlegen Aufgabenliste auswählen. Der Typ lässt sich später nicht ändern. |
| Symbol | Optionales Listensymbol; ohne Vorgabe gilt das passende Standardsymbol. |
| Ersten Buchstaben freier Einträge großschreiben | Standardmäßig aus. Schreibt Aufgabennamen beim Anlegen oder Bearbeiten groß; das Aktivieren benennt bestehende Aufgaben nicht rückwirkend um. |
| Globale Kategorien | Bietet für alle Listentypen gespeicherte Kategorien an. |
| Kategorien dieses Listentyps | Bietet To-do-Kategorien an. Eigene Kategorien dieser Liste bleiben verfügbar. |
| Globale Labels | Bietet für alle Listen gespeicherte Labels an. |
| Labels für diesen Listentyp | Bietet To-do-Labels an. Eigene Labels dieser Liste bleiben verfügbar. |
| Vorlagen für alle To-do-Listen | Bietet gemeinsame Aufgabenvorlagen zusätzlich zu den Vorlagen dieser Liste an. Artikel-Chips für Einkauf/Inventar gehören nicht hierher. |

Diese Großschreibung gehört zur Backend-Liste und gilt beim Anlegen oder Bearbeiten freier Aufgabennamen auch ohne geöffnetes Dashboard. Beispielsweise kann `kühlschrank reinigen` zu **Kühlschrank reinigen** werden. Es entsteht kein Produktdatensatz. Siehe die [Erklärung der gemeinsamen Listenoption](Shopping-Lists-DE#freie-namen-großschreiben).

Öffne die gespeicherte Liste für **Übersicht** und **Einträge**. Die Übersicht enthält eigene Kategorien, Labels und Vorlagen, Inhaltsfreigaben und bekannte Dashboard-Verwendung. **Liste bearbeiten** öffnet die Konfiguration, **Eintrag anlegen** die Aufgabe und **Skript-Anbindung** das optionale Listenskript.

Das Abschalten von Kategorie- oder Labelbereichen kann vorhandene Zuordnungen verändern. Lies die Auswirkungsbestätigung vor dem Speichern. Gemeinsame Definitionen werden dadurch nicht gelöscht.

Das sind **Backend-Aufgabenlisten von HA List Manager**. Du musst keine gewöhnliche HA-Entität vom Typ <code>todo.*</code> auswählen. Die [Bring!-Verknüpfung](Shopping-Lists-DE) ist ein eigener Einkaufsablauf.

## 2. Dashboard-Karte verbinden

Wähle in der Kartenauswahl die **HA-List-Manager-To-do-Karte** und die gewünschte Liste anhand ihres lesbaren Namens im Entitätsfeld. Mehrere Karten können dieselben Aufgaben anzeigen.

| Kartenbereich | Typische Einstellungen |
| --- | --- |
| Kopf und Layout | Eigener Titel, Symbol und Symbolfarbe; normale/große Ansicht; einklappbare Darstellung. |
| Aufgabenanzeige | Beschreibung und Labels, Schriftgröße, Trennlinien und Abstände. |
| Kategorien | Reihenfolge, Zähler, Terminangaben und Warnsymbole. |
| Label-Gruppierung | Optionaler Button zum Wechseln zwischen Kategorie- und Label-Abschnitten, mit im Browser gespeicherter Ansicht. |
| Aufgabenreihenfolge und Erledigung | Termin, alphabetisch oder manuell; erledigte Aufgaben anzeigen, ausblenden oder ans Ende stellen. |
| Suche und Filter | Eingabesuche, vorübergehendes Öffnen von Treffergruppen, anfänglicher Datumsfilter und optionaler Filterbutton. |
| Aktionen | Standardaktion und Verhalten bei kurzem Tippen oder langem Drücken. Siehe unten. |
| Vorlagen | Sichtbarkeit, Position, Filter, Gruppierung und Popupbutton im Eingabefeld. |
| Vorwarnzeiten | Eigene Minutenwerte für stündliche, tägliche, monatliche und nicht wiederholte Aufgaben; 0 schaltet die orange Vorwarnung aus, und es gibt eine Option für rote Warnungen bei Terminen ohne Uhrzeit. |
| Optionale Ausgaben | Teilen und PDF. Ziele und Skripte werden im Backend konfiguriert. |

**120 Minuten entsprechen zwei Stunden** Vorwarnzeit. Diese Optionen steuern die Anzeige in der Karte; sie planen nicht von selbst eine Handynachricht. Das Ausblenden einer Beschreibung oder eines Labels in einer Karte entfernt diese Daten nicht aus der Aufgabe.

### Eine URL zur Aufgabe hinzufügen

Seit **1.2.0b3** kannst du beim Anlegen oder Bearbeiten einer Aufgabe unter **URL (optional)** eine HTTP- oder HTTPS-Adresse speichern. Aktiviere im Karteneditor **Link-Symbol neben dem Aufgabennamen anzeigen**, um die Adresse direkt aus der Aufgabenzeile in einem neuen Tab zu öffnen. Die Option ist standardmäßig aus.

### Optionale Labelansicht

Im Karteneditor findest du **Allgemein → Umschaltbare Label-Gruppierung**. Wähle **Deaktiviert** (Standard), **Aktiviert – zunächst Kategorien** oder **Aktiviert – zunächst Labels**. Bei aktivierter Funktion erscheint ein Button in der Optionsleiste. Seine letzte Auswahl wird für diese Karte im aktuellen Browser gespeichert und hat Vorrang vor der Startansicht.

Zum Beispiel kann **Rauchmelder prüfen** unter **Monatlich** und **Sicherheit** erscheinen und seine ursprüngliche Kategorie behalten. Erledigen, Bearbeiten, Terminänderungen und Löschen aktualisieren jede Darstellung derselben Aufgabe. Die Gesamtzahl verdoppelt sich nicht. Label-Abschnitte verwenden die Symbole und Farben der Labels; Aufgaben ohne Labels erscheinen unter **Ohne Label**. Der gemeinsame Auf-/Zuklappbutton folgt der aktiven Gruppierung. Kategorie- und Label-Abschnitte behalten getrennte gespeicherte Zustände. Siehe [Label-Gruppierung](Labels-DE#nach-labels-gruppieren) und das [durchgängige Beispiel](Categories-and-Labels-Example-DE). PDF und Listenbenachrichtigungen behalten ihre bisherige Ausgabe nach Kategorien.

Farbige Kategorie- und Labelköpfe erhalten automatisch einen lesbaren hellen oder dunklen Vordergrund. Auch weiße Labels bleiben dadurch lesbar. Siehe [Kopffarben](Categories-DE#kopffarben-und-suchtreffer).

### In zugeklappten Gruppen suchen

**Allgemein → Gruppen bei Suche automatisch öffnen** ist im nativen Karteneditor standardmäßig eingeschaltet. Die Option greift, wenn **Aufgaben beim Tippen filtern** die Listeneinträge filtert. Das Filtern von Vorlagen allein aktiviert sie nicht.

Suchst du zum Beispiel nach **Rauchmelder**, öffnet sich der zuvor zugeklappte Abschnitt **Haushaltspflege**, wenn er einen Treffer enthält. Das funktioniert in der Kategorie- und Labelansicht. Beim Leeren des Eingabefelds per X-Button oder Tastatur gilt wieder der vorherige Zustand: Zuvor geschlossene Abschnitte schließen sich wieder, zuvor offene bleiben offen. Die Suche verändert den gespeicherten Browserzustand nicht. Während der vorübergehenden Öffnung bleiben Treffergruppen offen; der gemeinsame Zuklappbutton ist nicht verfügbar.

Schalte **Gruppen bei Suche automatisch öffnen** aus, um Abschnitte auch bei der Suche in ihrem gespeicherten Zustand zu lassen. Der Listenfilter selbst bleibt dabei aktiviert.

Der Aufgabenfilter ist in der To-do-Karte standardmäßig ausgeschaltet. Aktiviere **Aufgaben beim Tippen filtern**, wenn die Eingabe auch vorhandene Aufgaben filtern soll.

## 3. Aufgaben anlegen und bearbeiten

Gib in der Karte einen Namen ein und nutze **Hinzufügen** oder Enter. Prüfe das geöffnete Aufgabenformular und speichere mit **Aufgabe anlegen**. Zum Bearbeiten einer vorhandenen Aufgabe klicke auf ihren Namen.

![Vollständiger deutscher Aufgabeneditor mit Schnellaktionen, Fälligkeit, Intervall und getrennt einklappbarer Kategorie und Labels](images/de/todo-editor-b9.jpg)

**Kategorie** und **Labels** sind getrennt einklappbar. Ein Klick auf eine Überschrift öffnet oder schließt nur diesen Bereich; die Kategorieüberschrift öffnet keine Ausklappliste. Der Browser merkt sich jeden Zustand für diese Karte und diesen Benutzer. Geschlossene Überschriften zeigen die Kategorie beziehungsweise Labelanzahl. Die Schnellbuttons ändern die Auswahl auch geschlossen, ohne den Entwurf zu verlieren oder die Änderungsüberwachung abzuschalten.

Das Beispiel **Rauchmelder prüfen** enthält eine Beschreibung, eine optionale Fälligkeit mit Uhrzeit und ein Wiederholungsintervall. Es ist eine Aufgabe, kein Inventarprodukt. Auf schmalen Bildschirmen stehen Datum und Uhrzeit in getrennten Zeilen über die volle Breite; Intervall und Einheit bleiben ausgerichtet.

![Vollständiger mobiler Aufgabeneditor mit getrennten Datums- und Uhrzeitzeilen, ausgerichtetem Intervall und Änderungsanzeige](images/de/todo-editor-mobile-b8.jpg)

*Rauchmelder prüfen ist am 1. Dezember um 09:00 fällig und wiederholt sich alle sechs Monate. Die geänderte Beschreibung ist noch ein Entwurf.*

Die drei Schnellaktionssymbole unter dem Titel öffnen **Kategorie**, **Labels** und **Als Vorlage speichern**. **Schnellleiste beim Bearbeiten anzeigen** im nativen Karteneditor ist standardmäßig eingeschaltet. Ohne die Leiste bleiben die normalen Kategorie-/Labelfelder und die Vorlagenaktion am unteren Rand verfügbar.

Sobald sich eine vorhandene Aufgabe ändert, erscheint **Noch nicht gespeichert**. **Abbrechen** oder Schließen fragt nach dem Verwerfen der Änderungen. Brichst du diese Rückfrage ab, bleiben Entwurf, Fokus und Scrollposition erhalten. Speichern übernimmt die Aufgabe ohne zusätzliche Verwerfungsfrage. Auch Datum, Uhrzeit, Intervall, Kategorie und Labels werden dabei berücksichtigt.

**Als Vorlage speichern** aus dem Editor verwendet den aktuellen Entwurf mit Beschreibung, Kategorie, Labels und Wiederholung. Nach dem Speichern oder Abbrechen des Vorlagenformulars kommst du zum unveränderten Aufgabenentwurf zurück. Eine Vorlage zu speichern speichert nicht die bearbeitete Aufgabe und legt keine weitere Aufgabe an; nutze dafür getrennt **Speichern** im Aufgabenformular.

### Das entsprechende Backend-Formular

Öffne **Listen → Aufgaben → Einträge** und lege dort eine Aufgabe an oder bearbeite eine vorhandene:

![Vollständiges deutsches Backend-Aufgabenformular mit gespeicherter und dynamischer Kategorie, Datum, Uhrzeit, Intervall und Labels](images/de/backend-todo-editor-b7.jpg)

| Aufgabenfeld | Beispiel und Bedeutung |
| --- | --- |
| Name / Aufgabe | Rauchmelder prüfen. |
| Beschreibung | Anleitung oder Notiz zu dieser Aufgabe. |
| Kategorie | Eine wirksame Kategorie, etwa Haushaltspflege. |
| Dynamische Kategorie | Ein nur für diese Liste geltender Kategoriename, wenn keine gespeicherte Kategorie passt. In der Karte wird er ins Kategoriefeld eingegeben; im Backend gibt es ein separates Namensfeld. |
| Fällig am / Fälligkeit | Optionales Fälligkeitsdatum. |
| Uhrzeit | Optional und nach Auswahl eines Datums verfügbar. Leer lassen für eine Aufgabe ohne Uhrzeit. |
| Wiederholen alle | Optionale positive ganze Zahl mit Stunden, Tagen oder Monaten als Einheit. Leer bedeutet kein Wiederholungsintervall. |
| Labels | Mehrere zusätzliche Eigenschaften, etwa Obergeschoss und Sicherheit. |

Eine Aufgabe kann einen Termin ohne Wiederholung oder ein Intervall ohne anfänglichen Termin haben. **Das Intervall allein erzeugt kein Startdatum**. Setze zuerst einen Termin, bevor du eine Aktion zur nächsten Fälligkeit nutzt.

### Kategorien, dynamische Kategorien und Labels

Für verfügbare Definitionen gilt **Global → To-do-Listen → Diese Liste**, mit höherer Priorität nach rechts. Gleichnamige Definitionen werden zur wirksamen Auswahl zusammengeführt. Welche gemeinsamen Bereiche verfügbar sind, bestimmt die Liste.

Eine dynamische Kategorie gehört zu dieser Liste und wird nicht automatisch eine gespeicherte globale oder typweite Definition. Ein Admin kann sie im Backend mit **Dauerhaft speichern** wiederverwendbar machen. Labels ergänzen Eigenschaften über Kategoriegrenzen hinweg und stammen aus gespeicherten Definitionen. Siehe [Kategorien](Categories-DE) und [Labels](Labels-DE).

Beide Suchfelder haben einen **Tipp-/Handbutton** für die Ausklappliste und einen **Rasterbutton** für ein durchsuchbares Chip-Popup. Eine Kategorie wählst du direkt; mehrere Labels schaltest du an oder aus und bestätigst **Auswahl übernehmen**. Bis zum Speichern des übergeordneten Formulars ändert das nur den Aufgabenentwurf. **Abbrechen** im Popup behält die vorherige Auswahl. Dieselben Bedienelemente gibt es in den Aufgaben-/Vorlageneditoren der Verwaltung. Siehe [Kategorien](Categories-DE#eine-kategorie-beim-eintrag-auswählen) und [Labels](Labels-DE#labels-zuweisen).

Status- und Fehlermeldungen haben rechts ein **X**. Das Schließen einer Meldung erledigt, öffnet oder löscht keine Aufgabe. Siehe [Eine Meldung schließen](Concepts-DE#eine-meldung-schließen).

## 4. Passende Aufgabenaktion wählen

Die checkboxförmige **Aktionsbox** öffnet entweder ein Menü oder führt eine konfigurierte Schnellaktion aus. **Sie ist nicht immer eine einfache Erledigt-Checkbox.** Prüfe im Karteneditor **Standardaktion** und **Verhalten der Aktionsbox**.

| Verhalten | Kurz tippen | Etwa 0,6 Sekunden lang drücken |
| --- | --- | --- |
| Menü öffnen | Öffnet das Aktionsmenü. | Keine getrennte Schnellaktion. |
| Tippen: Menü / lang: Standardaktion | Öffnet das Menü. | Führt die Standardaktion aus. |
| Tippen: Standardaktion / lang: Menü | Führt die Standardaktion aus. | Öffnet das Menü. |

Wähle im Menü eine Aktion und **Ausführen**. Das Öffnen des Menüs allein führt noch keine Aktion aus.

![Vollständiges deutsches Aktionsmenü mit Erledigung, Bearbeitung, Vorlage, Terminaktionen und Löschen](images/de/todo-actions.png)

*Das Menü bietet nur die auf diese Aufgabe anwendbaren Aktionen an. Die Kartenkonfiguration bestimmt, ob kurzes Tippen oder langes Drücken das Menü öffnet.*

| Aktion | Ergebnis |
| --- | --- |
| Als erledigt markieren / Wieder öffnen | Ändert nur den Erledigungszustand. Das Wiederholungsintervall wird nicht automatisch weitergeschoben. |
| Aufgabe bearbeiten | Öffnet die bearbeitbaren Aufgabenfelder. |
| Als Vorlage speichern | Öffnet ein separates Vorlagenformular. Dadurch entsteht nicht sofort eine weitere Aufgabe. |
| Fälligkeit entfernen | Entfernt den Termin und behält Intervall und Erledigungszustand. Erfordert einen vorhandenen Termin. |
| Nächste Fälligkeit setzen | Geht vom bisherigen Termin in Intervallschritten bis zu einem zukünftigen Termin weiter und lässt die Aufgabe offen. Erfordert Datum und Intervall. |
| Nächste Fälligkeit ab jetzt | Addiert ein Intervall zum Aktionszeitpunkt und lässt die Aufgabe offen. Erfordert Datum und Intervall. |
| Aufgabe löschen | Öffnet eine separate Löschbestätigung. |

Nicht verfügbare Terminaktionen sind deaktiviert. Die nächsten Fälligkeiten **ändern dieselbe Aufgabe**. Sie erzeugen weder eine Ausführungshistorie noch eine neue Aufgabe für jedes verpasste Intervall.

### Prüfzeitpunkt erfassen und Überwachung pausieren

Seit **1.1.0** speichert die Karte beim Erledigen und beim Setzen einer neuen Fälligkeit den Zeitpunkt **Zuletzt geprüft**. Im Aktionsmenü kannst du ihn auch direkt setzen. Im Karteneditor legst du fest, ob der Zeitpunkt angezeigt wird und ob er neben der Fälligkeit steht. Mit **Überwachung pausieren** bleibt die Fälligkeit erhalten. Fälligkeitswarnungen und die Berechnung der nächsten anstehenden Aufgabe lassen diesen Eintrag dann aus.

### QR-Aktionen für bestehende Aufgaben

Seit **1.1.0** findest du im Aufgabenmenü **QR-Code erstellen …**. Wähle Erledigen, neue Fälligkeit ab jetzt, neue Fälligkeit auf Basis des bisherigen Datums oder ausschließlich **Zuletzt geprüft** setzen. Du kannst den QR-Code kopieren, herunterladen oder drucken. Er bleibt gültig, wenn du die Aufgabe umbenennst.

Lies den Code mit der Kamera über die To-do-Buttonleiste. Kamerascans fragen standardmäßig nach einer Bestätigung. Im Karteneditor kannst du die direkte Ausführung aktivieren. Registrierte Scanner verarbeiten die Aktion zentral, unabhängig von ihrer zugeordneten Liste und auch bei geschlossener To-do-Karte. Eine pausierte Aufgabe bleibt dabei pausiert.

### Aufgaben manuell sortieren

Seit **1.1.0** bietet der Karteneditor für lokale Aufgaben die Sortierung **Manuell per Drag & Drop**. Verschiebe Aufgaben innerhalb ihrer Kategorie am Ziehgriff oder mit den Pfeiltasten. Die Positionen ausgeblendeter Einträge bleiben beim Filtern erhalten. Ziehgriffe gibt es in der Kategorieansicht. Die Fälligkeit bleibt die Standardsortierung.

### Beispiel: Zeitplan beibehalten oder Intervall neu starten

**Rauchmelder prüfen** war am **1. November um 10:00** fällig und wiederholt sich alle **7 Tage**. Du führst die Aktion am **3. November um 15:00** aus:

- **Nächste Fälligkeit setzen:** Neuer Termin **8. November um 10:00**. Der bisherige Zeitplan bleibt der Bezugspunkt.
- **Nächste Fälligkeit ab jetzt:** Neuer Termin **10. November um 15:00**. Das Intervall beginnt mit der Aktion neu.
- **Als erledigt markieren:** Aufgabe erledigt, Termin bleibt **1. November um 10:00**. Öffne sie wieder oder nutze bei Bedarf eine Terminaktion.

Bei Aufgaben ohne Uhrzeit bleiben tägliche und monatliche Terminverschiebungen ohne Uhrzeit. Monate sind Kalendermonate, keine festen 30-Tage-Zeiträume. Termine am Monatsende können in den Folgemonat überlaufen. Verwende ein Tagesintervall, wenn du eine feste Anzahl Tage brauchst.

## 5. Fällige Aufgaben finden und erledigte Arbeit verwalten

Die Karte kann **fällige**, **bald fällige** und zukünftige Aufgaben kennzeichnen. Eine Aufgabe ohne Uhrzeit ist am gewählten Tag fällig, eine mit Uhrzeit zu diesem Zeitpunkt. Erledigte Aufgaben erzeugen nicht dieselbe aktive Terminwarnung.

### Rote Warnungen ohne Uhrzeit und optionale orange Vorwarnung

Im nativen Karteneditor findest du unter **Vorwarnzeiten** die Option **Aufgaben ohne Uhrzeit erst nach Tagesende rot markieren**. Sie ist **standardmäßig aus**.

| Einstellung | Aufgabe mit Datum ohne Uhrzeit | Aufgabe mit genauer Uhrzeit |
| --- | --- | --- |
| Aus | Ab Beginn ihres lokalen Fälligkeitstags rot. | Zum genauen Termin rot. |
| Ein | Ab der nächsten lokalen Mitternacht rot, wenn der Fälligkeitstag vorüber ist. | Der genaue Termin bleibt maßgeblich. |

Bei einer Aufgabe für den **15. Mai** ohne Uhrzeit verschiebt die aktivierte Option die rote Markierung auf **16. Mai, 00:00**. Sie ändert die Warnberechnung der Karte, nicht das gespeicherte Datum, Wiederholungsaktionen oder die unten beschriebenen Datumsfilter.

![Vollständiger Abschnitt Vorwarnzeiten im To-do-Karteneditor mit Tagesende-Option und Minutenwerten je Aufgabentyp](images/de/todo-due-options-b10.jpg)

Die getrennten orangefarbenen Vorwarnwerte gelten in **Minuten**. Die Startwerte sind **10** für stündliche, **120** für tägliche, **1.440** für monatliche Wiederholungen und **120** für Aufgaben ohne Wiederholungsintervall. Mit **0** schaltest du nur die orange Vorwarnung dieses Typs aus. Die rote Überfällig-Markierung bleibt aktiv. Bei eingeschalteter Tagesende-Option beginnt eine Vorwarnung von 120 Minuten bei Aufgaben ohne Uhrzeit zwei Stunden vor der nächsten Mitternacht.

Diese Einstellungen versenden keine Nachrichten und garantieren nicht, dass ein heutiger Termin weiß bleibt: Orange Vorwarnungen sind eine getrennte Wahl. Setze für diesen Aufgabentyp 0, wenn auch keine orange Vorwarnung gewünscht ist.

| Filter | Auswahl nach Datum |
| --- | --- |
| Alle | Mit oder ohne Termin. |
| Heute | Datum fällt auf heute. |
| Überfällig | Datum liegt vor heute. |
| Überfällig inkl. heute | Datum liegt vor morgen, einschließlich heutiger späterer Termine. |
| Zukünftig | Datum ab morgen. |
| Mit Fälligkeit | Beliebige Aufgabe mit Datum. |
| Ohne Fälligkeit | Aufgabe ohne Datum. |

**Heute** zeigt nicht nur Aufgaben, die in dieser Minute schon fällig sind. **Überfällig** ist ein Datumsfilter für frühere Tage. Eine heute Morgen fällig gewordene Aufgabe gehört weiterhin zu Heute.

Das Filterpopup kann seine Auswahl **für diese Liste in diesem Browser** merken. Es ändert die Backend-Liste für andere Benutzer nicht. Die Suche kann Aufgabenname, Beschreibung, Kategorie und Labelnamen berücksichtigen; Datumsfilter und Sichtbarkeit erledigter Einträge gelten zusätzlich.

**Erledigte Aufgaben löschen** fragt nach Bestätigung und entfernt erledigte Einträge der Liste einschließlich solcher außerhalb des aktuellen Suchergebnisses. Erledigte Aufgaben auszublenden ist nur eine Darstellungswahl. Verwende Wieder öffnen statt Löschen, wenn du eine Aufgabe wieder benötigst.

## 6. Wiederverwendbare To-do-Vorlagen anlegen

Öffne als Admin **Chips & Vorlagen → To-do-Vorlagen → Vorlage anlegen**. Eine Vorlage kann für **alle To-do-Listen** oder **eine bestimmte Aufgabenliste** gelten. Aktiviere bei Bedarf gemeinsame Vorlagen auf der Zielliste.

![Vollständige deutsche Rauchmelder-Vorlage mit Fälligkeit am Tag des Anklickens, Sechs-Monats-Intervall, Bereich und unteren Aktionen](images/de/backend-todo-template-b7.jpg)

*Die ungespeicherte Vorlage **Rauchmelder** erstellt **Rauchmelder prüfen**, fällig am Tag des Anklickens, ohne feste Uhrzeit. Ihr Wiederholungsintervall beträgt **sechs Monate**. **Vorher bearbeiten** öffnet vor dem Anlegen das Aufgabenformular. Der Hinweis unter dem Fälligkeitsfeld erklärt die Regel vollständig.*

| Vorlagenoption | Bedeutung |
| --- | --- |
| Chipname | Sichtbarer Name der Schnellaktion, etwa Müll am Montag. |
| Aufgabenname | Name der erzeugten Aufgabe, etwa Müll rausbringen. Er darf vom Chipnamen abweichen. |
| Symbol und Farbe | Darstellung der Vorlage. Standardfarbe entfernt eine eigene Backend-Farbvorgabe. |
| Beschreibung, Kategorie und Labels | Werte, die zur Aufgabe kopiert werden, soweit die Zielliste die Definitionen anbietet. |
| Fälligkeitsregel | Berechnet den anfänglichen Termin bei Verwendung der Vorlage. Siehe unten. |
| Wiederholungsintervall | Wird für spätere Terminaktionen der Aufgabe übernommen; getrennt von der anfänglichen Terminregel. |
| Beim Anklicken | **Direkt hinzufügen** erstellt die Aufgabe sofort; **Vorher bearbeiten** öffnet ihr Formular zur Prüfung. Neue Vorlagen beginnen mit Vorher bearbeiten. |
| Bereich | Alle To-do-Listen oder eine ausgewählte Aufgabenliste. Gemeinsame Vorlagen werden von Admins konfiguriert. |

### Regeln für die erste Fälligkeit

- **Keine Fälligkeit:** Kein Datum und keine Uhrzeit.
- **Am Tag des Anklickens:** Heute, optional zur eingestellten Uhrzeit.
- **Am folgenden Tag:** Morgen, optional zu dieser Uhrzeit.
- **Nach einem Abstand:** Gewählte Anzahl Stunden, Tage oder Monate nach Verwendung. Eine optionale Uhrzeit kann den Uhrzeitanteil ersetzen.
- **Nächster gewählter Wochentag:** Nächste Ausführung dieses Wochentags. Eine Montagsvorlage am Montag führt zum **folgenden Montag**, nicht zum heutigen Tag.

**Erste Fälligkeitsregel** und **Wiederholungsintervall** erfüllen unterschiedliche Aufgaben. Im gezeigten Rauchmelderbeispiel erzeugt die Vorlage eine Aufgabe für denselben Tag ohne feste Uhrzeit. Ihr Sechs-Monats-Intervall kann später für eine Terminaktion genutzt werden. Erledigen allein verschiebt den Termin nicht.

Jede Verwendung kann eine weitere Aufgabe erzeugen. Die Vorlage ist keine Verknüpfung zu einer einzigen wiederkehrenden Aufgabe. Prüfe vorhandene Aufgaben vor erneutem Hinzufügen.

### Vorhandene Aufgabe als Vorlage speichern

Nutze **Als Vorlage speichern** im Aufgabenformular oder Aktionsmenü. Prüfe eigenen Vorlagennamen, Aufgabennamen, Bereich und Klickverhalten. Die Zusammenfassung zeigt übernommene Beschreibung, Kategorie, Labels und Intervall.

Normale Benutzer speichern Vorlagen **nur für die aktuelle Liste**. Admins können zusätzlich den gemeinsamen Bereich für alle To-do-Listen wählen. Backend-Vorlageneditor und gemeinsame Einstellungen bleiben Admins vorbehalten; Backend-Screenshots dieser Seite zeigen die Adminansicht.

Der konkrete Aufgabentermin wird **nicht** als dauerhaftes Vorlagendatum übernommen. Konfiguriere bei Bedarf anschließend im Backend eine relative erste Fälligkeit. Eine geänderte Vorlage bearbeitet vorhandene Aufgaben nicht nachträglich.

Vorlagen erscheinen je nach Karte als Chips oder im Popup des Eingabefelds. Langes Drücken bietet die Markierung **Wichtig** für diese Liste an. Diese Markierung und die Vorlagenanzeige-/Filteroptionen ändern den Aufgabentermin nicht.

## 7. Teilen, PDF exportieren oder Skript aufrufen

| Funktion | Einrichtung |
| --- | --- |
| Teilen | Im Backend ein Benachrichtigungsziel aktivieren, der Liste für manuelles Senden zuordnen und den Teilen-Button der Karte einschalten. Prüfe die Zielauswahl vor dem Senden. |
| Automatische Listenbenachrichtigungen | Backend-Zuordnungen legen Ereignisse, Inhalt und Wartezeit fest. Warnfarben der Karte senden keine Benachrichtigungen. |
| PDF-Export | PDF-Button der Karte aktivieren. Enthalten sind Erledigungszustand, Beschreibung, Termine und Wiederholungen aus der gesamten Liste, nicht nur der aktuellen Bildschirmfilterung. |
| Skript-Anbindung | Ein optionales Skript dieser Liste und die gewünschten Ereignisse auswählen. Erledigen, Wiederöffnen und Terminänderung sind verschiedene Änderungen. Siehe [Skript-Anbindung](Script-Connection-DE). |

Auf schmalen Karten können Teilen und PDF im kompakten Kopfmenü erscheinen. Ein PDF ist ein Dokument, keine synchronisierte Aufgabenliste und keine Datenbanksicherung.

Eine vollständige **Listenbenachrichtigung** enthält nur offene Aufgaben, während das PDF erledigte Aufgaben mit ausgibt. [Benachrichtigungen](Notifications-DE) erklärt Zielformate, Ereignisse, Wartezeiten und Wiederholungsversuche.

Die Termin-/Intervallbuttons **Kopieren** und **Einfügen** im Aufgabeneditor sind ein weiterer browserlokaler Komfort. Sie übernehmen auch den Kategorienamen. Prüfe eingefügte Werte vor dem Speichern; das ist keine gemeinsame Vorlage und keine vollständige Aufgabenkopie.

## Beispiel: monatliche Wartungsaufgabe

1. Lege **Rauchmelder prüfen** in Aufgaben an.
2. Ergänze Beschreibung, Haushaltspflege und bei Bedarf Labels wie Sicherheit.
3. Setze **7. November 2026, 10:00** mit Wiederholung alle **1 Monat**.
4. Verwende nach der Prüfung **Nächste Fälligkeit setzen**, um den Zeitplan zu behalten, oder **Nächste Fälligkeit ab jetzt**, um das Intervall mit der Aktion neu zu starten.
5. Möchtest du die Aufgabe nur als erledigt ablegen, nutze **Als erledigt markieren**. Prüfe vor dem Löschen erledigter Aufgaben die Folgen.

**Weiter:** [Kategorien](Categories-DE) · [Labels](Labels-DE) · [Skript-Anbindung](Script-Connection-DE) · [Einkaufslisten](Shopping-Lists-DE).
