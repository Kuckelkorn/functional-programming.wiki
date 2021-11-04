Een logboek van wat ik iedere dag heb gedaan

* [Dag 1](#dag1) 
* [Dag 2](#dag2)
* [Dag 3](#dag3) 
* [Dag 4](#dag4)  
* [Dag 5](#dag5)
* [Dag 6](#dag6)
* [Dag 7](#dag7)
* [Dag 8](#dag8)  



# Week 1
## <a id="dag1"></a>Maandag 25-10-21

Vragen naar aanleiding van de dataset.

- Meest gedragen kleur?
- Welke windrichting is het meest populair?
- Hoeveel mensen hebben daadwerkelijk 'de' vraag beantwoord?
- Hoelang zijn de favoriete datums geleden?

Manieren om de data eventueel op te schonen. 

- datum in tekst analyseren en omzetten naar een bruikbare datum
- bij de vraag of je de vraag wilt beantwoorden een boolean gebruiken
- checken of iets een integer is zo niet de data niet meenemen

## <a id="dag2"></a>Dinsdag 26-10-21

JSON dataset geparsed in JS door middel van de fetch methode. 
```javascript
const rawData = fetch("./data.json")
    .then(response => response.json())
    .then(json => json.map((item, index, array) => {
        console.log(item, index)
    }))
```
Daarna naar een manier gezocht om de naam van een key te wijzigen met behulp van deze functie 

```javascript
function changeKey(oldKey, newKey, obj) {
    delete Object.assign(obj, { [newKey]: obj[oldKey] })[oldKey];
}
```
Vervolgens gekeken naar hoe je bijvoorbeeld alle oogkleuren kunt filteren, en hoeveel het er zijn. 
```javascript
changeKey("Wat is je oogkleur?", "oogkleur", item)
oogkleurArr.push(item.oogkleur.toLowerCase())
```

## <a id="dag3"></a>Woensdag 27-10-21

Het opschonen van een string met meerdere antwoorden. Die heb ik weten te vertalen naar een array waar ieder antwoord in een array zit. Mocht dat handig zijn. 

Door middel van deze code
```javascript
obj.clothesColor = obj.clothesColor.split(", ")
```

Daarnaast heb ik gekeken naar hoe ik die verzameling van alle arrays naar één array kon vertalen met `flat()` echter was dit nog niet gelukt
Ik wist dat het probleem in het feit zat dat alle functies in een promise plaatsvonden maar kon de fout niet vinden. 


## <a id="dag4"></a>Donderdag 28-10-21

Het probleem van gisteren opgelost. Na de live coding sessie was het duidelijk dat er `{}` miste in mijn eerste line van code. 
nadat ik dat had opgelost kon ik verder aan de slag en lukte het om fatsoenlijk dingen te returnen door het juist te scopen. 

Daarna heb ik verder functies kunnens schrijven die de dataset verder konden opschonen zoals het verwijderen van key value pairs als een value niet was ingevuld.
```javascript
function checkEmpty(obj) {
    Object.keys(obj).forEach(key => {
        if (obj[key] < 1) {
            // only delete this key value pair
            delete obj[key]
        }
        return obj;
    });
}
```

Ook gekeken naar hoe je in een keer alle values naar een string kon veranderen en alles in lowercase te veranderen 

```javascript
function LowercaseAnswers(obj) {
    Object.keys(obj).forEach(key => {
        obj[key] = obj[key].toLowerCase();
    });
    return obj
}
```
```javascript
function toString(obj) {
    Object.keys(obj).forEach(key => {
        if (typeof obj[key] === 'object') {
            return toString(obj[key]);
        }
        obj[key] = "" + obj[key]
    });
    return obj;
}
```
## <a id="dag6"></a>Vrijdag 29-10-21

College gekregen over refactoring en debugging dus ben ik aan de slag gegaan met het opschonen van mijn code. 
Vaak als iets niet werkte probeerde ik het op een andere manier en dan gaat er code door elkaar heen lopen. 
Dat heb ik dus vandaag helemaal opgeschoond. Tevens heb ik ook de problemen binnen mijn vscode opgelost waardoor er niet automatisch werd geformat bij het opslaan. Hierdoor kan ik weer eslint gebruiken. 

Vervolgens heb ik nog 2 functies voor het opschonen van een dataset gebruikt namelijk een datum als string omzetten naar een `Date` in JS. 
```javascript
function changeDate(string) {
  const arr = string.split("/")
  string = new Date(arr[2] + "-" + arr[1] + "-" + arr[0])
  return string
}
```

En een functie voor het verwijderen van een object uit een array als er antwoorden niet zijn ingevuld. Dit met deze code
```javascript
function delObject(arr){
  arr  = arr.filter( 
    obj => Object.values(obj).length > 13
  )
  return arr
}
```

Het enige probleem met de bovenstaande stukjes code zijn dat er bepaalde dingen hardcoded zijn zoals het format van de datum in de string en de lengte van hoeveel values een object hoort te bevatten. 

Ook heb ik vandaag een begin gemaakt met het opzoeken van onderwerpen waar wellicht een intressante dataset aan verbonden is die eventueel te gebruiken zou zijn voor volgende week. 

# Week 2

## <a id="dag6"></a>Maandag 01-11-21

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

## <a id="dag7"></a> Dinsdag 02-11-21

Eerste gedeelte van de dag heb ik via node een server geprobeerd op te zetten zodat ik gebruik kan maken van dotenv. Dit is gelukt en is ook voor in de toekomst handiger wanneer later in de tech track gewerkt gaat worden met een framework. Echter ondervond ik nog wat problemen om de data door te sturen naar de client. Ik ben hierna verder gegaaan met hoe ik de data uit de API wil gaan verwerken. In plaats van dat ik naar alternatieven voor een ingredient ga zoeken ben ik van plan om een gebruiker te laten zoeken naar een recept en wanneer men op een recept klikt dat men andere gerechten krijgt die men kan proberen. 

Het plan voor morgen is om dat volledig werkend te krijgen en lichtelijk te gaan werken aan de css. Voor de rest wil ik graag mijn hele wiki op orde krijgen net zoals de readme. 

## <a id="dag8"></a> Woensdag 03-11-21

Vandaag heb ik met verschillende routes van de API een functie gemaakt die eerst een recept kan opzoeken en vervolgens alternatieven kan geven voor dat recept. Daarnaast heb ik modules aangebracht om de code op te schonen. Daarvan was het grootste probleem dat ik aan de html het type module moest meegeven voordat de js werd geladen. 

Na de code werkend te hebben gekregen ben ik begonnen aan een template maken voor mijn wiki en readme. Naar aanleiding van het gastcollege van Deanna. 

Voor morgen wil ik de volledige wiki en readme af hebben en mocht er nog tijd over zijn mijn code verder refactoren zover het mogelijk is en daarbij een goede practice hanteren. 