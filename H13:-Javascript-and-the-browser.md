## hoofdstuk 13 Javascript and the browser

Het web is niet door een bedrijf gemaakt. Het is altijd een ding geweest waar heel veel mensen dingen aan kunnen toevoegen. Dit zorgt voor heel veel inconsistency. 
Wat je naar andere stuurt zijn gewoon bits. Hier kan je niks mee als je geen network protocol hebt. Dit is iets dat eigenlijk zegt deze strain van bits betekent dit en die andere betekent dat. De meest populaire hiervan is Hypertext Transfer Protocol (HTTP). Dit zorgt ervoor dat de bits in de goede volgorde naar de goede plek gaan.  
Om ervoor te zorgen dat dat goed gebeurt is erg lastig en daarvoor heb je het Transmission Control Protocol (TCP).Dit werkt zo:
1 device moet aan het luisteren zijn voor een andere computer om tegen hem te praten. Om naar meerdere dingen te kunnen luisteren hebben ze allemaal een port. mails zitten bijvoorbeeld meestal op port 25.
Een andere computer kan dan een connectie maken door de correcte port te gebruiken. Het luisterende computer is dan de server en de connecting computer is de client.
De computers kunnen nu bits heen en weer sturen.

De port van het web (niet het internet) is 80. Daarachter plakken ze dan een URL om te laten zien welk document zichtbaar gemaakt moet worden op de pagina.

 http://eloquentjavascript.net/13_browser.html
 |      |                      |               |
 protocol       server               path
Het eerste is dus het protocol dat je gebruikt. Dan welke server je de document vandaan wilt halen en dan welk document je wilt hebben.

HTTPS betekent dat de server beveiligd is.

Een programma moet je zien alsof het in een leuke box zit waar het fijn in zit en daarin alles kan doen. Maar om die box zitten wel enorme muren om te zorgen dat de site niet iets kan doen op jouw computer of een virus kan installeren. Soms zit er dan wel een gat in die muur waar hackers gebruik van maken om bij data te komen. Die wordt dan snel dichtgemetseld tot de volgende weer wordt gevonden.

[H14: The Document Object Model](https://github.com/Daan-Zwarthoed/Blok-Tech-Daan-Zwarthoed/wiki/H14:-The-Document-Object-Model)