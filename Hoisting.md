## Hoisting
Hoisting heeft veel te maken met scope. Zoals ik zei in het [scope](https://github.com/Daan-Zwarthoed/Blok-Tech-Daan-Zwarthoed/wiki/Scope) artikel krijgen variabelen die je aanmaakt in een functie een local scope. Ze zijn dus alleen te gebruiken in die functie. Hoisting zorgt ervoor dat je wel een variabele aan kan maken in een functie, maar die variabele krijgt wel een global scope. Dit doe je door de variabele aan te maken zonder var/let/const ervoor te zetten. Bijvoorbeeld:

```
function hoist() {
  a = 20;
  var b = 100;
}
hoist();
console.log(a); // 20
console.log(b); // undefined
```

A logt hier wel en b logt hier niet. De code maakt hier a aan als een global variabele terwijl b een local variabele is. a wordt dus gehoist.<br>
Een ander voorbeeld van hoisting is:
```
console.log(naam); // undefined
var naam = "Daan";
```

Dit geeft undefined. Het ding is is dat de var naam al wel bestaat het heeft alleen nog gewoon geen value. De code leest dit als:
```
var naam;
console.log(naam); // undefined
naam = "Daan";
```

Met let, const en functions werkt dit niet zo, zij lezen het gewoon zoals het bovenste voorbeeld. Dit is nog een reden waarom ik in mijn project let en const gebruik om te voorkomen dat ik per ongeluk iets hoist en er wel voor zorg dat ik gewoon eerst mijn variabele aanmaak voordat ik ze gebruik.

[Closure](https://github.com/Daan-Zwarthoed/Blok-Tech-Daan-Zwarthoed/wiki/Closure)