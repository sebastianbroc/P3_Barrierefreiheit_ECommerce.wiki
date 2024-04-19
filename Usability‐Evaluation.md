Um die Usability des Systems aus Nutzersicht zu evaluieren, wird die _Cognitive Walkthrough_-Methode angewandt. Dabei handelt es sich um eine Aufgabenbezogene Inspektionsmethode, bei welcher die Funktionen des Systems im Interesse eines imaginären Nutzers erforscht werden. So können auf einem explorativen Weg Probleme und kognitive Aufwände für die Aktionen innerhalb des Systems erkannt und eingeordnet werden.

### Setup
* **Nutzercharakteristik**: Da die Plattform primär Web-Entwickler anspricht, wird erwartet, dass der durchschnittliche Nutzer des Systems überdurchschnittlich gute Kenntnisse im Bereich Web-Entwicklung besitzt und mit der Interaktion von verschiedenen IT-Endgeräten sowie der Nutzung von Web-Plattformen geübt ist.
* **Test-Interface**: Für die Evaluation wird via einem 14"-Laptop und dem Google Chrome-Webbrowser auf das System zugegriffen. Für alle zu Testenden Aktionen wird davon ausgegangen, dass der Nutzer bereits ein Konto angelegt hat, und sich im Hauptmenü des Systems befindet.

### Analyse

#### Zugriff auf Guidelines

| Analyse-Frage  | Fazit  |
| :------------- | :----- |
| Werden Nutzer versuchen, das richtige Ziel zu erreichen?     | **Ja**, durch die Darstellung der verschiedenen Buttons im Hauptmenü können die Nutzer bereits vor einem Klick erfahren, welche Funktionen zur Verfügung stehen.  |
| Werden Nutzer erkennen, dass die korrekte Handlungsoption verfügbar ist?      | **Ja**, der Button, welcher zur Guideline-Übersicht führt, ist klar als dieser beschrieben - neben dem Titel erklärt ein kurzer Beschreibungstext detaillierter, was sich hinter dem Button verbirgt.|
| Werden Nutzer die korrekte Handlungsoption mit dem Ziel verknüpfen? |  **Ja**, für die Suche nach dem korrekten Button, um zu den Guidelines zu gelangen, ist minimaler kognitiver Aufwand nötig. |
| Werden Nutzer nach Durchführung der korrekten Handlungsoption einen Fortschritt hinsichtlich des Ziels sehen? | **Ja**, unmittelbar nach Klick auf den Button werden die Guidelines anhand Titel und Vorschau-Text aufgelistet - der Nutzer erhält unmittelbar das Feedback, dass er die richtige Aktion getätigt hat. |

#### Zugriff auf Component-Library

| Analyse-Frage  | Fazit  |
| :------------- | :----- |
| Werden Nutzer versuchen, das richtige Ziel zu erreichen?     | **Ja**, durch die Darstellung der verschiedenen Buttons im Hauptmenü können die Nutzer bereits vor einem Klick erfahren, welche Funktionen zur Verfügung stehen.  |
| Werden Nutzer erkennen, dass die korrekte Handlungsoption verfügbar ist?      | **Ja**, der Button, welcher zur Komponenten-Übersicht führt, ist klar als dieser beschrieben - neben dem Titel erklärt ein kurzer Beschreibungstext detaillierter, was sich hinter dem Button verbirgt.|
| Werden Nutzer die korrekte Handlungsoption mit dem Ziel verknüpfen? |  **Ja**, für die Suche nach dem korrekten Button, um zur Component-Library zu gelangen, ist minimaler kognitiver Aufwand nötig. |
| Werden Nutzer nach Durchführung der korrekten Handlungsoption einen Fortschritt hinsichtlich des Ziels sehen? | **Ja**, unmittelbar nach Klick auf den Button werden die Komponenten anhand Titel, Programmiersprache sowie einer interaktiven Vorschau der Frontend-Komponente aufgelistet - der Nutzer erhält unmittelbar das Feedback, dass er die richtige Aktion getätigt hat. |

#### Verfassen einer Annotation zu einer Guideline

| Analyse-Frage  | Fazit  |
| :------------- | :----- |
| Werden Nutzer versuchen, das richtige Ziel zu erreichen?     | **Ja**, durch die Darstellung des Buttons "Annotation verfassen" am Ende einer Guideline ist klar definiert, dass durch einen Klick auf den Button eine Annotation angelegt werden kann. |
| Werden Nutzer erkennen, dass die korrekte Handlungsoption verfügbar ist?      | **Nein** ❌, da es nach der Markierung des relevanten Textes der Guideline zu lange dauert, bis das Formular zum Verfassen der Annotation auftaucht (zwecks debounce, damit genug Zeit ist, die Markierung eventuell anzupassen), können Nutzer verwirrt werden und die Markierung des Textes verändern oder ganz entfernen, bevor das Formular auftaucht. Dadurch wird die Aktion abgebrochen, da das Formular nicht bei einer leeren Markierung auftaucht.|
| Werden Nutzer die korrekte Handlungsoption mit dem Ziel verknüpfen? |  **Ja**, da dieser Button klar definiert, zu welchem Zweck er existiert und er der einzige ist, welcher den Begriff "Annotation" referenziert, muss nicht zwischen verschiedenen Optionen abgewägt werden - es ist minimaler kognitiver Aufwand notwendig.|
| Werden Nutzer nach Durchführung der korrekten Handlungsoption einen Fortschritt hinsichtlich des Ziels sehen? | **Ja**, nach Markierung des für die Annotation relevanten Textes taucht das Formular zum Verfassen der Annotation prominent auf dem Bildschirm auf.|


#### Eine Guideline als Experte bestätigen

| Analyse-Frage  | Fazit  |
| :------------- | :----- |
| Werden Nutzer versuchen, das richtige Ziel zu erreichen?     | **Ja**, durch die Darstellung des Buttons "Guideline bestätigen" am Ende einer Guideline ist klar definiert, dass die Guideline durch einen Klick auf den Button bestätigt werden kann. |
| Werden Nutzer erkennen, dass die korrekte Handlungsoption verfügbar ist?      | **Ja**, der Button wird nach dem Lesen einer Guideline am Ende der Seite auftauchen und bietet dem Nutzer den logischen nächsten Handlungsschritt nach dem auslesen des Textes an.|
| Werden Nutzer die korrekte Handlungsoption mit dem Ziel verknüpfen? |  **Ja**, dieser Button gibt klar an, was bei einem Klick passieren wird, und es gibt keine ähnlichen Buttons oder Aktionen, welche zu einem Missverständnis führen könnten.|
| Werden Nutzer nach Durchführung der korrekten Handlungsoption einen Fortschritt hinsichtlich des Ziels sehen? | **Ja**, nach der Bestätigung lädt die Guideline neu, und der Nutzer sieht sieht sich nun selbst in der Liste der Experten, welche die Guideline bestätigt haben.|

#### Eine Komponente in der Component-Library anlegen

| Analyse-Frage  | Fazit  |
| :------------- | :----- |
| Werden Nutzer versuchen, das richtige Ziel zu erreichen?     | **Ja**, der Weg über die Komponenten-Sektion des Systems ist logisch aufgebaut, Nutzer erwarten, dass sie hier eine neue Komponente anlegen können.|
| Werden Nutzer erkennen, dass die korrekte Handlungsoption verfügbar ist?      | **Nein** ❌, das Symbol des Stiftes, welches für den Button zum Erstellen einer Komponente angezeigt wird, wird von vielen Nutzern als "Bearbeiten"-Aktion und nicht als "Erstellen"-Aktion interpretiert.|
| Werden Nutzer die korrekte Handlungsoption mit dem Ziel verknüpfen? |  **Nein** ❌, der Button zum Erstellen einer Komponente ist missverständlich dargestellt und sollte durch ein anderes Symbol ersetzt werden.|
| Werden Nutzer nach Durchführung der korrekten Handlungsoption einen Fortschritt hinsichtlich des Ziels sehen? | **Ja**, nach einem Klick auf den Button öffnet sich der Code-Editor inklusive Live-Vorschau der Komponente.|

#### Eine Komponente live im System bearbeiten

| Analyse-Frage  | Fazit  |
| :------------- | :----- |
| Werden Nutzer versuchen, das richtige Ziel zu erreichen?     | **Ja**, die Maus zu nutzen, um mit dem Code einer Komponente zu interagieren, ist intuitiv und naheliegend.|
| Werden Nutzer erkennen, dass die korrekte Handlungsoption verfügbar ist?      | **Ja**, da der Cursor bei hover über den Komponenten-Code als "text-cursor" dargestellt wird, wird verdeutlicht, dass hier eine Interaktion mit dem Code möglich ist. |
| Werden Nutzer die korrekte Handlungsoption mit dem Ziel verknüpfen? |  **Ja**, es ist naheliegend, zu versuchen, mit dem dargestellten Code zu interagieren, um diesen zu bearbeiten.|
| Werden Nutzer nach Durchführung der korrekten Handlungsoption einen Fortschritt hinsichtlich des Ziels sehen? | **Ja**, nach einer Änderung an dem Code wird die dargestellte Komponente stets unmittelbar mit den getätigten Änderungen aktualisiert.|

#### Eine Komponente live im System bearbeiten

| Analyse-Frage  | Fazit  |
| :------------- | :----- |
| Werden Nutzer versuchen, das richtige Ziel zu erreichen?     | **Ja**, die Maus zu nutzen, um mit dem Code einer Komponente zu interagieren, ist intuitiv und naheliegend.|
| Werden Nutzer erkennen, dass die korrekte Handlungsoption verfügbar ist?      | **Ja**, da der Cursor bei hover über den Komponenten-Code als "text-cursor" dargestellt wird, wird verdeutlicht, dass hier eine Interaktion mit dem Code möglich ist. |
| Werden Nutzer die korrekte Handlungsoption mit dem Ziel verknüpfen? |  **Ja**, es ist naheliegend, zu versuchen, mit dem dargestellten Code zu interagieren, um diesen zu bearbeiten.|
| Werden Nutzer nach Durchführung der korrekten Handlungsoption einen Fortschritt hinsichtlich des Ziels sehen? | **Ja**, nach einer Änderung an dem Code wird die dargestellte Komponente stets unmittelbar mit den getätigten Änderungen aktualisiert.|