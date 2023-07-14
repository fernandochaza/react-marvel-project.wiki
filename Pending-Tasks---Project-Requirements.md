### Requirements (ToDo)
- The browser must be able to receive a query via the URL by entering the Marvel character name
- The landing page has to display cards for a random character each time the user reloads the page
- Partial names have to return all matching results.
- Display a modal with the character comics ordered by release date when the user clicks on a card
- Allow the search to query by comic name
- The search has to be the capacity to be saved as favorite and persist using localstorage

- Test API request
- API requests have to take the input string as a parameter and look for both **Marvel Character** and **Comics**
- Searching via URL must accept this syntax: `http://my.app.com/?character=”spiderman”&comic=”The Amazing
Spider-Man #22”`And retrieve the character card that, when clicked, displays only the searched comic.

### Create Readme
* Remember that the Marvel API-Key can't be shared. The readme must include an explanation for the end user on how to create its own API key

### Implement React Query
* Reduces complexity of fetching API
* Allow using the fetched data in a global context

### Implement React Router

### Testing
* Create a mock object representing an API response and use that data to create a test for a component

### Tutorials
- [Learn React Query In 50 Minutes - Web Dev Simplified](https://www.youtube.com/watch?v=r8Dg0KVnfMA)

### Use propTypes (√)
* It helps the app to ensure correct variable types and avoid errors
