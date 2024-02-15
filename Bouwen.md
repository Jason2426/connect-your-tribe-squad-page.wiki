> In de bouwfase werken alle teamleden een ander idee uit met Node en JSON.

## Bouwen PlanVanAanpak
Ik wil graag een aantal nieuwe technieken, animaties en nog meer leuke dingen zoals een Custom Dot Cursor, Text Animaties en Scroll Driven Animations als ik daar aan toe kom. Ik zal beginnen met het maken van de memberspage waar ieder squadlid op komt te staan en ik de filter functie zal implementeren. Omdat we gekozen hebben voor het maken van een sidebar zal ik Javascript moeten gebruiken om het te voorschijn te krijgen, dit is bijna hetzelfde principe als een hamburger menu maar dan met een andere X waarde. Ik zal ook voor alle aankomende projecten Mobile First beginnen. 

Waar ik op moet en zal letten tijdens het bouwen van dit project is het geven van vaste waardes (widths, heights of paddings) aan elementen dit heb ik de vorige projecten alleen maar gedaan maar het is veel beter als ik dit niet doe of zo weinig mogelijk zodat de layout niet inflexibel word en ik veel breakpoints & styling moet gaan toevoegen om de layout weer netjes te krijgen.  

***

## Responsive Website 📱 💻 
Aan de hand van de browser inspector heb ik de one col layout (Mobiel) als eerst gemaakt en dit is de laatste tijd een gewoonte geworden. Daarna heb ik het scherm steeds wat breder gemaakt in de browser inspector en styling toegevoegd wanneer nodig aan de hand van breakpoints met de ``` @media (min-width)``` query. Ik heb geprobeerd om zo weinig mogelijk vaste waardes zoals px's en em's te gebruiken in de plaats daarvan heb ik geprobeerd percentages als waarde te geven zodat de layout flexibel en toegankelijk blijft. 

***

## Data squad ophalen en op het scherm laten zien

Data ophalen, filter allen de mensen van squad 4 en sorteer op naam A-Z.

```js

// Maak een GET route voor de index
app.get('/', function (request, response) {
  // Haal alle personen uit de WHOIS API op
  fetchJson(apiUrl + '/person/?filter={"squad_id":"4"}&sort=name').then((apiData) => {
    // apiData bevat gegevens van alle personen uit SQUAD 4 en gesorteerd op naam
    // Je zou dat hier kunnen filteren, sorteren, of zelfs aanpassen, voordat je het doorgeeft aan de view

    // Render index.ejs uit de views map en geef de opgehaalde data mee als variabele, genaamd persons
    response.render('index', {persons: apiData.data, squads: squadData.data})
  })
})
```
Gefilterde en gesoorteerde data op het scherm laten zien met EJS
```js
 <section class="students">
    <% persons.forEach(person=> { %>
      <article class="student">
        <img src="<% if (person.avatar) { %>
                <%= person.avatar %>
              <% } else { %>
                /images/profile-img.jpeg
          <% } %>" alt="Avatar of student" class="img-student">
        <p>
          <%= person.name %>
        <p>
      </article>
    <% }) %>
  </section>
```

***

## Mijn eerste CSS Scroll Driven Animation 

## Bronnen 🔗 

[Binding, Functions and Control Flow Article](https://studygroup.moralis.io/t/binding-functions-and-control-flow-reading-assignment/3069/2289)

[Custom properties in JS ](https://heydonworks.com/article/offloading-javascript-with-custom-properties/)

[CodePen - Scroll Driven Animation Example](https://codepen.io/argyleink/pen/RwvOmvY?editors=1100)

[Filter Rules ](https://docs.directus.io/reference/filter-rules.html)

[CSS layers](https://css-tricks.com/css-cascade-layers/)



