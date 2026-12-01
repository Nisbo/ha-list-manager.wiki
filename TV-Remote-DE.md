# TV-Fernbedienung

[English](TV-Remote) · **Deutsch**

**Ab HA List Manager 1.1.0b9.**

Mit der TV-Fernbedienung schaltest du direkt im Home-Assistant-Dashboard um. Sie nutzt dieselben TV-Ziele, Sender und Zuordnungen wie das [TV-Programm](TV-Guide-DE).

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

## Darstellung und letzter Umschaltbefehl

- Titel, Symbol, Symbolfarbe, Anzeige des Zielnamens und Schriftgröße der Sendernamen sind im Karteneditor einstellbar. Standardmäßig erscheinen Logo und Name. Du kannst auch nur das Logo oder nur den Namen zeigen. Ein heller Logohintergrund hilft bei dunklen Logos.
- Wenn die Karte einklappbar ist, schaltest du die Ansicht mit einem Klick auf den Titel um. Der Browser merkt sich den Zustand.
- **Zuletzt gesendeten Senderbefehl markieren** zeigt auf allen Geräten, welche Sendertaste zuletzt für dieses TV-Ziel betätigt wurde. Home Assistant speichert den letzten aus der Fernbedienung gesendeten Befehl auch bei ausgeschalteter Markierung. Die Karte liest den tatsächlich laufenden Sender am Gerät nicht aus.
- **Wiedergabebild als Kartenhintergrund** ist standardmäßig aus. Falls der Media Player ein Bild bereitstellt, kann die Karte es als dezenten Hintergrund anzeigen.
