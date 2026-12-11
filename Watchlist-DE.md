# Watchlist

[English](Watchlist) · **Deutsch**

Die Watchlist kommt mit **HA List Manager 1.1.0**. Die Dashboard-Karte verwaltet Filme, Filmreihen und Serien. TMDB liefert Titel, Besetzung und Sendetermine. Die Streaming-Angebote stammen von JustWatch über TMDB.

## Einrichtung

1. Öffne als Administrator **HA List Manager → Watchlist → Einstellungen**.
2. Hinterlege einen [TMDB-Zugriffstoken mit Leserechten](https://www.themoviedb.org/settings/api) und speichere. Für die Suche genügt der Lesezugriff.
3. Lass das Streaming-Land aus Home Assistant übernehmen oder wähle es im selben Reiter ausdrücklich aus. Das Land bestimmt den Anbieterkatalog.
4. Öffne im Dashboard den Karteneditor und füge **HA List Manager · Watchlist** hinzu. Im Karteneditor kannst du Titel, Icon, Farbe und das Verhalten beim Aufklappen und im Vollbild einstellen. Im Panel und im Vollbild lässt sich die Titelzeile ausblenden.

## Titel finden und weiterschauen

![Watchlist-Übersicht mit Serien, Filmen, Favoriten, Suche und Fortschritt auf den Postern](images/de/watchlist-overview.png)

- Im Suchfeld findest du bereits gespeicherte Titel. **Online suchen** sucht bei TMDB. Öffne eine Vorschau und wähle **Zur Watchlist hinzufügen**.
- Mit dem Stern auf dem Poster setzt du einen persönlichen Favoriten. Im Filtermenü kannst du nach Genre, Label und Verfügbarkeit filtern oder nach **Zuletzt hinzugefügt** sortieren. Labels für die Watchlist verwaltet der Admin unter **Labels → Watchlist**.
- Markiere Filme, Folgen, Staffeln oder ganze Serien als gesehen. Bei Staffel- und Serienaktionen fragt die Karte zur Sicherheit nach. Der Admin legt fest, ob der Fortschritt gemeinsam oder persönlich geführt wird und ob pro Titel eine Abweichung möglich ist.
- **Weiterschauen** öffnet die Episodenliste bei der nächsten Folge anhand deiner Gesehen-Markierungen.
- Im Drei-Punkte-Menü einer Serie, Staffel oder Folge kannst du **Zu Weiterschauen hinzufügen** wählen. Beim Wechsel von einer anderen Stelle fragt die Karte nach. Das **X** auf der Weiterschauen-Karte entfernt den Eintrag nach Bestätigung und lässt deine Gesehen-Markierungen bestehen.
- Bietet TMDB eine andere **Folgenreihenfolge** an, findest du sie im Serienmenü. Die vorhandenen Gesehen-Markierungen bleiben beim Wechsel erhalten.

**Neue Folgen** erscheint im Reiter **Serien** bei leerem Suchfeld und ohne aktive Filter. Berücksichtigt werden laufende Serien, bei denen du im aktuellen Fortschrittsmodus schon mindestens eine Folge gesehen hast. Die Zeile zeigt die nächste angekündigte ungesehene Folge und gegebenenfalls die zuletzt ausgestrahlte ungesehene Folge, wenn die Originalausstrahlung höchstens sieben Tage zurückliegt. Ein Klick führt zur Folge in ihrer Staffel. Das Datum stammt von TMDB und beschreibt die Originalausstrahlung.

## Besetzung und Streaming

![Seriendetails mit Beschreibung, Streaming-Angeboten, Staffelübersicht und Besetzung](images/de/watchlist-details.png)

Die Übersicht zeigt bis zu zwölf Personen. **Alle anzeigen** lädt die vollständige von TMDB gemeldete Besetzung und speichert sie bei Titeln auf der Watchlist lokal. Ein Klick auf eine Person öffnet ihre Filmografie mit Filmen und Serien, auch außerhalb deiner Watchlist. Bei Serien kannst du die hinterlegten Auftritte öffnen. Die Angaben hängen davon ab, welche Rollen TMDB auf Serien- und Folgenebene erfasst hat.

Unter **Meine Abos** wählst du deine Anbieter aus. Deine Auswahl steht in der Liste oben. Direktabos und Zusatzkanäle, etwa Paramount+ als Amazon Channel, sind eigene Einträge. Kostenlose Angebote sind in **Wo ansehen?** ohne Abo-Auswahl sichtbar. Beim Filtern in der Übersicht kannst du **Kostenlos** und **Kostenlos mit Werbung** getrennt wählen.

Unter **Wo ansehen?** stehen deine passenden Abos zuerst. Der Admin kann **Abos im Haushalt anzeigen** einschalten. Dann erscheinen passende Abos anderer Nutzer in einer eigenen Gruppe ohne Benutzernamen. Die Option ist standardmäßig aus. Zusätzliche Angebote zum Abonnieren, Leihen oder Kaufen findest du unter **Weitere Anbieter**. Die Übersicht zeigt Angebote für den Titel im gewählten Land. Für die Verfügbarkeit einzelner Folgen öffne über die Anbieterdetails das jeweilige Angebot.

## Aktualisierungen

In **HA List Manager → Watchlist → Aktualisierungen** stellt der Admin Startzeit und Intervalle ein. Standardmäßig prüft Home Assistant laufende Serien täglich, beendete Serien und Filme alle sieben Tage. Der geplante Lauf startet um 03:00 Uhr in der Home-Assistant-Zeitzone und verarbeitet fällige Titel nacheinander. **Jetzt aktualisieren** prüft alle gespeicherten Titel und zeigt den Fortschritt. Das **Aktualisierungsprotokoll** führt Änderungen und Fehler auf. In den Seriendetails steht der letzte Stand der Titeldaten. Streaming-Angebote lassen sich direkt im Bereich **Wo ansehen?** neu abfragen.

## Auf dem TV öffnen

1. Hinterlege im Adminbereich unter **Watchlist → Einstellungen → Auf dem TV öffnen** ein Home-Assistant-Skript und trage die TV-Ziele ein, beispielsweise `Wohnzimmer` und `Schlafzimmer`, eins pro Zeile.
2. Unter **Lokale Quellen** kannst du auf dieselbe Weise etwa `Kodi`, `Emby` oder `Blu-ray` eintragen.
3. Öffne das Drei-Punkte-Menü eines Films, einer Serie oder einer Folge und wähle **Auf dem TV öffnen**, wenn die Aktion für den Titel verfügbar ist. Wähle Ziel und Anbieter oder lokale Quelle und starte das Skript.

Ein **Festes TV-Ziel** im Karteneditor wird bei jedem Öffnen vorausgewählt und kann im Dialog geändert werden. Ohne festes Ziel schlägt die Karte das zuletzt verwendete verfügbare Ziel dieses Browsers vor. Das Skript erhält unter anderem den Titel, die TMDB-ID, das Ziel und, sofern vorhanden, Staffel, Folge, IMDb-ID und Angaben zur Quelle. Das Skript entscheidet, ob es eine App öffnet, eine Wiedergabe startet oder zum Beispiel eine Ansage macht und das Licht dimmt.

### Demo-Skript im Home-Assistant-Editor anlegen

1. Öffne **Einstellungen → Automatisierungen & Szenen → Skripte → Skript erstellen → Neues Skript erstellen**.
2. Öffne oben rechts das Drei-Punkte-Menü und wähle **In YAML bearbeiten**. Ersetze den Inhalt durch das [kopierfertige Demo-Skript](https://raw.githubusercontent.com/wiki/Nisbo/ha-list-manager/examples/watchlist-tv-notification.yaml). Der Block beginnt mit `alias:`.
3. Speichere das Skript und wähle **HA List Manager · Watchlist TV Demo** in den Watchlist-Einstellungen aus.

Die Demo zeigt die empfangenen Werte in einer persistenten Home-Assistant-Benachrichtigung. Home Assistant übernimmt das Skript beim Speichern. Das [Demo-Skript fürs TV-Programm](TV-Guide-DE#mit-live-öffnen-ein-skript-starten) verwendet Sender- und Sendungsdaten.
