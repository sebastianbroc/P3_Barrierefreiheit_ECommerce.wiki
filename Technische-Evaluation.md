### Frontend-Framework: Vue 3 
Die Entscheidung, Vue 3 zur Umsetzung des Frontends zu nutzen, hat sich als eine gute Wahl herausgestellt - durch Vorwissen in der Entwicklung von Vue-Systemen konnten viele Elemente grundsätzlich schnell eingebunden werden. Gleichzeitig hat sich die hohe Verfügbarkeit von Modulen, welche für Vue-Systeme konzipiert wurden (z.B. [Vue Live](https://www.npmjs.com/package/vue-live?activeTab=dependents)) als sehr großer Vorteil bei der Entwicklung neuer Features wie der Component-Library herausgestellt.
Einzig bei dem Deployment von Test-Versionen via GitHub Pages existieren Hürden, sodass Extraschritte getätigt werden müssen, damit das Frontend dort nutzbar ist (vor allem hinsichtlich Routing). 

Fazit: Es war die richtige Entscheidung, Vue 3 zu verwenden. 


### CSS-Codearchitektur: Sass
Für die Entwicklung des Frontends wurde entschieden, den CSS-Präprozessor Sass zu nutzen. Da die Styles zu Beginn grundsätzlich aus der MI-Webseite übernommen wurden, und diese in SCSS geschrieben sind, wäre die Nutzung von reinem CSS mit einem vermeidbaren Zeitaufwand verbunden gewesen - die Nutzung von Sass hat allein in diesem Punkt erheblich Entwicklungszeit eingespart. Die Entwicklung weiterer Styles konnte anschließend in die bestehende Code-Struktur eingebunden werden - dies sparte letztendlich viele Zeilen Code, welche bei der Nutzung von reinem CSS im Vergleich entstanden wären.

Fazit: Es war die richtige Entscheidung, Sass zu verwenden.

### Datenbank: MySQL
<img width="400" align="right" src="https://github.com/sebastianbroc/P3_Barrierefreiheit_ECommerce/assets/63352229/47894d23-fbc4-4703-a721-1fc2d762e88e">
Die Nutzung von MySQL, um die Daten des Systems zu speichern, hat in der Laufzeit des Systems bisher keine Probleme verursacht. Anfragen werden schnell ausgeführt, sodass der Weg von Frontend über Schnittstelle zur Datenbank und zurück im Schnitt lediglich ~500ms beträgt. Die Erweiterung der Datenbank-Struktur für neue Features wie die Component-Library war unkompliziert möglich und konnte einfach an die bisherige Struktur angeknüpft werden.<br><br>
Fazit: Es war die richtige Entscheidung, MySQL für die Datenhaltung zu verwenden.
<br clear="right"/>


### Frontend-CSS
<img width="400" align="right" src="https://github.com/sebastianbroc/P3_Barrierefreiheit_ECommerce/assets/63352229/53cb6555-ea93-4fd7-b3d2-7f3a32dc05ad">
Da das System in der P3-Phase erstmalig durch Test-Nutzer ausgiebiger genutzt wurde, konnten hinsichtlich Design und Interaktion neue Probleme identifiziert werden. Diese betrafen vor allem die Darstellung auf kleineren Viewports wie Smartphones oder Tablets. Aus diesem Grund wurde die Navigation auf kleinen Viewports angepasst, sodass in der Menüleiste stets ein "Zurück"-Button eingeblendet wird, welcher die Funktionalität des Zurück-Buttons in Browsern auf WIMP-Geräten nachbildet und den Wechsel zwischen Sektionen des Systems am Smartphone vereinfachen soll.<br><br>
An einigen weiteren Stellen im System sind Style-Probleme wie überlappende oder aus dem Viewport herausragende Elemente aufgetreten, welche durch CSS-Anpassungen für kleine Viewports behoben werden konnten.
<br clear="right"/>


### Keycloak: GMID support
Die Entscheidung, das Keycloak-System mit einzubinden, hat sich als besonders nutzerfreundlich erwiesen, da die Hürden, persönliche Daten zu hinterlegen und sich erst registrieren zu müssen, wegfallen. <br/>
<img width="400" align="right" alt="p3_keycloak" src="https://github.com/sebastianbroc/P3_Barrierefreiheit_ECommerce/assets/12944992/589591b6-fa0c-4a57-a62a-54541686a716"> Durch die Kommunikation mit dem Keycloak-System der TH-Köln war es möglich, den Studenten inhärent einen Zugriff auf die von uns entwickelte Plattform zu gewährleisten. Studenten mit einer "inf nummer" müssen sich demnach nicht mehr erst neu registrieren und können sich stattdessen mit den bereits vorhandenen Daten anmelden. 

