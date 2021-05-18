## Components

### Wat zijn components?
Components gebruiken komt erop neer dat inplaats van je css en je js in 1 bestand te doen je het verdeelt over verschillende bestanden. Dit kan je ook doen met je html waarin je gedeeltes van je html importeert naar een ander bestand om zo kleine stukjes herbruikbare html te maken.

### Waarom components?
Ten eerste is met components werken in grote projecten super handig aangezien het enorm helpt met overzicht houden. Stel je maar voor een project te hebben met meer dan 200 pagina's en daar 1 css en js file voor hebben. Je split je code dus op om overzicht te krijgen.<br>
Ten tweede zorgt het ervoor dat als je 2 stukken van je website erg op elkaar lijken je ctrl c + ctrl v kan doen en dus niet nog een keer die code hoeft te schrijven. Hierdoor scheelt het je veel errors en tijd.

### Waar gebruik ik components?
SCSS/CSS<br>
Ik heb in mijn app vooral gebruik gemaakt van components voor mijn CSS. Ik heb per pagina een eigen SCSS bestand die ik importeer naar 1 centraal CSS bestand die naar de server wordt toegestuurd.<br>
Pug<br>
Ik maak in mijn normale pagina's niet gebruik van components zoals je ziet in frameworks als Vue aangezien dat niet erg gesupport is in pug. Wat ik wel doe is extends gebruiken naar mijn index.pug om zo niet op elke pagina mijn header, footer, css en js neer te zetten.<br>
Javascript<br>
Ik heb in dit project zo weinig javascript geschreven dat ik het daar niet nodig voor had.<br>

## Mijn file systeem
![Voorbeeld van mijn file systeem](https://docs.google.com/drawings/d/e/2PACX-1vRowls-RKHQRTTFkCtetc04KUpr1OePv3r3xlTQnXfhN19MJ6QHEDqm2ylk0Ue6EexwY9vx4VSXa_9p/pub?w=208&h=721)


[Templating engine](https://github.com/Daan-Zwarthoed/Blok-Tech-Daan-Zwarthoed/wiki/templating)