Les **événements** en React s'écrivent en camelCase (`onClick`, `onChange`) et reçoivent une **fonction** (pas un appel de fonction) comme valeur.

--

## `onClick`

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

  function handleClick() {
    setCount(count + 1);
    console.log("cliqué !");
  }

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
