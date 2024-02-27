## Begin W2
Het begin van de week was vaag er werd ons verteld voor de vakantie om verder te bouwen aan één squadpage idee en dat iedereen aparte HTML & CSS moest gaan schrijven om te kijken wie uiteindelijk de meest semantische HTML & CSS had geschreven. De meest effectieve HTML & CSS zou gebruikt worden in de eindversie maar dit heeft niemand gedaan? 

Maandag begonnen we met een Workshop over User Generated Content : Het posten en bewaren van data en daarna kregen we gelijk een opdracht mee om een POST functie te implementeren, wij hadden ervoor gekozen om een like button te maken.

## Extra Server JS code

```js 
app.use(express.urlencoded({extended: true}))
```

1. app.use() is een methode in Express.js die wordt gebruikt om zogenaamde "middleware"-functies te monteren.

2. express.urlencoded({extended: true}) is een middleware die wordt geleverd door het Express.js-framework. Deze middleware wordt gebruikt om binnenkomende verzoeklichamen te parseren die zijn gecodeerd in URL-gecodeerd formaat. Het parseert de lichamen van binnenkomende verzoeken en maakt deze beschikbaar onder req.body.

3. {extended: true} is een optie die wordt doorgegeven aan de express.urlencoded()-middleware. Wanneer extended is ingesteld op true, kunnen waarden van elk type worden doorgegeven. Wanneer het is ingesteld op false, kunnen de waarden alleen strings of arrays zijn.

Samengevat, deze regel code stelt middleware in je Express.js-toepassing op om binnenkomende URL-gecodeerde formuliergegevens te parseren en deze toegankelijk te maken via req.body. De optie extended: true maakt het mogelijk om complexe objecten als waarden te parseren.