## hoofdstuk 14 The Document Object Model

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

[H15: Handeling events](https://github.com/Daan-Zwarthoed/Blok-Tech-Daan-Zwarthoed/wiki/H15:-Handeling-events)