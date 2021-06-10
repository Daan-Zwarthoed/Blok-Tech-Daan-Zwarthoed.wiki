## Closure
Closure gaat weer nauw samen met [scope](https://github.com/Daan-Zwarthoed/Blok-Tech-Daan-Zwarthoed/wiki/Scope). Het houd in dat de inner functie van een functie access heeft tot de variabelen in de outer functie. Hier een voorbeeld:

```
function user() {
  var name = "Daan";
  function userLogname() {
    console.log(name); // Daan
  }
  userLogname();
}
user();
```
De inner functie heeft dus hier access tot de variabele name die in de outer functie staat. Hiermee kan je iets heel gaafs doen wat je hieronder kan zien:

```
function makeAdder(x) {
  return function(y) {
    return x + y;
  };
}
var add5 = makeAdder(5);
var add10 = makeAdder(10);
console.log(add5(2));  // 7
console.log(add10(2)); // 12
```
Wat je namelijk hier doet is de outer function opslaan in een variabele met een eigen parameter. Dus `add5` met de parameter 5 en `add10` met de parameter 10. 5 en 10 zijn hier dus parameter x<br>
Die opgeslagen function kan je dan callen met nog een parameter. Die parameter waarmee je dat called wordt dan de parameter van de inner function. Dus parameter y. 

### Waarom zou je dit dan gebruiken?
Wat ik hierboven heb gemaakt met de makeAdder functie is een function factory. Je kan dus van een functie eigenlijk meerder verschillende functie's maken. Wat je veel code kan schelen in een groot project. Een nog belangrijkere reden is dat je private functions kan maken.
```
var makeCounter = function() {
    var privateCounter = 0;
    return {
      increment: function() {
        privateCounter += 1;
      },
  
      value: function() {
        return privateCounter;
      }
    }
  };
  
var counter1 = makeCounter();
var counter2 = makeCounter();
  
console.log(counter1.value());  // 0.
console.log(counter2.value()); // 0.
  
counter1.increment();

console.log(counter1.value()); // 1.
console.log(counter2.value()); // 0.
```
Dit is een heel simpel voorbeeld, maar laat zien hoe dus 2 verschillende variabelen hebt die op basis van dezelfde functie werken. De variabele privateCounter wordt hier dus ook 2 keer tegelijk gebruikt. Omdat het in feite in 2 verschillende local scopes staat. De local scope van counter 1 en de local scope van counter 2.

### Bronnen

Closures - JavaScript | MDN. (2021, 27 april). Geraadpleegd van https://developer.mozilla.org/en-US/docs/Web/JavaScript/Closures

van Zandwijk, S. (2021c). samanthavz/project-tech. GitHub. https://github.com/samanthavz/project-tech/wiki/Closures

***

[H4: Data Structures Objects and arrays](https://github.com/Daan-Zwarthoed/Blok-Tech-Daan-Zwarthoed/wiki/H4:-Data-Structures-Objects-and-arrays)