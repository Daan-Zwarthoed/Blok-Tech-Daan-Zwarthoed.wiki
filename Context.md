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
Hier log je dus `this` in het object user en het geeft je het object ook terug. Je kan ook de context meegeven. Dat doe je met Call

#### Call

[Hoisting](https://github.com/Daan-Zwarthoed/Blok-Tech-Daan-Zwarthoed/wiki/Hoisting)
