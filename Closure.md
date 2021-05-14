## Closure
Closure houd in dat een innerFunctie gebruikt maakt van de value's van een outerFunctie. 

function makeFunc() {<br>
  var name = "Mozilla";<br>
  function displayName() {<br>
    console.log(name);<br>
  }<br>
  return displayName;<br>
}<br>
var myFunc = makeFunc();<br>
myFunc();

function makeFunc1() {<br>
  var name = "Mozilla";<br>
  function displayName1() {<br>
    console.log(name);<br>
  }<br>
  displayName1();<br>
}<br>
makeFunc1();<br>