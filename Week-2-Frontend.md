## Hoofdstuk 15 Handeling events

Event handlers reageren zodra het gekozen event gebeurt. Dit kan je doen op de window of op specifieke elementen in de DOM.
In HTML kan je ook onclick toevoegen aan een element maar dat kan je maar 1 keer doen per element. met addEventListener kan je er zoveel doen als je wilt. 
Een handige hiervan is ook de target van de event om te zien op welk element er is geklikt.
Elke event die triggered geeft een event object mee waarin informatie staat over dat event. Zoals de type, coordinaten van het event enzovoort
event.stopPropagation() stopt het event van verder gaan
event.preventDefault() stopt de default dingen die een bepaald event doet. Submit refreshed bijvoorbeeld de pagina.
event scripts wachten op alle andere code die aan het runnen is om klaar te zijn om aan de beurt te komen. Dus zorg dat je niet een lange loop hebt die veel tijd kost anders wordt je site erg langzaam

textarea.addEventListener("input", () => {
    clearTimeout(timeout);
    timeout = setTimeout(() => console.log("Typed!"), 500);
  });
Deze code zorgt ervoor dat de log alleen maar gebeurt als de gebruiker een pauze neemt van typen

## HTTP and forms
GET /18_http.html HTTP/1.1
Het eerste word is de method een paar common methods zijn:
GET, DELETE, PUT en POST

Het tweede gedeelte is de resource, Dit is de file die je wilt hebben op die server

Daarna komt de versie van de HTTP

Een response daarop kan er zo uitzien
HTTP/1.1 200 OK
Eerst de versie
Dan de code 
En dan de string voor mensen om te lezen

Als de code start met een 2 is het gelukt, met een 4 is er een error en 5 betekent dat er iets op de server is foutgegaan en dat de request niet fout zit

encodeURIComponent("Yes?") en decodeURIComponent("Yes%3F") kan je gebruiken om tekst in de URL zo te maken dat het niet de URL breekt.

met fetch kan je HTTP requests maken met javascript
fetch("example/data.txt").then(response => {
  console.log(response.status);
});
zo ziet een fetch request eruit. Het argument van fetch is de URL waar de request heen moet. Als er geen http in staat vraagt hij het op aan een file in jou servers

Access-Control-Allow-Origin: *
Dit zorgt ervoor dat het oke is dat de browser HTTP request maakt naar een ander domain

als je op een form element .elements called kan je met de naam die je aan een inputfield geeft de value van elk field krijgen

localStorage slaat informatie op in de pagina van de gebruiker en overleeft page refreshes. Niet hard refresh.

localStorage.setItem("username", "marijn");
console.log(localStorage.getItem("username"));
localStorage.removeItem("username");

Zo kan je localStorage gebruiken. sessionStorage doet hetzelfde maar dan met de hele browser
