# Labels

[English](Labels) · **Deutsch**

[Startseite](Home-DE) · [Grundlagen](Concepts-DE) · [Kategorien](Categories-DE)

Labels beschreiben zusätzliche Eigenschaften. Ein Eintrag kann mehrere Labels tragen, etwa **Frühstück**, **Bio** und **Für Gäste**, und trotzdem in einer einzigen Kategorie bleiben.

| Kategorie | Labels | Ergebnis |
| --- | --- | --- |
| Getränke | Frühstück, Bio | Milch erscheint unter Getränke mit zwei Label-Markierungen. |
| Reinigung | Für Gäste | Reinigungsmittel bleiben in ihrem eigenen Abschnitt und teilen trotzdem ein Label mit anderen Vorbereitungen. |
| Haushaltsaufgaben | Wöchentlich | Eine To-do-Aufgabe verwendet Labels, ohne zum Produkt zu werden. |

## Ein Label anlegen

Öffne als **Administrator** den Bereich **Labels** in der Verwaltung und wähle **Label anlegen**. Normale angemeldete Benutzer können die in ihren Listenkarten angebotenen Labels zuweisen; gespeicherte Label-Definitionen verwalten Admins. Siehe [Berechtigungen](Backend-Settings-DE).

![Vollständiger Dialog zum Anlegen des Labels Frühstück mit Geltungsbereich, Symbol, Farbe und unteren Aktionen](images/de/create-label.png)

1. Gib einen Namen ein, zum Beispiel **Frühstück**.
2. Wähle den **Bereich**: Global, Listentyp oder eine bestimmte Liste. Wähle bei Bedarf den Typ beziehungsweise die Liste aus.
3. Lege optional Symbol und Farbe fest. **Standardfarbe verwenden** entfernt eine eigene Farbvorgabe.
4. Wähle **Speichern**.

Der Screenshot zeigt die deutsche Oberfläche mit dem neutralen Beispiel Frühstück.

## Geltungsbereich und Priorität

Labels folgen derselben Priorität wie gespeicherte Kategorien:

**Global → Listentyp → Diese Liste** — die Priorität steigt nach rechts.

Gleichnamige Definitionen werden in der Auswahl zusammengefasst. Existiert **Frühstück** global und speziell für Einkauf, verwendet Einkauf seine eigene Definition. Andere Listen können weiterhin die globale verwenden. Symbole und Farben helfen, die wirksamen Labels optisch zu unterscheiden.

Jede Liste bestimmt, ob globale und typbezogene Labels verfügbar sind. Die eigenen Labels einer bestimmten Liste bleiben dort verfügbar. Ein für Einkaufslisten angelegtes Label ist dadurch nicht automatisch in allen Inventar- oder To-do-Listen verfügbar.

## Labels zuweisen

Verwende die Label-Auswahl im jeweiligen Produkt- oder Eintragsdialog. Tippe zum Suchen oder öffne die Auswahl über den Button im Feld. Wähle die benötigten Labels und speichere den Dialog.

Der **Geltungsbereich** beschreibt, wo ein Label verfügbar ist. Die **Zuordnung** beschreibt, welches Produkt oder welcher Eintrag es trägt. Ein globales Label anzulegen weist es nicht automatisch jedem Produkt oder Listeneintrag zu.

Produktlabels gehören zum wiederverwendbaren Produktdatensatz. Das Inventar zeigt diese Produktlabels, gefiltert auf die in der jeweiligen Inventarliste verfügbaren Definitionen. Ein Bestandsdatensatz hat keinen eigenen unabhängigen Label-Satz. Ändere Produktlabels über die Produktdatenbearbeitung und beachte dabei, dass das Produkt gemeinsam genutzt wird.

Einkaufs- und To-do-Einträge haben eigene Label-Zuordnungen. Produktlabels können beim Anlegen eines verknüpften Einkaufsartikels als Vorgabe dienen. Das Bearbeiten der Labels dieses Einkaufsartikels ändert aber nicht das gemeinsame Produkt. Umgekehrt solltest du nicht davon ausgehen, dass eine spätere Änderung der Produktlabels rückwirkend alle vorhandenen Einkaufsartikel umschreibt.

## Kategorien und Labels sind verschieden

- Eine **Kategorie** bestimmt den Hauptabschnitt: Wo soll dieser Eintrag erscheinen?
- **Labels** ergänzen Eigenschaften: Was sollte ich noch über diesen Eintrag wissen?
- Ein neu eingegebener Kategoriename kann eine **dynamische Kategorie** bilden. Labels werden aus gespeicherten Definitionen ausgewählt; das Tippen in der Label-Suche erzeugt allein kein dynamisches Label.

Für Einkaufsartikel gibt es zusätzlich die separate Option **Nur kaufen, wenn im Angebot**. Du musst kein Label anlegen, um diese Kaufbedingung zu verwenden.

Das Löschen einer Label-Definition entfernt ihre Zuordnungen. Es löscht weder die Produkte noch die Einträge, die dieses Label getragen haben. Einen Geltungsbereich bei einer Liste zu deaktivieren ist ein anderer Vorgang mit eigener Vorschau der betroffenen Zuordnungen.

**Weiter:** [Durchgängiges Beispiel](Categories-and-Labels-Example-DE) · [Produkte](Products-DE).
