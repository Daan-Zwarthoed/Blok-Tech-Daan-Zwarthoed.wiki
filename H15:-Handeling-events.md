## Hoofdstuk 15 Handeling events

Event handlers reageren zodra het gekozen event gebeurt. Dit kan je doen op de window of op specifieke elementen in de DOM.
In HTML kan je ook onclick toevoegen aan een element maar dat kan je maar 1 keer doen per element. met addEventListener kan je er zoveel doen als je wilt. 
Een handige hiervan is ook de target van de event om te zien op welk element er is geklikt.
Elke event die triggered geeft een event object mee waarin informatie staat over dat event. Zoals de type, coordinaten van het event enzovoort
event.stopPropagation() stopt het event van verder gaan
event.preventDefault() stopt de default dingen die een bepaald event doet. Submit refreshed bijvoorbeeld de pagina.
event scripts wachten op alle andere code die aan het runnen is om klaar te zijn om aan de beurt te komen. Dus zorg dat je niet een lange loop hebt die veel tijd kost anders wordt je site erg langzaam

textarea.addEventListener("input", () => {<br>
&nbsp; clearTimeout(timeout);<br>
&nbsp; timeout = setTimeout(() => console.log("Typed!"), 500);<br>
});<br>
Deze code zorgt ervoor dat de log alleen maar gebeurt als de gebruiker een pauze neemt van typen

[H18: HTTP and forms](https://github.com/Daan-Zwarthoed/Blok-Tech-Daan-Zwarthoed/wiki/H18:-HTTP-and-forms)