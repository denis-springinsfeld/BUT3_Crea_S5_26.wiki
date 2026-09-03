## Installation de Tailwind CSS

```bash
npm install tailwindcss @tailwindcss/vite
```

## Configuration Vite plugin

```js
// vite.config.js
import { defineConfig } from "vite";
import react from "@vitejs/plugin-react";
import tailwindcss from "@tailwindcss/vite";
// https://vite.dev/config/
export default defineConfig({
  plugins: [react(), tailwindcss()],
});
```

## Adapter votre projet

### ❌ suppression de `App.css`

```bash
# Structure du projet :
my-project/
├── node_modules/
├── public/
├── src/
│   ├── assets/
│   ├── App.jsx
│   ├── index.css
│   └── main.jsx
├── index.html
├── package-lock.json
├── package.json
├── README.md
└── vite.config.js
```

### Import Tailwind CSS dans le projet

```css
/* index.css */
@import "tailwindcss";
```

### Charger le fichier CSS dans `main.jsx` :

```jsx
import { StrictMode } from "react";
import { createRoot } from "react-dom/client";
import "./index.css"; // ☝️ Importe le fichier CSS global de l'application
//...
```

## Prettier

Prettier est un formateur de code qui peut être configuré pour trier les classes Tailwind CSS dans un ordre spécifique, ce qui peut améliorer la lisibilité et la cohérence du code.

[Documentation : Class sorting with Prettier](https://tailwindcss.com/docs/editor-setup#class-sorting-with-prettier)

```bash
npm install -D prettier prettier-plugin-tailwindcss
```

```json
// .prettierrc
{
  "plugins": ["prettier-plugin-tailwindcss"]
}
```

## IntelliSense

Ajouter **l'extension Tailwind CSS IntelliSense** à votre éditeur de code pour une meilleure expérience de développement avec Tailwind CSS.

## Tester

Modifier `App.jsx` pour tester TailwindCSS

```jsx
function App() {
  return (
    <div className="flex items-center justify-center h-screen bg-gray-100">
      <h1 className="text-4xl font-bold text-blue-500">Hello, Tailwind CSS!</h1>
    </div>
  );
}

export default App;
```

```bash
# Lancement du projet
npm run dev
```
