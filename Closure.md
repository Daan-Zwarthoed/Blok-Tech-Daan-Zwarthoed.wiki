## Closure
Closure gaat weer nauw samen met [scope](https://github.com/Daan-Zwarthoed/Blok-Tech-Daan-Zwarthoed/wiki/Scope). Het houd in dat de inner functie van een andere functie access heeft tot de variabelen in de outer functie.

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
Wat je namelijk hier doet is de outer function opslaan in een variabele met een eigen parameter. Die opgeslagen function kan je dan nog een keer callen met een eigen parameter. Die parameter waarmee je dat called wordt dan de parameter van de inner function.
 
Dit is voor mijn project veel te advanced om nodig te hebben dus dit gebruik ik daarom ook niet

[H4: Data Structures Objects and arrays](https://github.com/Daan-Zwarthoed/Blok-Tech-Daan-Zwarthoed/wiki/H4:-Data-Structures-Objects-and-arrays)