# Datensicherung und Wiederherstellung

[English](Backup-and-Restore) · **Deutsch**

[Startseite](Home-DE) · [Schnellstart](Quick-Start-DE) · [Inventar](Inventory-DE) · [Skript-Anbindung](Script-Connection-DE)

Unter **HA List Manager → Datensicherung → Sicherungen** in der Verwaltung sicherst du den Datenbankstand von HA List Manager. Die Sicherungsverwaltung benötigt einen Home-Assistant-Administrator.

Der getrennte Tab **Alte Karte importieren** [kopiert Einkauf, To-do oder Inventar in neue Listen](Data-Import-DE). Beim Inventar lässt sich optional die alte EAN-Produktdatenbank übernehmen. Eine Wiederherstellung ersetzt dagegen die gesamte Datenbank.

**Erstellen, Hochladen und Wiederherstellen sind getrennte Aktionen.** Eine Sicherung zu erstellen oder hochzuladen ersetzt keine aktiven Daten. Erst eine getrennt bestätigte Wiederherstellung ersetzt die gesamte lokale Datenbank.

Die Screenshots zeigen die deutsche Oberfläche mit neutralen Dokumentationsbeispielen. Wiederherstellungs- und Löschdialoge sind vor der Bestätigung abgebildet; sie lediglich zu öffnen ersetzt oder löscht keine Daten.

> **Vor dem Update auf 1.2.0b3**
>
> Wenn du später zur vorherigen Version zurückwechseln möchtest, erstelle vor der Installation der Beta eine Sicherung in HA List Manager. Die Beta aktualisiert die Datenbank auf Schemaversion 25. Bewahre die Sicherung von vor dem Update für die Rückkehr auf.

## 1. Die Übersicht verstehen

![Vollständige deutsche Datensicherungsseite mit Aktionen, gespeicherten Dateien, Sicherheitskopie und aufgeklappten Speicherorten](images/de/backup-overview.png)

| Aktion | Was passiert? |
| --- | --- |
| Sicherung erstellen | Erstellt einen konsistenten Datenbankstand und nimmt ihn in Gespeicherte Sicherungen auf. Er wird nicht automatisch heruntergeladen. |
| Sicherung hochladen | Öffnet die Dateiauswahl, prüft die gewählte Datenbank und speichert eine akzeptierte Datei dauerhaft im Archiv. Es findet keine Wiederherstellung statt. |
| Aktualisieren | Lädt die Archivübersicht neu. Löscht keine Dateien und stellt nichts wieder her. |
| Herunterladen | Lädt den gewählten gespeicherten Stand herunter, anstatt die aktuelle Datenbank neu zu sichern. |
| Wiederherstellen | Öffnet Zusammenfassung und Ersetzungsbestätigung der ausgewählten Sicherung. |
| Löschen | Öffnet eine Bestätigung zum dauerhaften Entfernen genau dieser archivierten Sicherung. |

Jeder Eintrag zeigt Name, Herkunft, Speicherzeitpunkt und Größe. Vergleiche **Zeitstempel und Namen**, bevor du eine Datei auswählst: Mehrere Sicherungen können denselben Anzeigenamen haben.

### Vier Arten archivierter Dateien

| Herkunft | Entstehung |
| --- | --- |
| Selbst erstellt | Du hast Sicherung erstellen in dieser Verwaltung verwendet. |
| Hochgeladen | Eine von dir ausgewählte vorhandene Datei hat die Prüfung bestanden. |
| Sicherheitskopie vor Wiederherstellung | HA List Manager hat unmittelbar vor dem Ersetzen den aktiven Stand gesichert. Die Anzeige hat einen bernsteinfarbenen Akzent. |
| Automatisch vor Datenübernahme | HA List Manager hat seine Datenbank unmittelbar vor dem Hinzufügen von Listen über Alte Karte importieren gesichert. |

Alle vier Arten lassen sich **herunterladen, wiederherstellen und löschen**. Sie bleiben nach einem Browser-Neuladen oder HA-Neustart in der Übersicht. Es gibt **keinen Ablauf nach zehn Minuten** und keine automatische Bereinigung dieser gespeicherten Dateien.

Eine **Sicherung vor Datenübernahme** bewahrt die HA-List-Manager-Datenbank von vor dem Import. Sie wiederherzustellen ersetzt die gesamte Datenbank und ist kein Rückgängig einer einzelnen importierten Liste. Ihr Archiveintrag bleibt bis zum bewussten Löschen erhalten.

![Vollständiger deutscher Sicherungseintrag vor einer Datenübernahme mit Herunterladen, Wiederherstellen und Löschen](images/de/import-backup.png)

Diese automatischen Kopien entstehen **vor einer Wiederherstellung oder Datenübernahme aus der alten Karte**, nicht nach einem regelmäßigen Zeitplan. Erstelle bei Bedarf selbst Sicherungen und nutze für geplante Systemsicherungen das Sicherungssystem von Home Assistant.

## 2. Inhalt einer Datenbanksicherung

Eine Sicherung enthält die zu diesem Zeitpunkt gespeicherten Integrationsdaten: Produkte, Listen und Einträge, Inventar, Gruppen, Kategorie-/Labelzuordnungen, Chips/Vorlagen, Einstellungen und gespeicherte Verläufe. Dazu gehören Skriptzuordnungen und Benachrichtigungs-/Anbietereinstellungen, die in dieser Datenbank liegen. Zentrale, separat von Home Assistant verwaltete Integrationsoptionen wie Tandoor-Zugangsdaten, Produktnamenvorgaben und Scanner-Standardziel benötigen dagegen eine HA-Konfigurationssicherung. Auch das [Entity-Archiv](Entity-History-DE) liegt in der Datenbanksicherung: Aufzeichnungseinstellungen, Originalmessungen, Korrekturen und Ausblendmarkierungen.

Gesichert werden auch Einstellungen des [Alexa-Eingangs](Alexa-DE), bereits verarbeitete Quelleintragskennungen und ausstehende Bereinigungen. Dazu gehören der gewählte Modus, aktive Verknüpfungen, ausstehender Abgleich, die letzten 20 Übernahmen und die Großschreibvorgabe für freie Namen jeder Liste. Aliasse und ausgehende Aufträge bleiben ebenfalls erhalten, einschließlich unklarer Sendeversuche und ihres Duplikatschutzes. Die Alexa-Cloudliste selbst liegt nicht in dieser Sicherung. Ein älterer Stand kann eine aktive Alexa-Verbindung und deren damaligen Verarbeitungsstand wiederherstellen. Nach der Sicherung übernommene, weiterhin bei Alexa vorhandene Einträge können dadurch erneut als neu gelten. Eine Datenbankwiederherstellung macht Änderungen an der Alexa-Cloudliste nicht rückgängig. Im gekoppelten Modus können wiederhergestellte lokale Erledigt-Statuswerte auch auf bestehende Alexa-Verknüpfungen wirken. Prüfe die wiederhergestellten Verbindungseinstellungen, bevor du weiterarbeitest.

Ein älterer Stand stellt auch dessen **Bestände, Erledigt-Status, Nachbestellsperren und protokollierte Übertragungen** wieder her. Spätere Einkäufe oder Buchungen werden nicht nachgespielt, um diesen alten Stand zu aktualisieren. Bearbeitete Entity-Messwerte und Sichtbarkeiten kehren ebenfalls zum Sicherungsstand zurück. Die Wiederherstellung ersetzt die gesamte Datenbank, statt einzelne Messungen selektiv zusammenzuführen.

Bewahre zusätzlich normale HA-Sicherungen auf: Die `.db`-Datei dieser Integration ist keine vollständige Sicherung der Home-Assistant-Installation. Eine gespeicherte Skriptzuordnung verweist beispielsweise auf ein HA-Skript; das Skript selbst gehört zur HA-Konfiguration.

**Sicherungsdateien können gespeicherte Zugangsdaten enthalten.** Schütze heruntergeladene Kopien und hänge keine echte Datenbank an ein öffentliches Issue oder eine Wiki-Seite an. Die Prüfung kontrolliert Struktur und Integrität, anonymisiert aber keine Inhalte.

Das [TV-Programm](TV-Guide-DE#datensicherung) speichert Quellen, Programmdaten und Favoriten im Konfigurationsspeicher von Home Assistant. Wähle eine Home-Assistant-Sicherung mit Konfiguration, wenn du diese Daten sichern möchtest.

Linklisteneinträge und deren Prüfeinstellungen sind in der Datenbank enthalten. Die Einstellungen der Linklisten-Seitenleiste, die Sichtbarkeit einzelner Listen dort und die Zertifikatsausnahmen speichert Home Assistant separat. Sie sind in einer Home-Assistant-Konfigurationssicherung enthalten. Siehe [Linklisten](Link-Lists-DE).

## 3. Sicherung erstellen und herunterladen

1. Öffne Datensicherung und klicke auf **Sicherung erstellen**.
2. Warte auf die Erfolgsmeldung bei den Aktionen und den neuen Eintrag unter **Gespeicherte Sicherungen**.
3. Prüfe den Zeitstempel und verwende **Herunterladen an genau diesem Eintrag**, wenn du eine Kopie auf Rechner oder Handy möchtest.
4. Prüfe, ob der Browser die Datei tatsächlich gespeichert hat. Ein Stand, der nur auf demselben HA-Datenträger liegt, ist bei einem Defekt dieses Datenträgers keine unabhängige Kopie.

Eine weitere Sicherung erzeugt einen weiteren Archivstand. Der Download eines älteren Eintrags lädt dessen alten Stand herunter, auch wenn sich die aktiven Listen inzwischen geändert haben.

### Downloadmeldung und Neuladen

Der Downloadstatus und **Download erneut speichern** erscheinen bei der Datei, deren Download du gestartet hast. Dieser Ersatzlink gehört zur aktuellen Browserseite und verschwindet beim Neuladen.

**Die gespeicherte Sicherung bleibt vorhanden.** Nutze nach einem Neuladen erneut Herunterladen an ihrem Eintrag. Ein verlorener Browser-Downloadlink ist etwas anderes als eine verlorene Archivdatei. Rückmeldungen zu Dateiaktionen stehen beim jeweiligen Eintrag; du musst sie nicht am Ende einer langen Seite suchen.

## 4. Vorhandene Datei hochladen

1. Klicke auf **Sicherung hochladen** und wähle eine HA-List-Manager-Datenbanksicherung von deinem Gerät.
2. Warte auf Upload und Prüfung.
3. Eine gültige Datei erscheint mit Herkunft **Hochgeladen** in Gespeicherte Sicherungen. Die aktuelle Datenbank bleibt unverändert.
4. Öffne bei Bedarf Wiederherstellen an diesem Eintrag, um die Zusammenfassung zu prüfen. Brich ab, wenn du die Datei nur im Archiv aufbewahren wolltest.

Akzeptiert werden **`.db`, `.sqlite` und `.sqlite3`** bis **512 MiB**. Eine passende Endung reicht nicht: Es muss eine gültige, unterstützte HA-List-Manager-Datenbank sein. Eine HA-`.tar`-Sicherung oder eine fremde SQLite-Datenbank wird hier nicht importiert.

Geprüft werden Datenbankintegrität, Struktur und Beziehungen. **1.2.0b3 verwendet Datenbankschema 25** und aktualisiert unterstützte ältere Sicherungen beim Wiederherstellen. Vorhandene Daten und Kennungen bleiben erhalten. Die Prüfung verändert die archivierte Datei nicht. Schemaversion, Release-Nummer und Dateiendung sind unterschiedliche Angaben.

Abgelehnte Uploads kommen nicht ins Archiv und ersetzen keine aktiven Daten. Ein erfolgreich aufgelisteter Upload bleibt nach Aktualisierung oder Neustart verfügbar. Du musst ihn nicht innerhalb einer bestimmten Zeit wiederherstellen.

## 5. Ausgewählten Stand wiederherstellen

Beende zuvor laufende Buchungen und andere Bearbeitungen. Die Wiederherstellung entlädt und lädt die Integration kurzzeitig neu. Lade weitere geöffnete Karten danach neu.

1. Identifiziere die gewünschte Sicherung anhand von Herkunft, Zeitstempel und Größe.
2. Klicke an diesem Eintrag auf **Wiederherstellen**.
3. Prüfe die Zusammenfassung mit Anzahl von Listen, Produkten, Inventareinträgen und Listeneinträgen sowie der Datenbankversion.
4. Lies den Ersetzungshinweis. Wiederhergestellt werden **alle lokalen Integrationsdaten**, nicht eine einzelne Liste oder ein Produkt. Die Daten werden nicht mit dem aktuellen Stand zusammengeführt.
5. Nur wenn das beabsichtigt ist, markiere die Bestätigungscheckbox und wähle **Jetzt wiederherstellen**. Andernfalls Abbrechen.
6. Warte auf den Abschluss. Verwende **Ansicht neu laden** und lade andere geöffnete Karten neu. Prüfe Listen, Bestände und Einstellungen, bevor du weiterarbeitest.

![Vollständige deutsche Wiederherstellungsbestätigung mit Zusammenfassung, nicht gesetzter Zustimmung und deaktiviertem Bestätigungsbutton](images/de/backup-restore.png)

*Die Checkbox ist absichtlich nicht markiert; Jetzt wiederherstellen ist daher deaktiviert. Den Dialog zu öffnen ersetzt noch keine Daten. Seine Anzahlen beschreiben die ausgewählte Sicherung und nicht die aktuelle Installation.*

Die gespeicherte Datei wird vor der Wiederherstellung erneut geprüft und bleibt danach im Archiv. Das Archiv ist von der aktiven Datenbank getrennt. Einen alten Stand wiederherzustellen setzt die Dateiübersicht nicht auf dessen altes Datum zurück.

### Was passiert mit dem ersetzten Stand?

Unmittelbar vor dem Ersetzen speichert HA List Manager zusätzlich eine **Sicherheitskopie vor Wiederherstellung**. Sie enthält den zu ersetzenden Stand mit eigenem Zeitstempel und eigenen Buttons für Herunterladen, Wiederherstellen und Löschen.

Beispiel:

- Um **09:00 Uhr** erstellst du Sicherung A.
- Im Laufe des Vormittags änderst du Bestände.
- Um **12:00 Uhr** stellst du A wieder her. Eine neue Sicherheitskopie B bewahrt den lokalen Stand unmittelbar vor dieser Wiederherstellung. Die aktive Datenbank kehrt zu A zurück.
- Wenn du anschließend B wiederherstellst, erstellt die Integration zuerst wieder eine Sicherheitskopie des dann ersetzten Stands und stellt danach B her.

So lässt sich zu einem vorherigen lokalen Stand zurückkehren. Es ist aber weder eine Zusammenführung noch ein Rückgängig pro Eintrag. Prüfe die Zeitstempel, bevor du Sicherheitskopien löschst.

Externe Dienste werden **nicht zurückgespult**. Eine lokale Wiederherstellung macht weder Nachrichten noch Skript-Nebenwirkungen rückgängig und setzt auch keine Bring!-Cloudliste zurück. Prüfe danach externe Verbindungen und ihren aktuellen entfernten Stand.

### Wenn eine Wiederherstellung einen Fehler meldet

Lies den Fehler, bevor du es erneut versuchst. Ein Prüffehler tritt vor dem Ersetzen auf. Scheitert das Ersetzen oder der Integrationsstart nach Erstellung einer Sicherheitskopie, versucht der Ablauf, den vorherigen Stand wiederherzustellen und die Integration erneut zu laden.

Ein Fehler bedeutet nicht, dass die Wiederherstellung gelungen ist. Lade die Ansicht neu und prüfe aktive Daten und verfügbare Sicherheitskopie. Scheitert auch die Wiederherstellung des vorherigen Stands, prüfe die HA-Protokolle und bewahre die Sicherungsdateien für die Untersuchung auf.

## 6. Archivierte Sicherung löschen

Nutze am vorgesehenen Eintrag den roten Button **Löschen** und prüfe die Bestätigung:

![Vollständige deutsche Löschbestätigung mit roter Löschen-Aktion und Abbrechen](images/de/backup-delete.png)

Die Bestätigung entfernt **genau diese archivierte Sicherung einschließlich ihrer Archivmetadaten** dauerhaft. Aktive Datenbank, andere Sicherungen und bereits auf deine Geräte heruntergeladene Kopien bleiben unverändert. Eine Sicherung vor Datenübernahme zu löschen entfernt keine importierten Listen oder Produkte. Abbrechen schließt den Dialog, ohne etwas zu löschen.

Sicherheitskopien sind weder versteckt noch ausgenommen: Lösche auch sie in dieser Übersicht, wenn du sie nicht mehr benötigst. Das Archiv entfernt alte Dateien nicht automatisch; prüfe gelegentlich seinen Speicherbedarf.

## 7. Speicherorte, Neustart und Entfernen

Klappe unten in Datensicherung **Speicherorte** auf, um die tatsächlichen Pfade deiner Installation zu sehen.

| Speicherort | Typischer Pfad unter Home Assistant OS |
| --- | --- |
| Aktive Datenbank | `/config/ha_list_manager.db` |
| Archivierte Sicherungen und ihre Metadaten | `/config/ha_list_manager_backups/` |

Andere Installationstypen können einen anderen Konfigurationspfad verwenden. Die Verwaltung zeigt den tatsächlichen Pfad an. Das Archivverzeichnis wird beim ersten Speichern einer Sicherung automatisch angelegt; du musst es nicht selbst erstellen.

Aktive Datenbank und Archiv überstehen normale HA-Neustarts. Das Entfernen der Integration löscht diese Dateien nicht automatisch; sie können im HA-Konfigurationsverzeichnis bleiben. Bewahre vor Entfernen oder größeren Installationsänderungen eine getrennte heruntergeladene Kopie auf.

Mit **Sicherung erstellen** erhältst du einen eigenständigen, konsistenten SQLite-Stand. Nur die aktive `.db` im laufenden Betrieb zu kopieren kann bestätigte Änderungen aus ihrer WAL-Begleitdatei auslassen. Für einen von dieser Verwaltung erzeugten Stand musst du keine `.db-wal`- oder `.db-shm`-Dateien zusammensuchen.

## 8. Verhältnis zu Home-Assistant-Sicherungen

Eine HA-Sicherung der Konfiguration enthält das Konfigurationsverzeichnis mit dieser Datenbank und ihrem Archiv. Achte darauf, dass die gewählte Sicherung **Home-Assistant-Einstellungen/Konfiguration** einschließt. Die Integration stellt einen Sicherungs-Hook bereit, der bei einer HA-Sicherung einen Datenbank-Checkpoint ausführt.

Unter **Einstellungen → System → Sicherungen** in Home Assistant richtest du Systemsicherungszeitpläne und Speicherziele ein. Die [offizielle HA-Sicherungsanleitung](https://www.home-assistant.io/common-tasks/general/backups/) beschreibt die Optionen deiner Installation.

| Sicherung | Wiederherstellen mit |
| --- | --- |
| HA-List-Manager-`.db` | Datensicherungsseite dieser Integration. |
| HA-Systemsicherung | Sicherungs-/Wiederherstellungsablauf von Home Assistant. |

Eine Sicherung auf dem HA-Rechner und eine heruntergeladene Kopie erfüllen verschiedene Zwecke. Bewahre im Rahmen deiner normalen Sicherungsroutine eine Kopie außerhalb dieses Rechners auf.

**Weiter:** [Inventar](Inventory-DE) · [To-do-Listen](To-do-Lists-DE) · [Einkaufslisten](Shopping-Lists-DE) · [Startseite](Home-DE).
