
# Standaard EJS code, methods en requests

Hieronder een paar standaard code, methods en complexere regels EJS met uitleg om een groter deel van de code te begrijpen.

## GET and POST requests
GET requests worden gebruikt voor het ophalen van gegevens van de server, terwijl POST requests worden gebruikt voor het verzenden van gegevens naar de server voor verwerking of opslag.

## Wat zijn routes in EJS 

Elke route is als een wegwijzer die vertelt wat er moet gebeuren wanneer iemand een bepaalde URL bezoekt. Het vertelt de server welke actie moet worden ondernomen wanneer een specifieke URL wordt aangevraagd. Bijvoorbeeld, als iemand naar de homepage van een website gaat, zou dat een route kunnen zijn die zegt: "Toon de startpagina". Als iemand naar een formulierpagina gaat, zou een andere route kunnen zeggen: "Laat het formulier zien". Routes zijn in feite de instructies die de server vertellen wat te doen wanneer een specifieke URL wordt bezocht.

***

De regel hieronder spreekt voor zich, je verteld de server voor stylesheets en andere assets om de resources in de public folder te gebruiken.
```js 
// Gebruik de map 'public' voor statische resources, zoals stylesheets, afbeeldingen en client-side JavaScript
app.use(express.static('public'))
```

De regel hieronder zegt dat wanneer iemand naar de hoofdpagina van de website gaat (de '/' betekent de hoofdpagina), de server een specifieke actie moet uitvoeren. De actie die moet worden uitgevoerd wordt beschreven in de functie die als tweede argument (parameter) wordt doorgegeven. Deze actie kan van alles zijn, zoals het tonen van een webpagina, het verwerken van gegevens of het uitvoeren van andere taken op de server.

```js
// Maak een GET route voor de index
app.get('/', function (request, response) {
```

