# Technische Evaluation

### Frontend-Framework: Vue 3 
Die Entscheidung, Vue 3 zur Umsetzung des Frontends zu nutzen, hat sich als eine gute Wahl herausgestellt - durch Vorwissen in der Entwicklung von Vue-Systemen konnten viele Elemente grundsätzlich schnell eingebunden werden. Gleichzeitig hat sich die hohe Verfügbarkeit von Modulen, welche für Vue-Systeme konzipiert wurden (z.B. [Vue Live](https://www.npmjs.com/package/vue-live?activeTab=dependents) als sehr großer Vorteil bei der Entwicklung neuer Features wie der Component-Library herausgestellt.
Einzig bei dem Deployment von Test-Versionen via GitHub Pages existieren Hürden, sodass Extraschritte getätigt werden müssen, damit das Frontend dort nutzbar ist (vor allem hinsichtlich Routing). 

Fazit: Es war die richtige Entscheidung, Vue 3 zu verwenden. 


### CSS-Struktur
Für die Entwicklung des Frontends wurde entschieden, den CSS-Präprozessor Sass zu nutzen. Da die Styles zu Beginn grundsätzlich aus der MI-Webseite übernommen wurden, und diese in SCSS geschrieben sind, wäre die Nutzung von reinem CSS mit einem vermeidbaren Zeitaufwand verbunden gewesen - die Nutzung von Sass hat allein in diesem Punkt erheblich Entwicklungszeit eingespart. Die Entwicklung weiterer Styles konnte anschließend in die bestehende Code-Struktur eingebunden werden - dies sparte letztendlich viele Zeilen Code, welche bei der Nutzung von reinem CSS im Vergleich entstanden wären.

Fazit: Es war die richtige Entscheidung, Sass zu verwenden.


### Backend-Architektur
//TODO