## Structure du projet React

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

```javascript
// `main.jsx`
import { StrictMode } from "react";
import { createRoot } from "react-dom/client";
import "./index.css";
import App from "./App.jsx";

createRoot(document.getElementById("root")).render(
  <StrictMode>
    <App />
  </StrictMode>,
);
```

Ouvrir le fichier `App.jsx` et modifier ce composant App avec le code suivant :

```javascript
// `App.jsx`
import React from "react";

function App() {
  return <div>Mon Application React</div>;
}

export default App;
```
