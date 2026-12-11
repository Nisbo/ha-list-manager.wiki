# TV-Fernbedienung

[English](TV-Remote) · **Deutsch**

**Ab HA List Manager 1.1.0.**

Mit der TV-Fernbedienung schaltest du direkt im Home-Assistant-Dashboard um. Sie nutzt dieselben TV-Ziele, Sender und Zuordnungen wie das [TV-Programm](TV-Guide-DE).

![TV-Fernbedienung mit Senderlogos, Ein-Taste und Zusatztasten](images/en/tv-remote-overview.png)

## Karte einrichten

1. Wähle im Backend unter **TV-Programm → Quellen** die gewünschten Sender. Lege unter **Senderzuordnungen** eine Liste mit den Werten für deine App oder dein Gerät an.
2. Erstelle unter **TV-Ziele** ein Ziel für einen Media Player oder ein Skript und verknüpfe die Liste. Nutze bei Bedarf **Testen** in der Zuordnungstabelle. [TV-Ziele und Senderzuordnungen einrichten](TV-Guide-DE#tv-ziele-einrichten)
3. Füge im Dashboard die Karte **TV-Fernbedienung** hinzu. Du kannst sie in einem normalen Dashboard-Abschnitt oder in einer Panelansicht verwenden.
4. Wähle im Karteneditor ein **Festes Ziel** für eine Fernbedienung pro Gerät oder ein **Vorausgewähltes Ziel**, wenn du auf der Karte zwischen Geräten wechseln möchtest.

Die Fernbedienung zeigt die ausgewählten Sender, für die das aktuelle Ziel einen Zuordnungswert hat. Die Reihenfolge übernimmst du aus **TV-Programm → Senderreihenfolge**. Ein Tipp auf die Sendertaste sendet den Umschaltbefehl.

## Ein/Aus und Zusatzbuttons

Öffne im Backend das gewünschte **TV-Ziel**.

- Für **Ein/Aus** kannst du eine steuerbare Entität wählen, zum Beispiel einen Schalter, einen Media Player oder einen Ein/Aus-Helfer. Alternativ wählst du zwei Skripte, eines zum Einschalten und eines zum Ausschalten. Die optionale Status-Entität gibt der Karte Rückmeldung, welche Taste angezeigt werden soll. Bei unbekanntem Status zeigt sie **Ein** und **Aus**.
- Über **Zusatzbuttons** kannst du Licht, Schalter oder Lüfter umschalten, ein Skript starten oder eine Abdeckung wie eine Leinwand öffnen, schließen oder stoppen. Der Dialog bietet einen Symbolpicker. Mit einem Symbol kannst du den Namen weglassen. Änderungen an Zusatzbuttons speichern sofort. Beim Entfernen fragt Home Assistant nach.
- Im Karteneditor kannst du die Ein/Aus-Tasten in der Titelzeile oder oben links im Karteninhalt anzeigen. Zusatzbuttons stehen wahlweise links oder rechts und über oder unter den Sendern. Oberhalb der Sender teilen sie sich bei Bedarf eine Zeile mit den Ein/Aus-Tasten.

## Einschalten beim Umschalten

Du kannst unter **TV-Programm → TV-Ziele → Ziel bearbeiten → Ein/Aus** für jedes Ziel festlegen, wie TV-Fernbedienung und TV-Programm reagieren, wenn du einen Sender öffnen möchtest und das Ziel ausgeschaltet ist.

- **Ohne Vorprüfung** (Standard) sendet den Befehl direkt.
- **Vor dem Einschalten fragen** zeigt den ausgeschalteten Zustand an. Mit **Einschalten und fortfahren** startest du das Gerät und anschließend die gewünschte Aktion.
- **Automatisch einschalten** startet das Gerät bei Bedarf und führt die gewünschte Aktion nach der Wartezeit aus.

Die Vorprüfung braucht eine zuverlässige Entität, die den Zustand des Geräts meldet. Bei **Entität** wird die gesteuerte Entität verwendet, sofern du keine separate **Status-Entität** auswählst. Bei **Zwei Skripte** musst du für die Vorprüfung eine separate **Status-Entität** wählen. Die Einschaltlogik greift bei `off` oder `standby`. Ist der Status unbekannt, wird der Befehl wie gewohnt versucht, sofern das Ziel erreichbar ist.

Die **Startwartezeit in Sekunden** beträgt standardmäßig 5 Sekunden und lässt sich pro Ziel auf 0 bis 300 Sekunden einstellen. Wähle eine längere Zeit, wenn dein Fernseher oder Receiver erst später bereit ist.

Der Countdown läuft in Home Assistant. Sobald du das Einschalten bestätigt hast oder der automatische Start begonnen hat, läuft der Auftrag weiter, wenn du dein Handy sperrst oder die Karte verlässt. **Abbrechen** stoppt die ausstehende Aktion. Ein bereits eingeschaltetes Gerät bleibt an. Wenn du für dasselbe Ziel einen anderen Sender wählst, ersetzt er den ausstehenden Auftrag. Die Wartezeit läuft dabei weiter. **Aus** auf der TV-Fernbedienung bricht einen wartenden Auftrag für dasselbe Ziel ebenfalls ab.

## Darstellung und letzter Umschaltbefehl

- Titel, Symbol, Symbolfarbe, Anzeige des Zielnamens und Schriftgröße der Sendernamen sind im Karteneditor einstellbar. Standardmäßig erscheinen Logo und Name. Du kannst auch nur das Logo oder nur den Namen zeigen. Ein heller Logohintergrund hilft bei dunklen Logos.
- Wenn die Karte einklappbar ist, schaltest du die Ansicht mit einem Klick auf den Titel um. Der Browser merkt sich den Zustand.
- **Zuletzt gesendeten Senderbefehl markieren** zeigt den zuletzt an dieses TV-Ziel gesendeten Senderbefehl auf allen Geräten. Dazu zählen auch Senderbefehle über **Live öffnen** im TV-Programm für dasselbe konfigurierte Ziel. Home Assistant speichert sie auch bei ausgeblendeter Markierung. Ein reiner App-Start lässt die Markierung unverändert. Sie zeigt den gesendeten Befehl unabhängig davon, welcher Sender am Gerät läuft. Du kannst die Zeile für denselben zuletzt gewählten Sender auch im TV-Programm einrahmen, wenn die Karte fest mit diesem TV-Ziel verbunden ist. [Zuletzt gewählten Sender im TV-Programm markieren](TV-Guide-DE#zuletzt-gewählten-sender-markieren)
- **Wiedergabebild als Kartenhintergrund** ist standardmäßig aus. Falls der Media Player ein Bild bereitstellt, kann die Karte es als dezenten Hintergrund anzeigen.
