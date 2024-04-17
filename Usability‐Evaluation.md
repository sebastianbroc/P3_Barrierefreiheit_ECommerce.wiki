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
| Werden Nutzer erkennen, dass die korrekte Handlungsoption verfügbar ist?      | **Nein**, da es nach der Markierung des relevanten Textes der Guideline zu lange dauert, bis das Formular zum Verfassen der Annotation auftaucht (zwecks debounce, damit genug Zeit ist, die Markierung eventuell anzupassen), können Nutzer verwirrt werden und die Markierung des Textes verändern oder ganz entfernen, bevor das Formular auftaucht. Dadurch wird die Aktion abgebrochen, da das Formular nicht bei einer leeren Markierung auftaucht.|
| Werden Nutzer die korrekte Handlungsoption mit dem Ziel verknüpfen? |  **Ja**, da dieser Button klar definiert, zu welchem Zweck er existiert und er der einzige ist, welcher den Begriff "Annotation" referenziert, muss nicht zwischen verschiedenen Optionen abgewägt werden - es ist minimaler kognitiver Aufwand notwendig.|
| Werden Nutzer nach Durchführung der korrekten Handlungsoption einen Fortschritt hinsichtlich des Ziels sehen? | **Ja**, nach Markierung des für die Annotation relevanten Textes taucht das Formular zum Verfassen der Annotation prominent auf dem Bildschirm auf.|