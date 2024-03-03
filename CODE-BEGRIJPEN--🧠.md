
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

**Ik kan uitleggen wat Node.js is en waarvoor het gebruikt wordt**

Node.js is een omgeving die het mogelijk maakt om JavaScript code buiten de webbrowser uit te voeren, dus op servers. 

**Ik weet wat het doel van package.json is en heb hier aanpassingen ingemaakt**

Het doel van het package.json-bestand in een Node.js-omgeving is om belangrijke projectinformatie, zoals naam, versie en afhankelijkheden (dependencies), te bevatten. Het helpt ontwikkelaars bij het beheren van externe modules die nodig zijn voor het project, evenals het automatiseren van taken zoals het starten van de server en het uitvoeren van tests.

**Ik weet waarom ik mijn Node.js project regelmatig moet herstarten en kan dit uitleggen**

Kortom, het regelmatig herstarten van een Node.js-server helpt bij het voorkomen van geheugenlekken, het toepassen van wijzigingen in de code en afhankelijkheden, het verbeteren van de prestaties en het oplossen van problemen die zich kunnen voordoen tijdens de uitvoering van de server.

**Ik kan uitleggen wat Express.js doet en waarom het nodig is om met Node.js een website te bouwen**

Express.js is een framework voor NodeJS, wat betekent dat het een set van hulpmiddelen en functies biedt om het bouwen van webapplicaties in NodeJS makkelijker te maken. Nodig als je dynamische html paginas te maken. Het MOET niet dus je kan ook een node site bouwen zonder ejs. 
Met EJS kun je opgehaalde info in de html laten zien <% >

**Ik weet wat routes zijn en kan zelf een nieuwe route aanmaken**

Met routes kun je de gebruiker doorverwijzen naar een andere pagina doormiddel van bijvoorbeeld een functie.

**Ik weet wat request en response argumenten zijn in een functie voor het laden van data**

"request" ontvangt het verzoek van de client, terwijl "response" wordt gebruikt om een antwoord naar de client te sturen.

**Ik kan uitleggen waarom de instelling express.urlencoded toegevoegd moet worden in het server.js file**

De optie extended: true maakt het mogelijk om complexe objecten als waarden te parseren.

**Ik kan uitleggen wat EJS doet en waarom het nodig is om met Express.js een website te maken**

EJS is nodig om dynamische en interactieve webpagina's te maken in combinatie met Express.js, waardoor ontwikkelaars flexibel en efficiënt webapplicaties kunnen bouwen met Node.js.

**Ik heb een strategie voor debuggen in EJS**

ejs.render(template, data, (err, html) => {
  if (err) {
    console.error(err);
  } else {
    console.log(html); // Gegenereerde HTML-output
  }
});

**Ik snap het verschil tussen HTTP_REQUESTS van het type GET, POST en PATCH**

GET: Gebruikt om gegevens van een server op te halen.
POST: Gebruikt om gegevens naar een server te verzenden voor verwerking.
PATCH: Gebruikt om gedeeltelijke updates van een bron op de server aan te vragen.

Ik weet wat het doel is van een try/catch block en kan het gebruiken bij het parsen van JSON

Ik kan met een formulier data naar de server POST-en en gebruiken bij het renderen van een pagina

Ik kan formulier data die is ge-POST opslaan in een array op de server en gebruiken bij het renderen van een pagina

Ik kan formulier data die is ge-POST door middle van een PATCH HTTP_REQUEST opslaan in de REST API