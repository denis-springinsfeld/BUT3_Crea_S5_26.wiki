Le **state** est une donnée interne à un composant qui peut changer au fil du temps. Contrairement aux props (passées par le parent, immuables), le state est géré par le composant lui-même et déclenche un nouveau rendu à chaque modification.

--

## `useState`

`useState` est un **hook** React qui permet d'ajouter un state à un composant fonctionnel.

```jsx
import { useState } from "react";

function Counter() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <p>Compteur : {count}</p>
      <button onClick={() => setCount(count + 1)}>+1</button>
    </div>
  );
}

export default Counter;
```

> [!NOTE]
> `useState` retourne un tableau de deux éléments : la valeur actuelle et la fonction pour la modifier.
> La convention de nommage est `[valeur, setValeur]`.

--

## Règles des hooks

> [!WARNING]
>
> - Appeler les hooks **uniquement au niveau supérieur** du composant (jamais dans un `if`, une boucle ou une fonction imbriquée).
> - Appeler les hooks **uniquement dans des composants React** ou des hooks personnalisés.

```jsx
// ❌ Interdit
if (condition) {
  const [count, setCount] = useState(0);
}

// ✅ Correct
const [count, setCount] = useState(0);
if (condition) {
  setCount(count + 1);
}
```

---

## `onClick`

Les **événements** en React s'écrivent en camelCase (`onClick`, `onChange`) et reçoivent une **fonction** (pas un appel de fonction) comme valeur.

--

```jsx
import { useState } from "react";

function App() {
  const [message, setMessage] = useState("En attente...");

  return (
    <div>
      <p>{message}</p>
      <button onClick={() => setMessage("Bouton cliqué !")}>Cliquer</button>
    </div>
  );
}
```

> [!WARNING]
> `onClick={handleClick}` ✅ — passe la fonction
> `onClick={handleClick()}` ❌ — appelle la fonction immédiatement au rendu

--

## Gestionnaire d'événement

Pour les logiques plus complexes, extraire le handler dans une fonction nommée.

```jsx
function App() {
  const [count, setCount] = useState(0);

  const handleClick = () => {
    setCount(count + 1);
    console.log("cliqué !");
  };

  return <button onClick={handleClick}>+1</button>;
}
```

--

## `onChange` — formulaire contrôlé

Un **composant contrôlé** est un input dont la valeur est pilotée par le state React.

```jsx
import { useState } from "react";

function Form() {
  const [name, setName] = useState("");

  return (
    <div>
      <input
        type="text"
        value={name}
        onChange={(e) => setName(e.target.value)}
        placeholder="Votre nom"
      />
      <p>Bonjour, {name} !</p>
    </div>
  );
}
```

> [!NOTE]
> `e.target.value` contient la valeur actuelle de l'input à chaque frappe.

--

## Exercice 15

Créer un composant `Counter` avec :

- Un affichage du compteur
- Un bouton `+` qui incrémente
- Un bouton `-` qui décrémente (minimum 0)
- Un bouton `Reset` qui remet à 0

--

<details>
<summary>Solution</summary>

```jsx
import { useState } from "react";

function Counter() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <p>Compteur : {count}</p>
      <button onClick={() => setCount(count + 1)}>+</button>
      <button onClick={() => setCount(Math.max(0, count - 1))}>-</button>
      <button onClick={() => setCount(0)}>Reset</button>
    </div>
  );
}

export default Counter;
```

</details>

--

## Exercice 16

Créer un composant `SearchBar` avec :

- Un input texte contrôlé
- Un affichage en temps réel du texte saisi
- Un bouton pour effacer le champ

--

<details>
<summary>Solution</summary>

```jsx
import { useState } from "react";

function SearchBar() {
  const [query, setQuery] = useState("");

  return (
    <div>
      <input
        type="text"
        value={query}
        onChange={(e) => setQuery(e.target.value)}
        placeholder="Rechercher..."
      />
      <button onClick={() => setQuery("")}>Effacer</button>
      {query && <p>Recherche : {query}</p>}
    </div>
  );
}

export default SearchBar;
```

</details>
