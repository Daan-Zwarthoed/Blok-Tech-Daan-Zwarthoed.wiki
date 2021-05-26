## Context

### Wat is context?
Context lijkt heel erg op [scope](https://github.com/Daan-Zwarthoed/Blok-Tech-Daan-Zwarthoed/wiki/Scope). Scope is de variablen die een variabel/functie kan zien. Context is hetzelfde alleen werkt het inplaats van met functies werkt context met objecten. 
Context is de omgeving waarin code dus word aangeroepen. Op een is de eerste context ofwel object waar alles inzit het window object. Op deze window call je functies zet je globale variablen enzovoort.

### Hoe ziet context er dan uit in je code?
Context kan je bereiken in je code door `this` te gebruiken. Als je `this` called op een plek zal dat een object geven met daarin de context van waar je het hebt gecalled (mits je `this` niet zelf hebt meegegeven). Die context waarin je het hebt gecalled of waarmee je de functie called heet de execution context. Hier een voorbeeld:
```
var user = {
  naam: "Daan",
  age: "19",
  logUser: function () {
    console.log(this); // Logt { naam: 'Daan', age: '19', logUser: [Function: logUser] }
  },
};
user.logUser();
```
Hier log je dus `this` in het object user en het geeft je het object ook terug. Je kan ook de context meegeven. Dat doe je met call, apply en bind

#### Call
```
function logUser() {
  console.log(this); // { naam: 'Daan', age: '19' }
}

var user = {
  naam: "Daan",
  age: "19",
};

logUser.call(user); 
```

#### apply
Apply en call doen beide precies hetzelfde op 1 ding na. Als je bij apply voor de functie parameters een array meestuurd zal hij deze automatisch splitten in de aparte parameters inplaats van gewoon de array meesturen zoals je in het voorbeeld kan zien:
```
function logUser(height, eyeColor) {
  console.log(this);
  console.log(height);
  console.log(eyeColor);
}

var user = {
  naam: "Daan",
  age: "19",
};

logUser.call(user, [175, "blue"]); 
// dit logt 
// { naam: 'Daan', age: '19' }
// [ 175, 'blue' ]
// undefined

logUser.apply(user, [175, "blue"]);
// dit logt
// { naam: 'Daan', age: '19' }
// 175
// blue

```

#### bind
Wat bind anders doet dan call en apply is dat het een kopie maakt van de functie waarop je het called en bind aan de this daarin jou meegegeven object. Bind gebruik je dus als je niet meteen de functie wilt callen wat call en apply wel doen. Maar er eerst een kopie van wil maken. Later kunnen we dan nog andere parameters meegeven aan deze nieuw gemaakte functie. Hier een voorbeeld:
 ```
function logUser(height, eyeColor) {
  console.log(this);
  console.log(height);
  console.log(eyeColor);
}

var user = {
  naam: "Daan",
  age: "19",
};

var daanUserFunction = logUser.bind(user);

daanUserFunction(175, "blue");
// dit logt
// { naam: 'Daan', age: '19' }
// 175
// blue
```

### Types van execution context 
#### Global execution context (GEC)
Dit is de grootste context. Waar ik het in het begin over had en bij browsers is dit de window. Alle code die niet al in een object zit zit in de GEC. Hiervan kan er ook maar 1 zijn.

#### Functional execution context (FEC)
Dit is alle code binnen elke functie. Aangezien je ook meerder functies kan hebben kan je ook meerdere FEC hebben. Zodra je de functie called wordt er een eigen context voor aangemaakt. Elke FEC heeft wel acces tot de GEC net zoals met scope.

#### Eval functional execution context
Eval is een eigen functie die bepaalde berekeningen voor jou kan doen. Het heeft hierdoor een eigen scope. Belangrijk om te weten is dat je eval nooit moet gebruiken aangezien het gebruikt kan worden om jouw site te hacken.

### Bronnen

https://blog.bitsrc.io/understanding-execution-context-and-execution-stack-in-javascript-1c9ea8642dd0

https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/eval

https://github.com/samanthavz/project-tech/wiki/Context

https://press.rebus.community/programmingfundamentals/chapter/scope/

[Hoisting](https://github.com/Daan-Zwarthoed/Blok-Tech-Daan-Zwarthoed/wiki/Hoisting)
