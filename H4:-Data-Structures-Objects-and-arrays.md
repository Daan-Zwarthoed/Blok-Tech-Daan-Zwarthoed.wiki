## hoofdstuk 4 Data Structures Objects and arrays
Wanneer je een property van een object wil krijgen kan je object.x of object[x] gebruiken. Bij de object.x is de x de letterlijke naam van de property die je wilt accessen. bij object[x] kan x responsive zijn. Dus x kan een variabele zijn waarbij je de property die je aanroept steeds aanpast. Met nummers kan je ook niet de punt notatie gebruiken. Daarom wordt object[x] met nummers als index gebruikt.

Als je op een property een function can callen zoals toUpperCase() dan heet die functie een method.

Een stack is een data structure waar je objecten in kan pushen of uit kan poppen.

Als de naam van je property niet valide is door bijvoorbeeld een spatie moeten er “” omheen.

delete object.valueName delete de valueName en de waarde uit het object

Als je wil weten welke keys er in een object zitten gebruik je Object.keys(x) x is dan een object en het geeft je dan een array met strings van alle keys in dat object.

let object1 = {test: 10};<br>&nbsp;
let object2 = object1;<br>
object1.test = 15;<br>
console.log(object2);<br>
Dit logt 15

let object1 = {test: 10};<br>
let object2 = {test: 10};<br>
console.log('1', object1 == object2);<br>
console.log('2', object1.test == object2.test);<br>
Dit logt 1 false 2 true

Er zit in javascript namelijk niet ingebouwd dat als je een object vergelijkt dat hij kijkt of alle value’s gelijk zijn. Hij kijkt gewoon naar de identiteit ervan. Dit kan je wel zelf maken.

const object = {item = 0};<br>
object.item = 1;<br>
Dit mag wel

const object = {item = 0};<br>
object = {item = 1};<br>
Dit mag niet

push(value) stopt een nieuwe value aan het einde van een array<br>
pop() haalt de laatste value uit een array<br>
unshift(value) stopt een nieuwe value aan het begin van een array<br>
shift() haalt de eerste value uit een array<br>

indexOf(value) geeft de index terug van de value waar je naar zoekt. Als het er niet is dan geeft het -1. Als je van achter naar voren wilt zoeken kan je lastIndexOf(value) gebruiken

console.log([0, 1, 2, 3, 4].slice(2, 4))<br>
dit logt [ 2, 3 ]

de 2 in slice geeft weer tot waar het moet worden afgesneden. de 4 hetzelfde maar dan naar de rechterkant. <br>
Slice kan je ook gebruiken op arrays hierbij haalt het dan de aangegeven hoeveelheid tekens weg.<br>
indexOf kan je ook gebruiken op arrays en je kan dan een string meegeven en als die die tegenkomt geeft hij je de index daarvan
op strings kan je ook .trim() callen. Dit haalt alle whitespace weg.
let string = “6”<br>
string.padStart(3,”0”) dit zou “006” geven.<br>

let sentence = "Ik ben Daan";<br>
let words = sentence.split(" ");<br>
console.log(words);<br>
console.log(words.join(". "));<br>
Dit logt<br>
[ 'Ik', 'ben', 'Daan' ]<br>
Ik. ben. Daan<br>

met string.repeat(hoeveelheid) herhaal je de string

let numbers = [5, 1, 7];
 
console.log([numbers, 4, 3]);<br>
console.log([...numbers, 4, 3]);<br>
[ [ 5, 1, 7 ], 4, 3 ]<br>
[ 5, 1, 7, 4, 3 ]<br>

Math.floor rond af naar beneden Math.ceil rond af naar boven. Math.round rondt af naar het dichtstbijzijnde hele nummer en Math.abs maakt van negatieve nummers positieve nummers. Dus -5 maakt het 5.

de concat method voegt 2 arrays samen. hetzelfde als + voor strings.

let {name} = {name: 'Daan', age: 23};<br>
console.log(name);<br>
Dit logt Daan

omdat normale object values op je computer worden opgelsagen als de paden naar waar de value staat moet je om het op te kunnen sturen die objecten omzetten naar JSON. Dit doe je met JSON.stringify en weer terug doe je dat met JSON.parse(string)

[H5: Higher order functions](https://github.com/Daan-Zwarthoed/Blok-Tech-Daan-Zwarthoed/wiki/H5:-Higher-order-functions)