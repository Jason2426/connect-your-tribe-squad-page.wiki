
# Standaard EJS code, methods en requests

Hieronder een paar EJS requests, methods en wat standaard regels EJS met uitleg om een groter deel van de code te begrijpen.

## GET and POST requests
GET requests worden gebruikt voor het ophalen van gegevens van de server, terwijl POST requests worden gebruikt voor het verzenden van gegevens naar de server voor verwerking of opslag.

## Wat zijn routes in EJS 

Elke route is als een wegwijzer die vertelt wat er moet gebeuren wanneer iemand een bepaalde URL bezoekt. Het vertelt de server welke actie moet worden ondernomen wanneer een specifieke URL wordt aangevraagd. Bijvoorbeeld, als iemand naar de homepage van een website gaat, zou dat een route kunnen zijn die zegt: "Toon de startpagina". Als iemand naar een formulierpagina gaat, zou een andere route kunnen zeggen: "Laat het formulier zien". Routes zijn in feite de instructies die de server vertellen wat te doen wanneer een specifieke URL wordt bezocht.

***

De regel hieronder spreekt voor zich, je verteld de server om voor stylesheets, assets en resources de public folder te gebruiken.
```js 
// Gebruik de map 'public' voor statische resources, zoals stylesheets, afbeeldingen en client-side JavaScript
app.use(express.static('public'))
```

***

De regel hieronder zegt dat wanneer iemand naar de hoofdpagina van de website gaat (de '/' betekent de hoofdpagina), de server een specifieke actie moet uitvoeren. De actie die moet worden uitgevoerd wordt beschreven in de functie die als tweede argument (parameter) wordt doorgegeven. Deze actie kan van alles zijn, zoals het tonen van een webpagina, het verwerken van gegevens of het uitvoeren van andere taken op de server.

```js
// Maak een GET route voor de index
app.get('/', function (request, response) {
```

***

De regel hieronder vertelt de server wat te doen als er een verzoek binnenkomt op een specifieke URL, waarbij ":id" staat voor een uniek identificatienummer. Het gaat om een POST-request, wat betekent dat het wordt gebruikt om informatie vanuit een formulier naar de server te sturen. Dus wanneer een gebruiker op een knop "like" of "unlike" klikt voor een bepaald item met een bepaald ID, zal deze regel vertellen aan de server om de juiste actie uit te voeren, zoals het bijwerken van de "like" of "unlike" status van dat item.

```js
//Post als er een verzoek binnekomt op een specifieke URL.
app.post('/:id/like-or-unlike', function (request, response) {
```

***

## Vragenlijst eigen antwoord / uitleg 

k kan uitleggen wat Node.js is en waarvoor het gebruikt wordt

Ik weet wat het doel van package.json is en heb hier aanpassingen ingemaakt

Ik heb met npm packages geïnstalleerd en gebruikt in het bestand server.js

Ik kan met commando’s in de terminal een Node.js project stoppen en starten

Ik weet waarom ik mijn Node.js project regelmatig moet herstarten en kan dit uitleggen

Ik heb een strategie voor debuggen inNode.js

Ik kan uitleggen wat Express.js doet en waarom het nodig is om met Node.js een website te bouwen

Ik weet wat routes zijn en kan zelf een nieuwe route aanmaken

Ik weet wat request en response argumenten zijn in een functie voor het laden van data

Ik heb gebruik gemaakt van een request parameter om specifieke data te laden

Ik kan uitleggen waarom de instelling express.urlencoded toegevoegd moet worden in het server.js file

Ik kan uitleggen wat EJS doet en waarom het nodig is om met Express.js een website te maken

Ik weet hoe ik data naar EJS verstuur om dit te gebruiken bij het renderen van een pagina

Ik heb een nieuwe route gemaakt en nieuwe data meegegeven aan een EJS file

Ik weet waar een foreach loop voor gebruikt wordt en pas het toe in een EJS file om HTML te renderen

Ik kan in EJS een controle maken waarmee de avatar niet getoond wordt als deze niet in [whois.fdnd.nl](http://whois.fdnd.nl/) is ingevuld

Ik heb een strategie voor debuggen in EJS

Ik kan data fetchen uit een REST API

Ik snap het verschil tussen HTTP_REQUESTS van het type GET, POST en PATCH

Ik kan data uit een REST API filteren of sorteren

Ik weet wat .then doet in de functie voor het laden van data

Ik weet wat het doel is van een try/catch block en kan het gebruiken bij het parsen van JSON

Ik kan met een formulier data naar de server POST-en en gebruiken bij het renderen van een pagina

Ik kan formulier data die is ge-POST opslaan in een array op de server en gebruiken bij het renderen van een pagina

Ik kan formulier data die is ge-POST door middle van een PATCH HTTP_REQUEST opslaan in de REST API