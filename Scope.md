## Scope
### Wat is scope?
Scope is een erg belangrijk principe in javascript. In kort betekent scope de variabelen die een andere variabele/functie/object kan zien en veranderen.
Welke scopes zijn er dan?
* Global scope
  * Dit is de grootste scope. Als een variabele in een global scope staat kan elke functie deze variabele zien.
* Local scope (function scope)
  * Dit is de scope binnen een functie. Dingen in de functie kunnen de variable binnen de functie en global dingen zien. Andere functie's kunnen niet een variable in deze functie zien.
* Block scope
  * Een block scope lijkt op de local scope. Alleen is het inplaats van binnen de functie binnen elke van deze {} haken. { Alles hierbinnen is dus 1 
* Module scope
  * Module scope gaat over modules. Een module is een apart javascript bestand met zijn eigen scope. Zodra jij export called op dat bestand en hem import in bijvoorbeeld jou index.js dan wordt de scope opgeheven tussen die 2.
block }.

### Voorbeeld verschil local en global scope
```
var naam = "Daan";
function logNaam(){
  console.log(naam); // Daan
}
logNaam();
```

```
function defineNaam(){
  var naam = "Daan"';
}
function logNaam(){
  console.log(naam); // Daan
}
defineNaam();
logNaam();
```

De eerste functie logt Daan en de tweede logt undefined. Dit komt door scope. Hoe werkt dat dan?
Als jij een variabele aanmaakt buiten een functie en dus buiten deze haakjes {}. Heeft die variabele een **Globale** scope. Deze variabele kan in elke functie gebruikt worden. Elke variable die je binnen een functie wordt aanmaakt. Heeft een **locale** scope (met uitzondering van hoisting lees [hier](https://github.com/Daan-Zwarthoed/Blok-Tech-Daan-Zwarthoed/wiki/Hoisting) verder).  Je kan deze variabele dan dus ook alleen maar gebruiken binnen die functie.

### Verschil local en block scope
Voor function en block scope is var en let/const heel belangrijk.
Var en let/const zijn allebei manieren om een variable te declareren maar zijn net wat anders als je kijkt naar scope. Var werkt in de local scope. En let werkt in de block scope. Hier een voorbeeld van:
```
var check = true;
function logNaam(){
  if (check) {
    var naam1 = "Daan";
    let naam2 = "Tim";
  }
  console.log(naam1); // Daan
  console.log(naam2); // undefined
}
logNaam();
```

naam1 logt hier Daan en naam2 logt hier undefined. Dit komt doordat let gescoped is op een blok dus tussen {} terwijl var gescoped is op de functie zelf. Ik gebruik in mijn code let aangezien dit preciezer is dan var en dus zorgt voor minder errors voor mij.

### Gebruik van scope in mijn code
#### Waar?
Ik maak gebruik van scope vooral voor mijn css. Elke pagina heeft namelijk een eigen scss bestand. Ik import al die scss partial bestanden in 1 index.scss bestand. Hierdoor staat al mijn css voor de server wel in 1 bestand. Maar ik moet dan wel zorgen dat de css voor de ene pagina niet wordt aangeroepen op de andere.

#### Hoe?
Ik heb elke pagina een class gegeven die de hele pug file omringd. Die class roep ik in de scss bestand van die pagina aan en daarin schrijf ik dan de scss voor mijn component. Dit zorgt ervoor dat de code die dus in die class staat gescoped is op de bijbehorende pug file.

### Bronnen

Busbee, K. L. (2018, 15 december). Scope – Programming Fundamentals. Geraadpleegd van https://press.rebus.community/programmingfundamentals/chapter/scope/

[Context](https://github.com/Daan-Zwarthoed/Blok-Tech-Daan-Zwarthoed/wiki/Context)