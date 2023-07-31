### Requirements (ToDos)
- The browser must be able to receive a query via the URL by entering the Marvel character name **(√ DONE)**
- Handle results PAGINATION. [https://developer.marvel.com/documentation/apiresults](https://developer.marvel.com/documentation/apiresults) **(√ DONE)**
- Handle IMAGE VAriants of cards. [https://developer.marvel.com/documentation/images](https://developer.marvel.com/documentation/images) **(√ DONE)**
- The landing page has to display cards for a random character each time the user reloads the page **(√ DONE)**
- Partial names have to return all matching results. **(x CAN'T APPLY?)**
- Display a modal with the character comics ordered by release date when the user clicks on a card **(√ DONE)**
- Allow the search to query by comic name
- The search has to be the capacity to be saved as favorite and persist using localstorage **(√ DONE)**
- Searching via URL must accept this syntax: `http://my.app.com/?character=”spiderman”&comic=”The Amazing
Spider-Man #22”`And retrieve the character card that, when clicked, displays only the searched comic.

### API
- [https://developer.marvel.com/documentation/generalinfo](https://developer.marvel.com/documentation/generalinfo)
- Test API request
- API requests have to take the input string as a parameter and look for both **Marvel Character** and **Comics**
- Create a footer to display API Attribution:
`You must attribute Marvel as the source of data whenever you display any results from the Marvel Comics API. Please use the following text on every application screen or web page which displays the API result:`
`"Data provided by Marvel. © 2014 Marvel"`

- Handle Authentication for Server-Side Calls:

_Server-side applications must pass two parameters in addition to the apikey parameter:_
_ts - a timestamp (or other long string which can change on a request-by-request basis)_
_hash - a md5 digest of the ts parameter, your private key and your public key (e.g. md5(ts+privateKey+publicKey)_
_For example, a user with a public key of "1234" and a private key of "abcd" could construct a valid call as follows: http://gateway.marvel.com/v1/public/comics?ts=1&apikey=1234&hash=ffd275c5130566a2916217b101f26150 (the hash value is the md5 digest of 1abcd1234)_

### Create Readme
* Remember that the Marvel API-Key can't be shared. The readme must include an explanation for the end user on how to create its own API key **(√ DONE)**

### Implement React Query
* Reduces complexity of fetching API
* Allow using the fetched data in a global context

### Implement React Router

### Testing
* Create a mock object representing an API response and use that data to create a test for a component

### Tutorials
- [Learn React Query In 50 Minutes - Web Dev Simplified](https://www.youtube.com/watch?v=r8Dg0KVnfMA)

### Use propTypes **(√ DONE)**
* It helps the app to ensure correct variable types and avoid errors
