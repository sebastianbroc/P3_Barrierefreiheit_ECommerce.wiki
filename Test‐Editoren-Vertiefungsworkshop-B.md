Im Rahmen des Vertiefungsworkshop B wurde geprüft, wie die Motivation von Nutzern, Alt-Texte zu Bildern hinzuzufügen gesteigert werden kann. Dafür wurden aufbauend auf dem bisherigen System drei Test-Versionen des Guideline-Editors mit erweiterter Logik entwickelt - der im System vorhandene Editor basiert auf <a href="https://quilljs.com">Quill.Js</a> und bietet somit die Möglichkeit, die _Image Handler_-Funktion durch eigenen Code zu ersetzen. So konnte die Logik der zu testenden Strategien umgesetzt werden. Die Ergebnisse der Tests und anschließenden Nutzerinterviews sind im resultierenden <a href="https://github.com/sebastianbroc/P3_Barrierefreiheit_ECommerce/blob/main/dokumentation/Workshop_B_Paper.pdf">Paper</a> zu lesen.<br><br>
Diese Editoren sind via GitHub Pages-Deployment verfügbar: <a href="sebastianbroc.github.io/P3_Barrierefreiheit_ECommerce">https://sebastianbroc.github.io/P3_Barrierefreiheit_ECommerce/#/</a>

## Erzwingen von Alt-Text
<img width="400" align="right" src="https://github.com/sebastianbroc/P3_Barrierefreiheit_ECommerce/assets/63352229/54a9a85b-015a-4ff6-93b6-a0f2e1c6c6c5">
Dieser Editor erzwingt, dass ein Nutzer einen Alt-Text beim Hinzufügen eines Bildes angeben muss. Andernfalls wird der Nutzer via einem simplen Browser-Alert darauf hingewiesen, dass der Text fehlt. Der eingetragene Text wird nicht gegengeprüft/validiert, sodass beispielsweise die Eingabe eines einzelnen Zeichens das Hinzufügen des Bildes erlauben würde.
<br clear="right"/>

## Barrierefreiheits-Check mit Badge
<img width="400" align="right" src="https://github.com/sebastianbroc/P3_Barrierefreiheit_ECommerce/assets/63352229/80b32777-7494-4360-9d75-46711344b33c">
In diesem Editor wird dem Nutzer via einer Live-Status-Badge Feedback gegeben, ob der Beitrag zur Zeit barrierefrei ist. Anders als bei dem ersten Test-Editor wird dabei das Hinzufügen eines Bildes ohne Alt-Text nicht unterbunden, in einem solchen Fall würde lediglich die Badge den Nutzer darauf hinweisen, dass der Beitrag den Status der Barrierefreiheit soeben verloren hat.
<br clear="right">

## Ki-Generierter Alt-Text
<img width="400" align="right" src="https://github.com/sebastianbroc/P3_Barrierefreiheit_ECommerce/assets/63352229/46d1c584-2558-43f8-8c13-1da2ee661872">
Im letzten Editor wird versucht, dem Nutzer so viel Arbeit wie möglich abzunehmen. Dafür wird der Dienst <a href="https://alttext.ai/solutions/custom#developers">Alttext.Ai</a> eingebunden. Sobald der Nutzer ein Bild hinzufügt, wird dieses automatisch via der KI-Schnittstelle analysiert und ein Alt-Text in dem entsprechenden Feld vorausgefüllt. Der Nutzer erhält dann die Möglichkeit, den KI-generierten Text zu ändern, oder das Bild direkt mit dem generierten Text hinzuzufügen. Die KI-Funktionalität ist im GitHub Pages-Deployment zur Zeit nicht mehr verfügbar, da die Anzahl der kostenlosen Anfragen an Alttext.Ai begrenzt sind.



