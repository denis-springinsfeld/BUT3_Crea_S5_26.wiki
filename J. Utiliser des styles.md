Il existe plusieurs façons d'appliquer des styles en React : inline, feuille CSS externe, CSS Modules, ou des librairies comme Tailwind CSS.

--

## Styles inline

Les styles inline s'écrivent avec un objet JavaScript passé à l'attribut `style`. Les propriétés CSS utilisent le **camelCase** (`fontSize` au lieu de `font-size`).

```jsx
export default function Component() {
  return <div style={{ color: "red", fontSize: "2rem" }}>Hello</div>;
}
```

On peut aussi définir l'objet de styles dans une variable :

```jsx
export default function App() {
  const style = {
    color: "red",
    fontSize: "2rem",
  };
  return <div style={style}>Hello</div>;
}
```

> [!NOTE]
> Les styles inline ont la priorité la plus haute mais ne supportent pas les pseudo-classes (`:hover`, `:focus`...). À réserver aux styles vraiment dynamiques.

--

## Feuille de styles externe

### CSS global (`index.css`)

```jsx
// main.jsx — importer une fois pour toute l'application
import "./index.css";
```

### CSS par composant (`Card.css`)

```jsx
import "./Card.css";

export default function Card() {
  return <div className="card">Hello</div>;
}
```

--

## CSS Modules

Les CSS Modules isolent les styles par composant : deux composants peuvent avoir une classe `.card` sans conflit.

```css
/* Card.module.css */
.card {
  border: 1px solid gray;
  padding: 1rem;
  border-radius: 8px;
}
```

```jsx
import styles from "./Card.module.css";

export default function Card() {
  return <div className={styles.card}>Hello</div>;
}
```

> [!TIP]
> Vite supporte les CSS Modules nativement — nommer le fichier `*.module.css` suffit.

--

## Tailwind CSS

Déjà configuré dans ce projet. Voir [3. tailwindCSS](3.-tailwindCSS).

```jsx
export default function Card() {
  return <div className="border border-gray-300 rounded-lg p-4">Hello</div>;
}
```

--

## Exercice 12

Styler le composant `Card` de l'exercice 8 de trois façons :

1. Avec des styles inline
2. Avec une feuille CSS externe
3. Avec Tailwind CSS

--

<details>
<summary>Solution</summary>

```jsx
// 1. Inline
function Card({ children }) {
  return (
    <div
      style={{ border: "1px solid gray", padding: "1rem", borderRadius: "8px" }}
    >
      {children}
    </div>
  );
}
```

```jsx
// 2. CSS externe — Card.css : .card { border: 1px solid gray; padding: 1rem; }
import "./Card.css";

function Card({ children }) {
  return <div className="card">{children}</div>;
}
```

```jsx
// 3. Tailwind
function Card({ children }) {
  return (
    <div className="border border-gray-300 rounded-lg p-4">{children}</div>
  );
}
```

</details>

--

## Exercice 13

Créer un composant `Button` qui reçoit une prop `variant` (`"primary"` ou `"danger"`) et applique une classe CSS différente selon la valeur.

> [!TIP]
> Utiliser un ternaire ou un objet de correspondance pour choisir la classe.

--

<details>
<summary>Solution</summary>

```jsx
// components/Button.jsx
function Button({ variant = "primary", children }) {
  const className = variant === "danger" ? "btn btn-danger" : "btn btn-primary";
  return <button className={className}>{children}</button>;
}

export default Button;
```

```jsx
// App.jsx
import Button from "./components/Button";

function App() {
  return (
    <div>
      <Button variant="primary">Valider</Button>
      <Button variant="danger">Supprimer</Button>
    </div>
  );
}

export default App;
```

</details>
