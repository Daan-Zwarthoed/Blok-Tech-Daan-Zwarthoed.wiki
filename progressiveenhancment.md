## Progressive enhancement
progressive enhancement betekent dat jij een soort basis maakt van wat mensen moeten kunnen doen met jouw site. Dat moet dan mogelijk zijn met alleen HTML. Daarna maak je dat mooi met CSS en meer advanced dingen maak je dan met JS.

![Progressive enhancement cake ](https://cdn.shopify.com/s/files/1/0533/2089/files/partners_blog_progressive_enhancement_hero_e1db29d2-6a0e-4df9-8ed9-5888d27940e0.gif?v=1487161323)

Als je HTML, CSS en JS zou zien als een taart komt dat er dus zo uit te zien. Links is dan HTML, midden CSS en rechts de JS.

Wat je dus moet doen is vinden wat de baseline van jouw site is en kan je dat zonder JS uitvoeren? Zo niet zorg dan dat je dit of wel mogelijk maakt of als dit ook niet mogelijk is een waarschuwing geeft als iemand met JS uit de site opent.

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

[Progressive Enhancment in mijn project](https://github.com/Daan-Zwarthoed/Blok-Tech-Daan-Zwarthoed/wiki/progressive-enhancment-in-my-project)