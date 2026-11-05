# Kategorien und Labels: Durchgängiges Beispiel

[English](Categories-and-Labels-Example) · **Deutsch**

[Startseite](Home-DE) · [Grundlagen](Concepts-DE) · [Kategorien](Categories-DE) · [Labels](Labels-DE)

Dieses Beispiel verwendet die Einkaufsliste **Einkauf**, das Inventar **Vorrat** und das Produkt **Milch**. Die Namen dienen der Veranschaulichung; du kannst deine eigenen Listen und Produkte verwenden. Die Einrichtung gemeinsamer Definitionen übernimmt ein Administrator. Die anschließende Bedienung der drei Listenkarten ist auch für normale angemeldete Benutzer möglich.

## 1. Gemeinsame Organisation anlegen

Lege eine globale Kategorie **Getränke** und die globalen Labels **Frühstück** und **Bio** an. Aktiviere globale Kategorien und Labels in Einkauf und Vorrat.

Speichere Milch als Produkt mit Packungsmenge **1 l**, einer globalen Kategoriezuordnung **Getränke** und den Labels **Frühstück** und **Bio**. Eine EAN ist optional.

## 2. Bestand und Einkauf getrennt erfassen

Ordne Milch dem Inventar Vorrat zu: Bestand **3**, Mindestbestand **2** und **Produktvorgabe verwenden** bei der Kategorie. Sie erscheint unter Getränke.

Füge **2 × Milch** zur Einkaufsliste Einkauf hinzu. Die Einkaufsmenge ist **2**, während der Bestand in Vorrat weiterhin **3** beträgt. Das Erledigen des Einkaufsartikels bucht keinen Bestand im Inventar.

```mermaid
flowchart TD
    P[Produkt: Milch / Packungsmenge 1 l]
    P -->|Vorrat zuordnen| I[Inventar: Bestand 3 / Mindestbestand 2]
    P -->|Zu Einkauf hinzufügen| S[Einkaufsartikel: Anzahl 2]
    C[Gespeicherte Kategorie: Getränke] -->|Produktvorgabe| P
    L[Gespeicherte Labels: Frühstück und Bio] -->|Produkt zuweisen| P
    I -->|Optional konfigurierte Nachbestellung| S
    F[Freier Artikel: Holzkohle] -->|Wochenendgrillen eingeben| D[Dynamische Kategorie in Einkauf]
    D -->|In der Kategorienverwaltung dauerhaft speichern| R[Wiederverwendbare gespeicherte Kategorie]
    R -->|Kann jetzt ausgewählt werden| PD[Produktkategorie als Vorgabe]
```

Die Pfeile beschreiben mögliche Abläufe. Nachbestellungen müssen getrennt konfiguriert werden; dieses Beispiel schaltet sie nicht automatisch ein. Ein Einkaufsartikel kann außerdem ein freier Text bleiben, ohne Produktdatensatz.

## 3. Denselben Eintrag unter zwei Labels anzeigen

Diese Ansicht ist ab **1.0.0b4** verfügbar. Öffne im Karteneditor von Einkauf **Allgemein → Umschaltbare Label-Gruppierung** und wähle **Aktiviert – zunächst Kategorien**. Der Standard **Deaktiviert** behält die bisherige Kartendarstellung bei.

In der Kategorieansicht erscheint **2 × Milch** einmal unter **Getränke**, mit den Markierungen **Frühstück** und **Bio**.

![Vollständige Einkaufskarte in der Kategorieansicht: Milch steht unter Getränke und trägt Frühstück und Bio](images/de/label-grouping-categories.png)

Wechsle über den Kategorie-/Label-Button in der Optionsleiste zu **Nach Labels gruppieren**. Milch erscheint jetzt unter **Frühstück** und **Bio**, mit derselben Anzahl **2** in beiden Abschnitten. Es bleibt ein Einkaufsartikel mit der Kategorie Getränke.

![Dieselbe vollständige Einkaufskarte in der Labelansicht: Der eine Milch-Eintrag erscheint unter Frühstück und Bio](images/de/label-grouping-labels.png)

Probiere diese Aktionen aus:

1. Drücke bei Milch in einem der beiden Label-Abschnitte auf **+**. **Beide Ansichten wechseln von 2 auf 3**. Die gewünschte Einkaufsmenge ist 3, nicht 6. Der getrennte Bestand in Vorrat bleibt bei 3.
2. Schalte zurück auf Kategorien. Unter Getränke steht weiterhin nur ein Milch-Eintrag, jetzt mit Anzahl 3.
3. Kehre zu den Labels zurück und entferne **Bio** aus den Labels des Einkaufsartikels. Milch verlässt den Abschnitt Bio und bleibt unter Frühstück erhalten. Die gespeicherten Produktlabels ändern sich dadurch nicht.
4. Löschst du stattdessen den Einkaufsartikel, verschwindet er aus **allen** seinen Label-Abschnitten. Produkt und Vorratsbestand bleiben erhalten.

Die Screenshots zeigen die Ausgangsmenge vor diesen Aktionen. Weitere Einträge ohne Label erscheinen unter **Ohne Label**. Die Gesamtzahl der Karte zählt jeden ursprünglichen Eintrag einmal; die Zähler verschiedener Label-Abschnitte können denselben Eintrag jeweils enthalten. Der Browser merkt sich die gewählte Ansicht.

Dieselbe Umschaltung gibt es bei Vorrat unter **Buttonleiste und Aktionen** und bei der To-do-Karte unter **Allgemein**. Bestandsänderungen und der Erledigt-Status von Aufgaben bleiben in ihren mehrfachen Ansichten synchron. Damit werden vorhandene Zuordnungen anders dargestellt; es wird keine zusätzliche Kategorie zugewiesen. Siehe [Nach Labels gruppieren](Labels-DE#nach-labels-gruppieren) für Inventargruppen und Darstellungseinstellungen.

## 4. Eine spezifischere Definition ausprobieren

Lege eine weitere Kategorie **Getränke** für den **Listentyp Einkauf** an, mit einem anderen Symbol oder einer anderen Farbe. Erstelle danach eine Kategorie **Getränke** speziell für die einzelne Liste **Einkauf**.

| Liste | Wirksame Definition Getränke | Warum? |
| --- | --- | --- |
| Einkauf | Speziell für Einkauf angelegte Definition | Diese Liste hat die höchste Priorität. |
| Andere Einkaufsliste mit aktivierten globalen und Typ-Kategorien | Listentyp Einkauf | Die Typ-Definition hat Vorrang vor Global. |
| Vorrat, wenn dort nur die globale Definition Getränke verfügbar ist | Global | Einkaufslisten-Definitionen gelten nicht für das Inventar. |

**Global → Listentyp → Diese Liste**

Die Auswahl zeigt eine wirksame Option Getränke. Die zugrunde liegenden Definitionen bleiben getrennt. Bei gleichnamigen Label-Definitionen verschiedener Geltungsbereiche gilt dieselbe Priorität.

## 5. Für Vorrat eine andere Produktvorgabe wählen

Lege eine Inventarkategorie **Kühlprodukte** an. Wähle sie bei den Kategoriezuordnungen des Produkts Milch unter den abweichenden Zuordnungen für **Vorrat** aus.

**Produktvorgabe verwenden** ergibt für Vorrat jetzt Kühlprodukte. Einkauf kann weiterhin Getränke verwenden. Das zeigt zwei unterschiedliche Fragen: Welche Kategorie ist für ein Produkt in einer Liste vorgesehen, und welche gleichnamige Kategoriedefinition bestimmt die Darstellung?

## 6. Eine einmalige dynamische Kategorie verwenden

Füge den freien Einkaufsartikel **Holzkohle** zur Liste Einkauf hinzu. Bearbeite ihn und gib **Wochenendgrillen** als neuen Kategorienamen ein. Speichere den Artikel.

Die Kategorie gruppiert Einträge in Einkauf. Sie ist keine globale Definition und nicht automatisch eine gespeicherte Produktkategorie.

Wählst du später bei Holzkohle **In Produkt-DB übernehmen**, führt die nicht dauerhaft angelegte Kategorie zu einer Warnung. Damit sie als Produktvorgabe verwendet werden kann:

1. Öffne als Administrator **Kategorien → Dynamisch**.
2. Suche Wochenendgrillen aus der Liste Einkauf und wähle **Dauerhaft übernehmen**.
3. Prüfe den Geltungsbereich der Kategorie und speichere sie.
4. Kehre zum Produktdialog des Einkaufsartikels zurück, wähle die gespeicherte Kategorie und speichere das Produkt.

Alternativ kannst du eine andere gespeicherte Kategorie wählen oder die Kategorie im Produktdialog leeren. Bei einer abweichenden Kategorie beachte die Checkbox, die zusätzlich den aktuellen Einkaufsartikel verschieben kann.

## Das entstandene Beispiel

| Objekt | Was es speichert |
| --- | --- |
| Produkt Milch | Name, Packungsmenge 1 l, Kategorie-Vorgaben und Labels Frühstück und Bio. |
| Inventareintrag in Vorrat | Bestand, Mindestbestand und die in Vorrat wirksame Kategorie. |
| Einkaufsartikel in Einkauf | Gewünschte Anzahl und die eigenen Angaben dieses Listeneintrags. |
| Wochenendgrillen | Zunächst ein lokaler dynamischer Name; erst nach dauerhafter Übernahme eine gespeicherte Definition. |
| To-do-Aufgabe wie Kühlschrank reinigen | Unabhängige Aufgabe; Kategorien und Labels funktionieren ohne Produkt. |

**Weiter:** [Produkte](Products-DE) · [Kategorien](Categories-DE) · [Labels](Labels-DE).
