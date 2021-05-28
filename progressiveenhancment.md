## Progressive enhancement
Progressive enhancement is een goede manier om jou code op te bouwen. Het houd in dat jij de basis vindt van wat mensen moeten kunnen doen met jouw site door de vraag te stellen. Wat is de main functie is van mijn site? Die basis maak je dan mogelijk met alleen HTML. Daarna maak je dat mooi met CSS en meer advanced dingen maak je dan met JS. (Als jouw site niet werkt zonder JS moet je dat dan aan het begin van de website weergeven.)

![Progressive enhancement cake ](https://cdn.shopify.com/s/files/1/0533/2089/files/partners_blog_progressive_enhancement_hero_e1db29d2-6a0e-4df9-8ed9-5888d27940e0.gif?v=1487161323)

Een goede manier om progressive enhancment te zien is als een taart. De HTML (links) is alleen de cake. Het werkt wel maar mooi en handig is het niet. Dan is er CSS (midden) dit maakt het mooier, makkelijker en zorgt dat alles er leuker uit ziet. Dan als laatste JS (rechts) dit zijn de meest advanced dingen. De finishing touches om het echt mooi te krijgen.

Hieronder zie je nog een voorbeeld van wat mooie progressive enhancment. Je kijkt hier dus elke keer of display flex gesupport is en zo ja dan gebruik je het. Dit is wel een extreme versie en zie je met dingen als display: flex; niet zo vaak. Maar is wel wat je in grote lijnen rekening mee moet houden.

@ supports (display: flex){
dit wordt toegepast als display:flex supported is
}

@supports not (display: flex){
dit wordt toegepast als display:flex niet supported is
}

@supports (display: flex) or (display:-moz- flex){
dit wordt toegepast als display:flex of display:-moz- flex supported is
}

### Bronnen

Tse, T. (2017, 15 februari). What is Progressive Enhancement and Why Should You Care? Geraadpleegd van https://www.shopify.com/partners/blog/what-is-progressive-enhancement-and-why-should-you-care

***

[Progressive Enhancment in mijn project](https://github.com/Daan-Zwarthoed/Blok-Tech-Daan-Zwarthoed/wiki/progressive-enhancment-in-my-project)