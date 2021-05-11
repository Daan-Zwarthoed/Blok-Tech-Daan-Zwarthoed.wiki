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

### hoofdstuk 14 The Document Object Model

Je HTML structuur wordt een Tree genoemd. Elk HTML element is dan een Node. Van nodes zijn 3 soorten:
Application, dit zijn de nodes met child elements erin.
Identifiers, hebben geen children
Values, hebben geen children

children zijn echte elementen.
Tekst geldt als een node.

Een paar handige commando's om door de DOM heen te gaan met JS zijn:
childNodes: lijst met alle kinder nodes
children: lijst met alle kinder elementen
parentNode
firstChild
lastChild
nexSibling
previousSibling
Als een van deze opties niet bestaat geeft het null terug.

Een paar handige commando's om de DOM te editen zijn:
replaceChild(newNode, NodeToBeReplaced)
insertBefore(NewNode, LoactionNewNode)
document.createTextNode(text)
document.createElement(“tagName”)

offsetHeight en offsetWidth geven de hoeveelheid pixels die een element opneemt op de pagina.
clientHeight en clientWidth geven de hoeveelheid pixels die een element opneemt op de pagina - de border width

Om de positie van een element te vinden gebruik je getBoundingClientRect dit geeft een object terug met top, bottom, left, en right. Als je dit accuraat wilt met de hele pagina moet je hieraan de pageXOffset en pageYOffset toevoegen.

Als je met style.name werkt kan dat onhandig zijn bij bijvoorbeeld font-family. Dit is zo gemaakt dat je dat dan mag schrijven als style.fontFamily