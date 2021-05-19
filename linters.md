## Linter

### Wat is een linter?
Linters helpen jou met het voorkomen van errors in vooral jou javascript code. Ze zoeken naar dingen die jij over het hoofd kan zien zoals gemiste punt comma's, missende brackets of juist teveel brackets, functie's bedoeld voor array's op een string callen enzovoort. Het helpt je hierdoor veel errors te vangen en duidelijk te maken waar je wat fout doet. In de foto zie je nog een voorbeeld van een linter error
![Voorbeeld linter error](https://docs.google.com/drawings/d/e/2PACX-1vRfLkty6WchhWqTIHVriVnfpQcTQ-DlL4IxqVeO0FHMaZdvOv8w5Wf1Il6mlEw_KY8r3vPdTRgm7CUa/pub?w=641&h=172)

### Wat zijn de keuzes in linters?
Voor linters zijn er 2 populaire keuze's [jshint](https://marketplace.visualstudio.com/items?itemName=dbaeumer.jshint) met 1,9 miljoen installs en [ESLint](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint) met 14.5 miljoen installs. In [een artikel](https://www.testim.io/blog/eslint-vs-jshint/) dat ik online las kwam het erop neer dat ESLint over het algemeen betere error messages geeft dan jshint. Jshint heeft wel betere documentatie dan ESHint maar daar houden de voordelen wel op.

### ESlint
Ik heb gekozen voor ESLint omdat dit bij verre de meest gedownloade linter is. Daarnaast geeft het de makkelijkste error messages en ik ben er al aan gewend. Dus ik zie geen reden voor mij om over te stappen naar jshint.

## formatters

### Wat is een formatter?
Een formatter is een plugin die je kan installeren in je code editor om te helpen met verkeerde hoeveelheid tabjes, spaties of linebreaks in je code. Een formatter zet dan voor jou al je code zo overzichtelijk mogelijk neer om duidelijkheid en consistentie te creëren in jouw code.
![voorbeeld formatter](https://docs.google.com/drawings/d/e/2PACX-1vSfwqAOp_igUakNiLfbDKjsIAkHhE--mutU76bnbM7s5oNJfRqP8XdqyiCzDZi607dtSjKqu02yfXnY/pub?w=778&h=149)

### Keuzes in formatter
Voor een formatter zijn er 2 populaire keuzes [beautify](https://marketplace.visualstudio.com/items?itemName=HookyQR.beautify) met 6.7 miljoen installs en [prettier](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode) 12.6 miljoen installs. Wat is dan het verschil?<br>
De keuze tussen formatter zit hem in customizability. Aan de ene kant heb je prettier die erg simpel is. Je download het en het doet zijn taak en zorgt voor consistency in je project. Beautify is heel anders, beautify kan je namelijk erg customizen naar hoe jij het wilt hebben. Dus het is de afweging tussen consistent en simpel of meer customizing naar wat jij fijn vindt maar lastig en minder consistent. <br>

### prettier
Voor dit project heb ik gekozen voor prettier aangezien het net zoals ESLint de meest gedownloade formatter is. Daarnaast wil ik mijn code zo consistent mogelijk hebben en ik heb het nog niet nodig om mijn formatter te kunnen customizen. <br>
Wat wel een nadeel is aan prettier is dat het niet alle soorten files kan formatten, bijvoorbeeld pug files kan prettier niks mee dus hiervoor moet je aparte formatters downloaden.

### formatter-pug
Voor het formatten van mijn pug files heb ik [formatter-pug](https://marketplace.visualstudio.com/items?itemName=alexbabichev.formatter-pug). Dit zorgt ervoor dat ik mijn pug files kan formatten en scheelt veel tijd omdat je met pug files zonder clossing tags werkt het heel belangrijk is om de spacing van je files goed te hebben

[Build Tool](https://github.com/Daan-Zwarthoed/Blok-Tech-Daan-Zwarthoed/wiki/build)