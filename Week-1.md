# Logboek
Een logboek van wat ik iedere dag heb gedaan
## Maandag 25-10-21

Vragen naar aanleiding van de dataset.

- Meest gedragen kleur?
- Welke windrichting is het meest populair?
- Hoeveel mensen hebben daadwerkelijk 'de' vraag beantwoord?
- Hoelang zijn de favoriete datums geleden?

Manieren om de data eventueel op te schonen. 

- datum in tekst analyseren en omzetten naar een bruikbare datum
- bij de vraag of je de vraag wilt beantwoorden een boolean gebruiken
- checken of iets een integer is zo niet de data niet meenemen

## Dinsdag 26-10-21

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

### Woensdag 27-10-21

Het opschonen van een string met meerdere antwoorden. Die heb ik weten te vertalen naar een array waar ieder antwoord in een array zit. Mocht dat handig zijn. 

Door middel van deze code
```javascript
obj.clothesColor = obj.clothesColor.split(", ")
```

Daarnaast heb ik gekeken naar hoe ik die verzameling van alle arrays naar één array kon vertalen met `flat()` echter was dit nog niet gelukt
Ik wist dat het probleem in het feit zat dat alle functies in een promise plaatsvonden maar kon de fout niet vinden. 


### Donderdag 28-10-21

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
