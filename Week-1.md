# Week 1
## Project
### Week 1 werkzaamheden
Voor tech heb ik in week 1 deze repo gemaakt. 5 job stories gemaakt, een requirement list en een LoFi wireframe gemaakt. Daarnaast heb ik ook nog geoefend met de terminal.

### Job stories
1. Wanneer, Wil ik, Zodat ik.
2. Wanneer, Wil ik, Zodat ik.
3. Wanneer, Wil ik, Zodat ik.
4. Wanneer, Wil ik, Zodat ik.
5. Wanneer, Wil ik, Zodat ik.

### Requirement list
1. 

### Doelgroep
Mijn doelgroep tijdens project Tech wil ik gamers maken

### Schets wireframe

## Backend


## Frontend

#### Progressive enhancement
progressive enhancement betekent dat jij een soort basis maakt van wat mensen moeten kunnen doen met jouw site. Dat moet dan mogelijk zijn met alleen HTML. Daarna maak je dat mooi met CSS en meer advanced dingen maak je dan met JS

Als je HTML, CSS en JS zou zien als een taart komt dat er dus zo uit te zien.

Wat je dus moet doen is vinden wat de baseline van jouw site is en kan je dat zonder JS uitvoeren? Zo niet zorg dan dat je dit of wel mogelijk maakt of als dit ook niet mogelijk is een waarschuwing geeft als iemand met JS uit de site opent.

@supports (display: flex) {
   .wrapper {
      display: flex;
  }
}

@ supports (display: flex){
dit wordt toegepast als display:flex supported is
}

@supports not (display: flex){
dit wordt toegepast als display:flex niet supported is
}

@supports (display: flex) or (display:-moz- flex){
dit wordt toegepast als display:flex of display:-moz- flex supported is
}

#### hoofdstuk 4 Data Structures Objects and arrays
Wanneer je een property van een object wil krijgen kan je object.x of object[x] gebruiken. Bij de object.x is de x de letterlijke naam van de property die je wilt accessen. bij object[x] kan x responsive zijn. Dus x kan een variabele zijn waarbij je de property die je aanroept steeds aanpast. Met nummers kan je ook niet de punt notatie gebruiken. Daarom wordt object[x] met nummers als index gebruikt.

Als je op een property een function can callen zoals toUpperCase() dan heet die functie een method.

Een stack is een data structure waar je objecten in kan pushen of uit kan poppen.

Als de naam van je property niet valide is door bijvoorbeeld een spatie moeten er “” omheen.

delete object.valueName delete de valueName en de waarde uit het object

Als je wil weten welke keys er in een object zitten gebruik je Object.keys(x) x is dan een object en het geeft je dan een array met strings van alle keys in dat object.

let object1 = {test: 10};
let object2 = object1;
object1.test = 15;
console.log(object2);
Dit logt 15

let object1 = {test: 10};
let object2 = {test: 10};
 
console.log('1', object1 == object2);
console.log('2', object1.test == object2.test);
Dit logt 1 false 2 true

Er zit in javascript namelijk niet ingebouwd dat als je een object vergelijkt dat hij kijkt of alle value’s gelijk zijn. Hij kijkt gewoon naar de identiteit ervan. Dit kan je wel zelf maken.

const object = {item = 0};
object.item = 1;
Dit mag wel

const object = {item = 0};
object = {item = 1};
Dit mag niet

push(value) stopt een nieuwe value aan het einde van een array
pop() haalt de laatste value uit een array
unshift(value) stopt een nieuwe value aan het begin van een array
shift() haalt de eerste value uit een array

indexOf(value) geeft de index terug van de value waar je naar zoekt. Als het er niet is dan geeft het -1. Als je van achter naar voren wilt zoeken kan je lastIndexOf(value) gebruiken

console.log([0, 1, 2, 3, 4].slice(2, 4))
dit logt [ 2, 3 ]

de 2 in slice geeft weer tot waar het moet worden afgesneden. de 4 hetzelfde maar dan naar de rechterkant. 
Slice kan je ook gebruiken op arrays hierbij haalt het dan de aangegeven hoeveelheid tekens weg.
indexOf kan je ook gebruiken op arrays en je kan dan een string meegeven en als die die tegenkomt geeft hij je de index daarvan
op strings kan je ook .trim() callen. Dit haalt alle whitespace weg.
let string = “6”
string.padStart(3,”0”) dit zou “006” geven.

let sentence = "Ik ben Daan";
let words = sentence.split(" ");
console.log(words);
console.log(words.join(". "));
Dit logt
[ 'Ik', 'ben', 'Daan' ]
Ik. ben. Daan

met string.repeat(hoeveelheid) herhaal je de string

let numbers = [5, 1, 7];
 
console.log([numbers, 4, 3]);
console.log([...numbers, 4, 3]);
[ [ 5, 1, 7 ], 4, 3 ]
[ 5, 1, 7, 4, 3 ]

Math.floor rond af naar beneden Math.ceil rond af naar boven. Math.round rondt af naar het dichtstbijzijnde hele nummer en Math.abs maakt van negatieve nummers positieve nummers. Dus -5 maakt het 5.

de concat method voegt 2 arrays samen. hetzelfde als + voor strings.

let {name} = {name: 'Daan', age: 23};
console.log(name);
Dit logt Daan

omdat normale object values op je computer worden opgelsagen als de paden naar waar de value staat moet je om het op te kunnen sturen die objecten omzetten naar JSON. Dit doe je met JSON.stringify en weer terug doe je dat met JSON.parse(string)

#### hoofdstuk 13 Javascript and the browser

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

#### hoofdstuk 14 The Document Object Model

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
