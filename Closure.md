## Closure
Closure houd in dat een innerFunctie gebruikt maakt van de value's van een outerFunctie. 
```
function makeFunc() {
  var name = "Mozilla";
  function displayName() {
    console.log(name);
  }
  return displayName;
}
var myFunc = makeFunc();
myFunc();
```

```
function makeFunc1() {
  var name = "Mozilla";
  function displayName1() {
    console.log(name);
  }
  displayName1();
}
makeFunc1();
```

Deze 2 functie's doen hetzelfde alleen bij de eerste krijg je de inner functie eerst in een variable. Die variable is een refrence naar de omgeving waar de functie inzat. myFunc staat dus los van de functie displayname nu. Dus ik kan myFunc nu nog aanpassen met andere parameters. Een voorbeeld hiervan is:<br>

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
Dit is voor mijn project veel te advanced om nodig te hebben dus dit gebruik ik daarom ook niet

[H4: Data Structures Objects and arrays](https://github.com/Daan-Zwarthoed/Blok-Tech-Daan-Zwarthoed/wiki/H4:-Data-Structures-Objects-and-arrays)