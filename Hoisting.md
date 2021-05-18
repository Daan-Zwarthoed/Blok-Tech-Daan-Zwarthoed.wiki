## Hoisting
Hoisting betekent dat je een variable aanmaakt en die meteen een global scope geeft ook al maak je hem aan in een functie. Bijvoorbeeld:

function hoist() {<br>
&nbsp;&nbsp;&nbsp;a = 20;<br>
&nbsp;&nbsp;&nbsp;var b = 100;<br>
}<br>
hoist();<br>
console.log(a);<br>
console.log(b);<br>

A logt hier wel en b logt hier niet. De code maakt hier a aan als een global variable terwijl b een local variable is. a wordt dus gehoist

Een ander voorbeeld van hoisting is:<br>
console.log(naam);<br>
var naam = "Daan";

Dit geeft undefined. Het ding is is dat de var naam al wel bestaat het heeft alleen nog gewoon geen value. De code leest dit als:<br>
var naam;<br>
console.log(naam);<br>
naam = "Daan";

Met let, const en functions werkt dit niet zo, zij lezen het gewoon zoals het bovenste voorbeeld. Dit is nog een reden waarom ik in mijn project let en const gebruik om te voorkomen dat ik perongeluk iets hoist en er wel voor zorg dat ik gewoon eerst mijn variable aanmaak voordat ik ze gebruik.

[Closure](https://github.com/Daan-Zwarthoed/Blok-Tech-Daan-Zwarthoed/wiki/Closure)