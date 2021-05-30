## Scope
### Wat is scope?
Scope is een erg belangrijk principe in javascript. In kort betekent scope de variabelen die een andere variabele/functie/object kan "zien" en daardoor veranderen. Wat bedoel ik dan met "zien"? Om dat uit te leggen moet ik eerst uitleggen welke scopes er zijn:<br>
Welke scopes zijn er dan?
* Global scope
  * Dit is de grootste scope. Je zet iets in de global scope door de variabele aan te maken op de base level van je javascript. Als een variabele in de global scope staat kan alles het zien.
* Local scope (function scope)
  * Dit is de scope binnen een functie. Je zet iets in een local scope door de variabele aan te maken in een functie. Dingen in dezelfde local scope kunnen elkaar zien en dingen in een local scope kunnen alles in de global scope zien.
* Block scope
  * Een block scope lijkt op de local scope. Alleen is het inplaats van binnen de functie binnen elke van deze {} haken. { Alles hierbinnen is dus 1 block scope }
* File/Module scope
  * File/Module scope gaat over files of modules. Een file of module is een apart javascript bestand met zijn eigen scope. Zodra jij export called op dat bestand en hem import in bijvoorbeeld jou index.js dan wordt de scope opgeheven tussen die 2.

"Zien" betekent dus of een variabele een andere variabele kan zien als de scope bij elkaar hoort. Hierboven heb ik dus uitgelegd welke scopes welke scopes kunnen zien. Maar hier is voor de zekerheid nog een duidelijk voorbeeld met de 3 belangrijkste scopes.

```
let globalScope = 1 
console.log(globalScope, localScope, blockScope) // 1, undefined, undefined

function showScope(){
  let localScope = 2
  console.log(globalScope, localScope, blockScope) // 1, 2, undefined

    if (localOrFunction){
      let blockScope = 3
      console.log(globalScope, localScope, blockScope) // 1, 2, 3
    }
}
showScope();
```
* globalScope kan alleen globalScope zien
* localScope kan localScope en globalScope zien
* blockScope kan blockScope, localScope en globalScope zien.

### Verschillende local scopes
```
function defineEnLogNaam(){
  var naam = "Daan"';
  console.log(naam); // Daan
}
function logNaam(){
  console.log(naam); // undefined
}
defineEnLogNaam();
logNaam();
```

De eerste functie logt Daan en de tweede logt undefined. Hoe werkt dat dan?<br>
Als jij een variabele aanmaakt binnen een functie dan hoort die variabele bij de local scope van die functie. Een andere functie heeft dan weer een andere local scope en kan de variabele in de eerste functie dus niet gebruiken. Er is hier een uitzondering op genaamd [hoisting](https://github.com/Daan-Zwarthoed/Blok-Tech-Daan-Zwarthoed/wiki/Hoisting) waar ik het later over heb.

### Verschil var en let/const
Var en let/const zijn allebei manieren om een variable te declareren maar zijn net wat anders als je kijkt naar scope. Wat var namelijk doet is dat het de block scope negeert. Als we weer even terug gaan naar het eerste voorbeeld dan snap je dat beter. Ik heb in de bovenste let gebruikt en in de onderste var. Kijk is naar de verschillen in de logs van localScope.
```
let globalScope = 1 
console.log(globalScope, localScope, blockScope) // 1, undefined, undefined

function showScope(){
  let localScope = 2
  console.log(globalScope, localScope, blockScope) // 1, 2, undefined

    if (localOrFunction){
      let blockScope = 3
      console.log(globalScope, localScope, blockScope) // 1, 2, 3
    }
}
showScope();
```
```
var globalScope = 1 
console.log(globalScope, localScope, blockScope) // 1, undefined, undefined

function showScope(){
  var localScope = 2
  console.log(globalScope, localScope, blockScope) // 1, 2, 3
    if (localOrFunction){
      var blockScope = 3
      console.log(globalScope, localScope, blockScope) // 1, 2, 3
    }
}
showScope();
```
Waarom kan localScope opeens wel bij de blockScope als je var gebruikt? Dit komt dus doordat als je een variabele aanmaakt met var het de block scope negeert. De variabele krijgt de local scope en niet de block scope, met let/const gebeurt dat dus wel. Het is je eigen keuze wat jij fijn vindt werken. Maar ik gebruik liever let en const, omdat die accurater zijn en ik vind de block scope fijn om mee te werken. <br>
Tussen local en global scope maakt var of let niks uit.

### Bronnen

Busbee, K. L. (2018, 15 december). Scope – Programming Fundamentals. Geraadpleegd van https://press.rebus.community/programmingfundamentals/chapter/scope/

van Zandwijk, S. (2021). samanthavz/project-tech. GitHub. https://github.com/samanthavz/project-tech/wiki/Scope

***

[Context](https://github.com/Daan-Zwarthoed/Blok-Tech-Daan-Zwarthoed/wiki/Context)