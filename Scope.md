## Scope
Scope wanneer je aan het coderen houd is de ruimte waar je bijvoorbeeld een variable kan gebruiken. Een simpel voorbeeld hiervan zie je vaak in javascript.

var naam = "Daan";<br>
function logNaam(){<br>
&nbsp;&nbsp;&nbsp;console.log(naam);<br>
}<br>
logNaam();<br>

function defineNaam(){<br>
&nbsp;&nbsp;&nbsp;var naam = "Daan"';<br>
}<br>
function logNaam(){<br>
&nbsp;&nbsp;&nbsp;console.log(naam);<br>
}<br>
defineNaam();<br>
logNaam();<br>

De eerste functie logt Daan en de tweede logt undefined. Dit komt door scope. In de tweede functie wordt er een variable aangemaakt in een functie. Als je dat doet dan is die variable ook alleen maar te gebruiken in die functie. Die functie is dan de scope

### Var en let
Var en let zijn allebei manieren om een variable te declareren maar zijn net wat anders als je kijkt naar scope. Var werkt in de scope van functies. En let werkt nog in de scope van blocks. Hier een voorbeeld van:

var check = true;<br>
function logNaam(){<br>
&nbsp;&nbsp;&nbsp;if check {<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;var naam1 = "Daan";<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;let naam2 = "Tim";<br>
&nbsp;&nbsp;&nbsp;}<br>
&nbsp;&nbsp;&nbsp;console.log("naam1", naam1);<br>
&nbsp;&nbsp;&nbsp;console.log("naam2", naam2);<br>
}<br>
logNaam();<br>

Dit logt naam1 Daan en naam2 undefined. Dit komt doordat let gescoped is op een blok dus tussen {} terwijl var gescoped is op de functie. Ik gebruik in mijn code let aangezien dit preciezer is dan var en dus zorgt voor minder errors voor mij.

### Gebruik van scope in mijn code
#### Waar?
Ik maak gebruik van scope vooral voor mijn css. Aangezien ik in mijn project veel werk met componenten en daarvoor allemaal andere css files heb wil ik graag gebruik maken van scopes om te zorgen dat mijn css voor de ene component niet op een andere wordt gebruikt. Hiervoor heb ik dus gebruik gemaakt voor de scopes.

#### Hoe?
Ik heb elke component in de html een class gegeven die de hele component omringd. Die class roep ik in mijn scss aan en daarin schrijf ik dan de scss voor mijn component. Dit zorgt ervoor dat de code die dus in die class staat gescoped is op de bijbehorende component.

[Context](https://github.com/Daan-Zwarthoed/Blok-Tech-Daan-Zwarthoed/wiki/Context)

