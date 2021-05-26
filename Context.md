## Context

### Wat is context?
Context lijkt heel erg op [scope](https://github.com/Daan-Zwarthoed/Blok-Tech-Daan-Zwarthoed/wiki/Scope). Scope is de variablen die een variabel/functie kan zien. Context is hetzelfde alleen werkt het inplaats van met functies werkt context met objecten. 
Context is de omgeving waarin code dus word aangeroepen. Op een is de eerste context ofwel object waar alles inzit het window object. Op deze window call je functies zet je globale variablen enzovoort.

### Hoe ziet context er dan uit in je code?
Context kan je bereiken in je code door `this` te gebruiken. Als je `this` called op een plek zal dat een object geven met daarin de context van waar je het hebt gecalled. Hier een voorbeeld:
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

[Hoisting](https://github.com/Daan-Zwarthoed/Blok-Tech-Daan-Zwarthoed/wiki/Hoisting)
