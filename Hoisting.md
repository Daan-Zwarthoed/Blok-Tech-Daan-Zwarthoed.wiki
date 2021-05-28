## Hoisting

### Function hoisting
Function hoisting heeft veel te maken met scope. Zoals ik zei in het [scope](https://github.com/Daan-Zwarthoed/Blok-Tech-Daan-Zwarthoed/wiki/Scope) artikel krijgen variabelen die je aanmaakt in een functie een local scope. Ze zijn dus alleen te gebruiken in die functie. Function hoisting zorgt ervoor dat je wel een variabele aan kan maken in een functie, maar die variabele krijgt wel een global scope. Dit doe je door de variabele aan te maken zonder var/let/const ervoor te zetten. Bijvoorbeeld:

```
function hoist() {
  a = 20;
  var b = 100;
}
hoist();
console.log(a); // 20
console.log(b); // undefined
```

A logt hier wel en b logt hier niet. De code maakt hier a aan als een global variabele terwijl b een local variabele is. a wordt dus gehoist.

### Variable hoisting
De andere manier van hoisting is variabele hoisting. Variabele hoisting houd in dat als je een variabele aanroept voordat hij is gedefined. Hij al wel weet dat de variabele bestaat, maar alleen nog niet weet wat de value is. Dit komt doordat de engine terwijl hij jou code leest eerst alle `vars` in jou code naar de bovenkant van je code zet. Een voorbeeld hiervan is:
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
Met let, const en functions werkt dit niet zo, zij lezen het gewoon zoals het bovenste voorbeeld en worden dus niet gehoist. Dit is nog een reden waarom ik in mijn project let en const gebruik om te voorkomen dat ik per ongeluk iets hoist en er wel voor zorg dat ik gewoon eerst mijn variabele aanmaak voordat ik ze gebruik.

### Bronnen

S. (2021). samanthavz/project-tech. GitHub. https://github.com/samanthavz/project-tech/wiki/Hoisting

Wakio, M. (2021, 25 april). Understanding Hoisting in JavaScript. Geraadpleegd van https://www.digitalocean.com/community/tutorials/understanding-hoisting-in-javascript#:%7E:text=Hoisting%20is%20a%20JavaScript%20mechanism,scope%20is%20global%20or%20local.

***

[Closure](https://github.com/Daan-Zwarthoed/Blok-Tech-Daan-Zwarthoed/wiki/Closure)