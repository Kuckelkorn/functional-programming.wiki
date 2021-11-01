# Week 2

## Maandag 01-11-21

Vandaag heb ik een externe api gekozen om mee aan de slag te gaan. 
Omdat ik fan ben van koken ben ik opzoek gegaan naar API's die betrekking hebben op eten en bijbehorende zaken. 
Ik ben terecht gekomen bij een api die heel veel informatie heeft met betrekking op ingredienten, recepten en het zelf plannen van een weekoverzicht aan maaltijden. Namelijk spoonacular

[Link naar spoonacular](https://spoonacular.com/food-api)

Ik ben dus begonnen met een simpele oproep naar spoonacular die je alternatieven geeft voor een ingredient. 

```javascript
const spoonacular = fetch(`https://api.spoonacular.com/food/ingredients/substitutes?<apiKey>&ingredientName=${ingredient}`)
```

Daarnaast ben ik begonnen met een poging van het opschonen van de data voor mijn use case. Dit gaat nog niet helemaal vlekkeloos aangezien de data die ik nodig heb lastig is om te filteren omdat alles uit een string bestaat. 

Toch heb ik een poging gedaan en er wordt al info gefilterd

```javascript
      data.substitutes.map((obj) => {
        obj = obj.split(" ")
        obj = obj.filter(x => isNaN(x))
        obj = obj.filter( x => x !== "cup")
        obj = obj.filter( x => x !== "oz")
        obj = obj.filter( x => x !== "=")
        console.log(obj)
      })
```

Daarnaast heb ik ook nog de mogelijkheid toegevoegd om via een input het ingredient te veranderen

Wat voor morgen op de planning staat is om te gaan kijken om een server op te zetten zodat ik met [dotenv](https://www.npmjs.com/package/dotenv) mijn API key in een `.env` file kan zetten zodat hij niet wordt geupload naar github. 

