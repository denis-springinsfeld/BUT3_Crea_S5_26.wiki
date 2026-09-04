Voici rapidement la structure du projet React

## `index.html`

Le fichier `index.html` est le point d'entrée de l'application. Il contient un élément `<div>` avec un identifiant `root`, qui servira de conteneur pour l'application

```html
<!-- `index.html` Entrée dans le projet -->
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <link rel="icon" type="image/svg+xml" href="/vite.svg" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Mon Application React</title>
  </head>
  <body>
    <div id="root"></div>
    <!--☝️ c'est le container de notre application-->
    <script type="module" src="/src/main.jsx"></script>
    <!--☝️ c'est le script de notre application-->
  </body>
</html>
```

## `main.jsx`

Le fichier `main.jsx` est le point d'entrée de l'application React. Il importe le **composant principal** `App` et le rend dans l'élément `<div>` avec l'identifiant `root` dans le fichier `index.html`. Par défaut il utilise le mode strict de React pour aider à identifier les problèmes potentiels dans l'application.

```jsx
// `main.jsx`
import { StrictMode } from "react";
import { createRoot } from "react-dom/client";
import "./index.css";
// ☝️ Importe le fichier CSS global de l'application

import App from "./App.jsx";
// ☝️ Importe le COMPOSANT principal de l'application

createRoot(document.getElementById("root")).render(
  <StrictMode>
    <App />
  </StrictMode>,
);
```

## `App.jsx`

Ce fichier contient le composant principal de l'application.

- Ouvrir le fichier `App.jsx` et modifier ce composant App avec le code suivant :

```jsx
// `App.jsx`

function App() {
  return <div>Mon Application React</div>;
}

export default App;
```

- Lancer le projet en mode développement avec la commande `npm run dev` et ouvrir l'adresse locale dans le navigateur pour voir le résultat.
