## Hoofdstuk 18 HTTP and forms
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

[Markdown](https://github.com/Daan-Zwarthoed/Blok-Tech-Daan-Zwarthoed/wiki/markdown-sammenvatting)