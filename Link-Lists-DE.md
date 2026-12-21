# Linklisten

[English](Link-Lists) · **Deutsch**

[Startseite](Home-DE) · [Schnellstart](Quick-Start-DE) · [Backend-Einstellungen](Backend-Settings-DE) · [Kategorien](Categories-DE) · [Labels](Labels-DE)

Verfügbar in **HA List Manager 1.2.0b3**. In Linklisten sammelst du Webseiten und Home-Assistant-Ziele. Du kannst sie kategorisieren, mit Labels versehen und in unterschiedlichen Ansichten anzeigen.

## Liste anlegen und anzeigen

1. Öffne als Administrator **HA List Manager → Listen → Linklisten** und wähle **Liste anlegen**.
2. Gib einen Namen ein, wähle bei Bedarf ein Icon und prüfe die Einstellungen für Kategorien, Labels, Seitenleiste und Erreichbarkeitsprüfung.
3. Füge Links im Tab **Einträge** hinzu oder füge im Dashboard die **HA List Manager · Link Lists**-Karte hinzu und wähle die Liste nach ihrem Namen. Beide Ansichten verwenden dieselben Einträge.

Unter **Listen** gibt es für jede Listenart einen eigenen Tab. Die Einstellungen für die Seitenleiste und die Zertifikatsausnahmen findest du im Tab **Linklisten**.

### Linklisten aus der Home-Assistant-Seitenleiste öffnen

Öffne **Listen → Linklisten → Linklisten in der Seitenleiste** und aktiviere **In der Seitenleiste anzeigen**. Als Startansicht kannst du die Übersicht oder eine bestimmte Liste wählen. Ist nur eine Liste verfügbar, öffnet sie sich direkt. Bei mehreren Listen kannst du über die Listenauswahl oder **Alle Linklisten** wechseln.

Jede Liste hat die Option **In Linkliste anzeigen**, die standardmäßig eingeschaltet ist. Schalte sie aus, um die Liste aus der Seitenleisten-Ansicht und der Startlisten-Auswahl zu entfernen. Die Liste ist weiterhin in der Verwaltung und in Dashboard-Karten verfügbar. Ist die gewählte Startliste nicht mehr verfügbar, zeigt die Seitenleiste die verfügbaren Listen.

## Ziel auswählen

| Zieltyp | Was beim Öffnen passiert |
| --- | --- |
| **Webadresse** | Öffnet eine HTTP- oder HTTPS-Adresse in einem neuen Tab. Bei leerem Titelfeld versucht die Karte, den Seitentitel zu lesen. Falls das fehlschlägt, verwendet sie die Adresse. |
| **Suchlink** | Fragt nach einem Suchbegriff und öffnet die Ergebnisse in einem neuen Tab. |
| **Dashboard** | Öffnet ein Dashboard oder eine bestimmte Ansicht im selben Tab. |
| **HA-Bereich oder Verwaltung** | Öffnet eine verfügbare Home-Assistant-Seite im selben Tab. Beispiele sind einzelne Tabs unter **Werkzeuge** und **Dashboards · Ressourcen öffnen**. |
| **Gerät** | Öffnet die Geräteseite. |
| **Automation oder Skript** | Wähle **Ausführen** oder **Anzeigen**. Neue Links stehen auf **Ausführen** und zeigen ▶. Bei Automationen entspricht das „Jetzt ausführen“ in HA und überspringt die Bedingungen. |
| **Entität** | Öffnet den Detaildialog der Entität in Home Assistant. |

Für eine bestimmte Unterseite wähle **HA-Bereich oder Verwaltung → Eigener HA-Pfad (Deep Link)**. Verwende etwa `/config/tools/template` oder füge eine vollständige URL derselben Home-Assistant-Adresse ein, die du gerade benutzt. URL-Parameter und Sprungmarken bleiben erhalten. Die Karte prüft die Verfügbarkeit des Zielbereichs für das angemeldete Konto. Beim Öffnen gelten die Berechtigungen von Home Assistant. Das Ausführen von Automationen und Skripten über die Linkkarte ist Administratoren vorbehalten.

### Suchlink anlegen

Suche auf der Webseite nach einem Beispielwort und kopiere die Adresse der Ergebnisseite, zum Beispiel `https://www.google.com/search?q=beispiel`. Wähle **Suchlink**, füge die Adresse in **Beispiel-URL** ein, markiere `beispiel` in der Adresse und wähle **Als Suchfeld verwenden**. In der Vorschau siehst du die Stelle für den Suchbegriff. Optional kannst du einen Suchvorschlag pro Zeile eintragen. Die Vorschläge erscheinen beim Öffnen unter dem Suchfeld als Dropdown.

## Einträge verwenden

- Lege einen Titel, eine optionale Notiz, Icon und Iconfarbe, eine Kategorie und passende Labels fest. Bei leerem Titel kann der Seitentitel übernommen werden.
- Öffne die Aktionen über die drei Punkte oder per Langklick. Bei Webadressen und internen Links steht die vollständige Adresse direkt unter dem Menütitel. Dort kannst du **URL kopieren** oder **QR-Code anzeigen** wählen. In der Karte öffnen der Name und die Adresse dasselbe Ziel. Lange Adressen bleiben einzeilig, die vollständige Adresse erscheint beim Darüberfahren.
- Hefte Links oben in ihrer Gruppe an. **In neuen Eintrag kopieren** übernimmt im Bearbeitungsdialog die Felder inklusive Kategorie und Labels. Erst beim Speichern entsteht der neue Link. Bei einem bereits vorhandenen Ziel in derselben Liste erscheint ein Hinweis. Mit **Trotzdem speichern** kannst du das Duplikat bestätigen.
- Füge eine Webadresse ins Suchfeld der Karte ein und wähle **Link hinzufügen** oder drücke Enter, um sie ins Formular zu übernehmen. **Zwischenablage-Icon anzeigen** ergänzt einen optionalen Schnellzugriff. Je nach Browser musst du **Einfügen** im Browsermenü bestätigen.

## Darstellung, Sortierung und Filter

Wähle im Karteneditor **Liste**, **Kacheln** oder **Automatisch**. Automatisch zeigt schmale Karten als Liste und breite als Kacheln. Im Editor kannst du außerdem Titel und Icon, Zieladresse, Notizen, Website-Icons, das Symbol für einen neuen Tab, Vollbild und das Scrollen innerhalb der Karte mit maximaler Höhe einstellen.

Über den Filterbutton kannst du nach Labels filtern und Sortierung oder Sortierrichtung ändern. **Nach Domain / IP** sortiert Domains alphabetisch und IPv4- und IPv6-Adressen numerisch. Schema, Port und Pfad zählen dabei nicht. Im manuellen Modus verschiebst du Links am Griff. Die Griffe und das Drei-Punkte-Menü lassen sich im Filtermenü ausblenden. Der Langklick bleibt verfügbar. In der Buttonleiste kannst du nach Labels gruppieren und alle Gruppen ein- oder ausklappen.

## Erreichbarkeit prüfen

Administratoren können eine manuelle HTTP-Prüfung über den Statuspunkt, im Linkmenü oder im Bearbeitungsdialog starten. **Alle Links prüfen** fragt nach, bevor die Prüfung aller freigegebenen Einträge startet. Geprüft wird aus Sicht von Home Assistant.

| Listeneinstellung | Wirkung |
| --- | --- |
| **Standardmäßig prüfen** | Links mit **Standard der Liste (Ja)** können geprüft werden. Über **Nein** lässt sich ein einzelner Link ausnehmen. |
| **Standardmäßig nicht prüfen** | Links mit **Standard der Liste (Nein)** werden übersprungen. Einzelne Links können über **Ja** zur Prüfung freigegeben werden. |
| **Erreichbarkeitstest deaktiviert** | Blendet Prüfaktionen und Statuspunkte aus und blockiert die Prüfung der ganzen Liste, auch bei einzelnen Links mit **Ja**. Sobald die Prüfung wieder aktiviert ist, gelten die gespeicherten Ausnahmen wieder. |

Der Statuspunkt zeigt an, ob ein Link erreichbar war, ob die Prüfung fehlgeschlagen ist, noch aussteht oder das Ergebnis veraltet ist. Ergebnis und Uhrzeit stehen im Tooltip. Ein Ergebnis gilt in der Karte standardmäßig **5 Minuten**. Mit **Prüfergebnis gültig für (Minuten)** auf **0** bleibt das letzte Ergebnis sichtbar.

### Zertifikatswarnung prüfen

Bei einer Zertifikatswarnung für eine HTTPS-Adresse wähle **Zertifikat prüfen**. Vergleiche den Fingerabdruck und die Details vor der Bestätigung mit einer vertrauenswürdigen Quelle, etwa der Geräteverwaltung oder einem Zertifikatsexport. Die Ausnahme gilt für dieses Zertifikat am gleichen Host und Port in allen Linklisten. Entfernen kannst du sie unter **Listen → Linklisten → Zertifikatsausnahmen**. Beim Öffnen des Links prüft der Browser das Zertifikat weiterhin selbst.

[Zurück zur Startseite](Home-DE)
