## Progressive enhancement
Progressive enhancement is een goede manier om jou code op te bouwen. 
Het eerste wat je doet als jij je site met progressive enhancment wilt bouwen is aan jezelf vragen. Wat moet de gebruiker minimaal kunnen doen op mijn site? <br>
Die basis maak je dan mogelijk met alleen HTML. Daarna maak je dat mooi met CSS en meer advanced dingen maak je dan met client-side JS. (Als jouw site niet werkt zonder JS moet je dat dan aan het begin van de website weergeven.)

Belangrijk om te realiseren is dat je alleen geen client-side javascript kan gebruiken. Met een [templating engine](https://medium.com/@BuildMySite1/javascript-templating-what-is-templating-7ff49d97db6b) en server-side javascript kan je veel dingen die je met client-side javascript kan doen ook nog steeds mogelijk maken. Aangezien het voor server-side javascript niet uitmaakt of de gebruiker geen javascript kan gebruiken. Het verschil tussen server en client-side javascript kan je [hier](https://www.bbc.co.uk/bitesize/guides/znkqn39/revision/3#:~:text=Client%2Dside%20and%20server%2Dside%20are%20sometimes%20referred%20to%20as,and%20source%20code%20is%20stored.) meer over lezen.

![Progressive enhancement cake ](https://cdn.shopify.com/s/files/1/0533/2089/files/partners_blog_progressive_enhancement_hero_e1db29d2-6a0e-4df9-8ed9-5888d27940e0.gif?v=1487161323)

Een goede manier om progressive enhancement te zien is als een taart. De HTML (links) is alleen de cake. Het werkt wel maar mooi en handig is het niet. Dan is er CSS (midden) dit maakt het mooier, makkelijker en zorgt dat alles er leuker uit ziet. Dan als laatste JS (rechts) dit zijn de meest advanced dingen. De finishing touches om het echt mooi te krijgen.

### Waarom progressive enhancement?
Waarom zou je dan je app bruikbaar moeten maken voor alleen maar HTML? Dit doe je voor 2 doelgroepen. De eerste zijn mensen met oude browsers die geen javascript of css supporten. Daarnaast heb je nog sommige mensen die hun javascript uit zetten voor veiligheid, minder advertentie's en minder RAM gebruik (lees [hier](https://nl.phhsnews.com/what-is-noscript-and-should-you-use-it-to-disable-javascript2574#:~:text=Sommige%20websites%20bieden%20zelfs%20geen,oude%20versie%20van%20de%20pagina.) meer).

Het is belangrijk om te zorgen dat je site voor iedereen bruikbaar is (meer mensen, meer geld), dus ook voor de mensen zonder css/js. Daarnaast is progressive enhancement een hele goeie manier om je site bruikbaar te maken voor mensen zonder css/js. Aangezien je begint bij de basics en dan opbouwt naar meer en meer advanced stuff. Dat is een stuk makkelijker dan van groot naar klein werken. Denk maar aan het maken van een app desktop first en dan proberen terug te schalen naar telefoon. Dat is net zoals bij progressive enhancement veel moeilijker te realiseren dan van klein naar groot te gaan.

### Progressive enhancement in mijn project
![Progressive enhancement in mijn project](https://docs.google.com/drawings/d/e/2PACX-1vQ8anh5_kh6wy3OdXYyGY6dT24U5fpa5uutSpMOLvhZr4P8utUOK6baokp2Ir6RX3vcyr1tZMcgrGBh/pub?w=1552&h=924)

#### Alleen HTML (Links)
Bij mij was het belangrijkste dat ik in mijn site moest kunnen doen het filteren van gebruikers en die kunnen weergeven. Dit kan je dus ook doen met alleen HTML. Het ziet er heel lelijk uit, maar het is wel mogelijk om het zonder css en javascript te doen.

#### HTML en CSS (Midden)
Het belangrijkste van de site kan je nog steeds doen. CSS helpt hier alleen met de site er mooier uit laten zien, het meer gestructureerd maken en duidelijk maken wat van je verwacht wordt.

#### Met JS (Rechts)
Client-side javascript doet op mijn side maar een ding: <br>
Het zorgt er alleen maar voor dat de nog geen filter fixed maakt aan de onderkant van de pagina als je scrolled en je geen filters hebt. Dit is niet verplicht, maar helpt de gebruiker eraan te herinneren om wel filters in te stellen aangezien dat het zoeken stukken makkelijker maakt.<br>
Dit is dus alleen maar de icing on the cake van mijn site.

### Bronnen

Client-side and server-side scripts - Web pages and web apps - GCSE Computer Science Revision. (2021). BBC Bitesize. https://www.bbc.co.uk/bitesize/guides/znkqn39/revision/3#:%7E:text=Client%2Dside%20and%20server%2Dside%20are%20sometimes%20referred%20to%20as,and%20source%20code%20is%20stored.

Tate, D. (2018, 13 maart). JavaScript Templating: What is Templating? - Darlene Tate. Medium. https://medium.com/@BuildMySite1/javascript-templating-what-is-templating-7ff49d97db6b

Tse, T. (2017, 15 februari). What is Progressive Enhancement and Why Should You Care? Geraadpleegd van https://www.shopify.com/partners/blog/what-is-progressive-enhancement-and-why-should-you-care

Wat is NoScript en zou u het moeten gebruiken om JavaScript uit te schakelen? (2020). nl.phhsnews.com. https://nl.phhsnews.com/what-is-noscript-and-should-you-use-it-to-disable-javascript2574#:%7E:text=Sommige%20websites%20bieden%20zelfs%20geen,oude%20versie%20van%20de%20pagina.

***

[Scope](https://github.com/Daan-Zwarthoed/Blok-Tech-Daan-Zwarthoed/wiki/Scope)