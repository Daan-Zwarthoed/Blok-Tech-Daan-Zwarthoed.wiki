## Closure
Closure houd in dat een innerFunctie gebruikt maakt van de value's van een outerFunctie. 

function makeFunc() {<br>
&nbsp;&nbsp;var name = "Mozilla";<br>
&nbsp;&nbsp;function displayName() {<br>
&nbsp;&nbsp;&nbsp;&nbsp;console.log(name);<br>
&nbsp;&nbsp;}<br>
&nbsp;&nbsp;return displayName;<br>
}<br>
var myFunc = makeFunc();<br>
myFunc();

I-I

function makeFunc1() {<br>
&nbsp;&nbsp;var name = "Mozilla";<br>
&nbsp;&nbsp;function displayName1() {<br>
&nbsp;&nbsp;&nbsp;&nbsp;console.log(name);<br>
&nbsp;&nbsp;}<br>
&nbsp;&nbsp;displayName1();<br>
}<br>
makeFunc1();

Deze 2 functie's doen hetzelfde alleen bij de eerste krijg je de inner functie eerst in een variable. Dit is een refrence naar de omgeving waar de functie inzat. myFunc staat dus los van de functie displayname nu. Dus als je nu wat eraan zou meesturen verandert dat de functie niet meer. Een voorbeeld hiervan is:<br>

function makeAdder(x) {<br>
&nbsp;&nbsp;return function(y) {<br>
&nbsp;&nbsp;&nbsp;&nbsp;return x + y;<br>
&nbsp;&nbsp;};<br>
}<br>
var add5 = makeAdder(5);<br>
var add10 = makeAdder(10);<br>
console.log(add5(2));  // 7<br>
console.log(add10(2)); // 12<br>

Dit is voor mijn project veel te advanced om nodig te hebben dus dit gebruik ik daarom ook niet

[H4: Data Structures Objects and arrays](https://github.com/Daan-Zwarthoed/Blok-Tech-Daan-Zwarthoed/wiki/H4:-Data-Structures-Objects-and-arrays)