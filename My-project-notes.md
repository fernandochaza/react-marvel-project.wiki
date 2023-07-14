As this is my first React project. I'm going to save my notes here for further review.

# Process:
1. Started by creating a first template using HTML and CSS:
[Search Results Page](https://github.com/fernandochaza/react-marvel-project/blob/master/index.html)
2. Created a new project using `npm init vite@latest` <br>
_Selected framework: React_ <br>
_Selected variant: JavaScript + SWC_
3. Install Styled Components -> `npm install styled-components`
4. Install React Router -> `npm install react-router-dom localforage match-sorter sort-by`<br><br>
5. Install eslint -> `npx eslint --init` <br>
_Selected "To check syntax, find problems, and enforce code style"_<br>
_Selected "Javascript modules (import/export)"_<br>
_Selected "React"_<br>
_Selected "Typescript: Yes"_<br>
_Selected "Browser"_<br>
_Selected "Use a popular style guide -> Standard"_<br>
_Selected "Format for config file: Javascript"_<br><br>
**I'm not sure if I'm going to use Typescript. Next step is in case I do**<br>
6. Added the typescript config in the "parserOptions" of the .eslint.cjs -> `"project" : "./tsconfig.json"`<br>
_Add this additional rule to the eslint config -> `"react/react-in-jsx-scope": "off"` to avoid the error message asking to import React<br>
_Add another rule to deactivate props validation (propTypes) error -> 
_Change default formatted in my user settings to "ESLint"<br>
_Add this line to my user settings `  "editor.codeActionsOnSave": { "source.fixAll.eslint": true }` to automatically fix errors on save<br><br>
7. I decided to go forth without typescript for now.
8. Create "SearchBar" component that will display the search bar and handle the search input by making an API call and retrieving an array with the results.
9. Create "ResultsList" component which is a DIV that dynamically create an unordered list with the given results coming from the SearchBar API call.
10. Added propTypes validation to the components.
11. Create CardsContainer and Character Card components that display the search results. **For now, the search is only matching the character "starting with" the given query, I have to FIX that**
12. Now I have two main useState() hooks, one that controls the results list to display below the search input and another that handles the actual form submission to show the result cards.

# CLI:
- `npm create vite@latest react-marvel-project` -> Crete new vite project template
- `npm install` -> Install a package. It will install the dependencies declared in the package.json file

# Docs:

### Conditional Rendering:
[https://react.dev/learn#conditional-rendering](https://react.dev/learn#conditional-rendering)

### Rendering Lists:
[https://react.dev/learn#rendering-lists](https://react.dev/learn#rendering-lists)

### Typescript Cheatsheet
[https://github.com/typescript-cheatsheets/react](https://github.com/typescript-cheatsheets/react).

### Debouncing
[https://www.freecodecamp.org/news/debouncing-explained/](https://www.freecodecamp.org/news/debouncing-explained/)

## Official documentation
- React: [https://react.dev/learn](https://react.dev/learn)
- Vite: [https://vitejs.dev/guide/](https://vitejs.dev/guide/)
- Styled Components: [https://styled-components.com/](https://styled-components.com/)
- React Router: [https://reactrouter.com/en/main/start/tutorial](https://reactrouter.com/en/main/start/tutorial)

## Videos watched
- [Learn Vite - Freecodecamp](https://www.youtube.com/watch?v=VAeRhmpcWEQ&t=3627s)
- [Curso de React de cero (2023) - Midudev](https://www.youtube.com/watch?v=7iobxzd_2wY)
- [Introducción a Styled Components - Midudev](https://www.youtube.com/watch?v=LoTUrtvZQhQ&t=331s)
- [React y TypeScript paso a paso - Midudev](https://www.youtube.com/watch?v=4lAYfsq-2TE)
- [Learn useState In 15 Minutes - Web Dev Simplified](https://www.youtube.com/watch?v=O6P86uwfdR0)
- [https://www.youtube.com/watch?v=lVLz_ASqAio](https://www.youtube.com/watch?v=lVLz_ASqAio)