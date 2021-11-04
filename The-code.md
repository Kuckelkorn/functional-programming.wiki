# Receiving the data

For the first week, we received a dataset that could be implemented locally in the repository. There weren't really any complications when I found the code that could do that. I settled for using the fetch method for both the local dataset and later on also for the connection to the external API. 

The code looks like this:

```javascript
const rawJSON = fetch("./assets/data.json")
```

For the API there was more necessary because the API that I choose for my application requires an apiKey. In the first implementation, I just wrote the key in the API endpoint. But I didn't like that because that way I had to manually remove the key every time before I committed my progress. I looked at a solution to use `dotenv` and use a node server. I was capable of reading the data from the backend but struggled to send the data to the client without using a template engine. 

Eventually, I settled on just using client-side javascript and putting my credentials in an object and exporting the object in a module. Then I was able to put the files where I stored my credentials in a `.gitignore` file.

The object that stores my credentials looks like this:

```javascript
const recipeAPI = {
  endpoint: "https://api.spoonacular.com/recipes/complexSearch?apiKey=",
  apiKey: <APIKEY>
}

export default recipeAPI
```  
Then imported the file for when I made the connection with the API. 
The code for importing and making the connection with the API is as follows

```javascript
import recipeAPI from "./helpers/recipeAPI.js";

function findRecipes () {
  const ingredient = document.querySelector("#ingredient").value
  const recipe = fetch(recipeAPI.endpoint + recipeAPI.apiKey + "&query=" + ingredient + "&number=4")
```

# Cleaning the data

After making the connection with the local dataset it was clear that the dataset wasn't complete or had to be transformed to more usable data. 

I wrote functions for different kinds of sanitizing. 

Changing the name of the keys in the object. The reason for changing these keys was to make it easier to select a specific key-value pair for each object in the dataset.  

```javascript
function changeKey(oldKey, newKey, obj) {
  delete Object.assign(obj, { [newKey]: obj[oldKey] })[oldKey]
}
```

Ways of cleaning the values of the data

* deleting an object in its entirety if questions were left unanswered with the following code 
```javascript
function delObject(arr){
  arr  = arr.filter( 
    obj => Object.values(obj).length > 13
  )
  return arr
}
``` 
* changing the date from a string to a javascript formatted way of a date
```javascript
function changeDate(string) {
  const arr = string.split("/")
  string = new Date(arr[2] + "-" + arr[1] + "-" + arr[0])
  return string
}
```

* formatting the answers to all lowercase and strings to unify the way the answers were filled in because of the way the answers were styled by the person who filled in the questionnaire. 
```javascript
// Changing all answers to strings
function toString(obj) {
  Object.keys(obj).forEach(key => {
    obj[key] = "" + obj[key]
  })
  return obj
}

// changing all answers to a lowercase answer
function LowercaseAnswers(obj) {
  Object.keys(obj).forEach(key => {
    obj[key] = obj[key].toLowerCase()
  })
  return obj
}
``` 

# Using the data