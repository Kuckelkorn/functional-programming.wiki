# Maandag 25-10-21

Vragen naar aanleiding van de dataset.

- Meest gedragen kleur?
- Welke windrichting is het meest populair?
- Hoeveel mensen hebben daadwerkelijk 'de' vraag beantwoord?
- Hoelang zijn de favoriete datums geleden?

Manieren om de data eventueel op te schonen. 

- datum in tekst analyseren en omzetten naar een bruikbare datum
- bij de vraag of je de vraag wilt beantwoorden een boolean gebruiken
- checken of iets een integer is zo niet de data niet meenemen

# Dinsdag 26-10-21

JSON dataset geparsed in JS door middel van de fetch methode. 
```
const rawData = fetch("./data.json")
    .then(response => response.json())
    .then(json => json.map((item, index, array) => {
        console.log(item, index)
    }))
```
Daarna naar een manier gezocht om de naam van een key te wijzigen met behulp van deze functie 

```
function changeKey(oldKey, newKey, obj) {
    delete Object.assign(obj, { [newKey]: obj[oldKey] })[oldKey];
}
```
Vervolgens gekeken naar hoe je bijvoorbeeld alle oogkleuren kunt filteren, en hoeveel het er zijn. 
```
changeKey("Wat is je oogkleur?", "oogkleur", item)
oogkleurArr.push(item.oogkleur.toLowerCase())
```