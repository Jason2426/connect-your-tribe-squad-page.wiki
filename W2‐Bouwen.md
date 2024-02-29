## Squadpage 2.0 

Het begin van de week was nogmaals erg vaag voor mij zoals ik al zei en werken in squads is nog steeds niet iets wat ik leuk vind om te doen omdat iedereens motivatie anders en niet gelijk is. Maar we zijn dus verder gegaan met de HTML&CSS die Lisa voor de vakantie al had geschreven en zijn we begonnen met het implementeren van een zoekfunctie en het maken van een like button knop aan de hand van EJS met een post method. Abeer had voor haar eigen squadpage al een dynamisch werkende zoekfunctie gebouwd en die hebben we voor de gezamenlijke squadpage ook kunnen implementeren. 

Bij het bouwen heb ik wat meer tijd proberen te besteden aan het begrijpen van de EJS code. 

***

## Extra Server JS code

```js 
app.use(express.urlencoded({extended: true}))
```

1. app.use() is een methode in Express.js die wordt gebruikt om zogenaamde "middleware"-functies te monteren.

2. express.urlencoded({extended: true}) is een middleware die wordt geleverd door het Express.js-framework. Deze middleware wordt gebruikt om binnenkomende verzoeklichamen te parseren die zijn gecodeerd in URL-gecodeerd formaat. Het parseert de lichamen van binnenkomende verzoeken en maakt deze beschikbaar onder req.body.

3. {extended: true} is een optie die wordt doorgegeven aan de express.urlencoded()-middleware. Wanneer extended is ingesteld op true, kunnen waarden van elk type worden doorgegeven. Wanneer het is ingesteld op false, kunnen de waarden alleen strings of arrays zijn.

Samengevat, deze regel code stelt middleware in je Express.js-toepassing op om binnenkomende URL-gecodeerde formuliergegevens te parseren en deze toegankelijk te maken via req.body. De optie extended: true maakt het mogelijk om complexe objecten als waarden te parseren.

***

## Wat zijn middelware functies? 

Middleware functies in EJS (Embedded JavaScript) zijn stukjes code die tussen het verzoek van een client en de uiteindelijke verwerking door de server worden uitgevoerd. Ze worden gebruikt om verschillende taken uit te voeren, zoals het manipuleren van gegevens, authenticatie controleren, of het aanpassen van het verzoek voordat het naar de route-handler gaat.

***

## POST Data opdracht 

Voor de POST Data opdracht hebben we als squad gekozen om een like button te maken, de door mij geschreven code is hieronder te zien. De reden dat ik een form gebruik is omdat er gebruikersdata verzameld moet worden en een form maakt dit mogelijk! Daarnaast moeten we ook weten welk squadlid de gebruiker heeft geliked dus sturen we de ID ook mee van de geklikte squadlid. Daarna heb ik een if statement geschreven om het lege hartje als SVG op het scherm te krijgen en als er op geklikt word komt het gevulde hartje te voorschijn. Het hartje staat tussen een button element omdat er op geklikt moet kunnen worden. De button heeft een type submit zodat er iets (data) verstuurd kan worden, de naam en value zijn aan elkaar verbonden als de formdata is verstuurd.

> EJS in HTML
```ejs
          <form method="POST" action="/<%=person.id %>">
              <% if (person.custom.like) { %> <button type="submit" name="action" value="unliked">
                  <svg width="50px" height="50px" viewBox="0 0 24 24" xmlns="http://www.w3.org/2000/svg">
                    <path
                      d="M2 9.1371C2 14 6.01943 16.5914 8.96173 18.9109C10 19.7294 11 20.5 12 20.5C13 20.5 14 19.7294 15.0383 18.9109C17.9806 16.5914 22 14 22 9.1371C22 4.27416 16.4998 0.825464 12 5.50063C7.50016 0.825464 2 4.27416 2 9.1371Z"
                      fill="#C3DBF3" />
                  </svg>
                </button>
                <% } else { %>
                  <button type="submit" name="action" value="liked">
                    <svg width="50px" height="50px" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg">
                      <path
                        d="M8.96173 18.9109L9.42605 18.3219L8.96173 18.9109ZM12 5.50063L11.4596 6.02073C11.601 6.16763 11.7961 6.25063 12 6.25063C12.2039 6.25063 12.399 6.16763 12.5404 6.02073L12 5.50063ZM15.0383 18.9109L15.5026 19.4999L15.0383 18.9109ZM9.42605 18.3219C7.91039 17.1271 6.25307 15.9603 4.93829 14.4798C3.64922 13.0282 2.75 11.3345 2.75 9.1371H1.25C1.25 11.8026 2.3605 13.8361 3.81672 15.4758C5.24723 17.0866 7.07077 18.3752 8.49742 19.4999L9.42605 18.3219ZM2.75 9.1371C2.75 6.98623 3.96537 5.18252 5.62436 4.42419C7.23607 3.68748 9.40166 3.88258 11.4596 6.02073L12.5404 4.98053C10.0985 2.44352 7.26409 2.02539 5.00076 3.05996C2.78471 4.07292 1.25 6.42503 1.25 9.1371H2.75ZM8.49742 19.4999C9.00965 19.9037 9.55954 20.3343 10.1168 20.6599C10.6739 20.9854 11.3096 21.25 12 21.25V19.75C11.6904 19.75 11.3261 19.6293 10.8736 19.3648C10.4213 19.1005 9.95208 18.7366 9.42605 18.3219L8.49742 19.4999ZM15.5026 19.4999C16.9292 18.3752 18.7528 17.0866 20.1833 15.4758C21.6395 13.8361 22.75 11.8026 22.75 9.1371H21.25C21.25 11.3345 20.3508 13.0282 19.0617 14.4798C17.7469 15.9603 16.0896 17.1271 14.574 18.3219L15.5026 19.4999ZM22.75 9.1371C22.75 6.42503 21.2153 4.07292 18.9992 3.05996C16.7359 2.02539 13.9015 2.44352 11.4596 4.98053L12.5404 6.02073C14.5983 3.88258 16.7639 3.68748 18.3756 4.42419C20.0346 5.18252 21.25 6.98623 21.25 9.1371H22.75ZM14.574 18.3219C14.0479 18.7366 13.5787 19.1005 13.1264 19.3648C12.6739 19.6293 12.3096 19.75 12 19.75V21.25C12.6904 21.25 13.3261 20.9854 13.8832 20.6599C14.4405 20.3343 14.9903 19.9037 15.5026 19.4999L14.574 18.3219Z"
                        fill="#C3DBF3" />
                    </svg>
                  </button>
                  <% } %>
            </form>


```
> De Javascript code voor de like-unlike functie

```js 

app.post('/:id/like-or-unlike', function (request, response) {
  // STAP 1: Haal de huidige gegevens voor deze persoon op, uit de WHOIS API
  fetchJson('https://fdnd.directus.app/items/person/' + request.params.id).then((apiResponse) => { // Het custom field is een String, dus die moeten we eerst omzetten (= parsen)
    // naar een Object, zodat we er mee kunnen werken
    try {
      apiResponse.data.custom = JSON.parse(apiResponse.data.custom)
    } catch (e) {
      apiResponse.data.custom = {}
    }
    // STAP 2: Voeg de like toe aan het custom object..
    if (request.body.action == 'liked') {
      apiResponse.data.custom.like = true
    } else {
      apiResponse.data.custom.like = false
    }
    // STAP 3: Overschrijf het custom field voor deze persoon
    fetchJson('https://fdnd.directus.app/items/person/' + request.params.id, {
      method: 'PATCH',
      body: JSON.stringify({
        custom: apiResponse.data.custom
      }),
      headers: {
        'Content-type': 'application/json; charset=UTF-8'
      }
    }).then((patchResponse) => {
      // Redirect naar de persoon pagina
      response.redirect(303, '/#members')
    })
  })
})

```
