## `useState`

Le **state** est une donnée interne à un composant qui peut changer au fil du temps. Contrairement aux props (passées par le parent, immuables), le state est géré par le composant lui-même et déclenche un nouveau rendu à chaque modification.

`useState` est un **hook** React qui permet d'ajouter un **state** à un composant fonctionnel.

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

## Les événements `onClick`, `onChange`, etc.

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

## Liste des événements principaux

| Événement     | Déclenché quand...                          | Élément typique          |
| ------------- | -------------------------------------------- | ------------------------- |
| `onClick`     | Clic sur l'élément                           | `button`, `div`, `a`      |
| `onChange`    | Valeur d'un champ modifiée                   | `input`, `select`, `textarea` |
| `onInput`     | Saisie en cours (à chaque caractère)         | `input`, `textarea`       |
| `onSubmit`    | Soumission d'un formulaire                   | `form`                     |
| `onFocus`     | L'élément reçoit le focus                    | `input`, `button`          |
| `onBlur`      | L'élément perd le focus                      | `input`, `button`          |
| `onMouseEnter`| La souris entre dans la zone de l'élément    | `div`, `span`              |
| `onMouseLeave`| La souris quitte la zone de l'élément        | `div`, `span`              |
| `onKeyDown`   | Une touche du clavier est enfoncée           | `input`, `document`        |
| `onKeyUp`     | Une touche du clavier est relâchée           | `input`, `document`        |

> [!NOTE]
> Tous les événements React sont en **camelCase** et reçoivent une **fonction**. Ils suivent les mêmes règles que `onClick` vu précédemment.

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

## Remonter le state — communication enfant → parent

Le state ne peut être modifié que par le composant qui le possède. Pour qu'un **enfant** (`Toggle`) fasse réagir son **parent**, le parent doit :

1. Posséder le state (`checked`)
2. Le passer en **props** à l'enfant
3. Passer aussi une **fonction** en props, que l'enfant appelle pour signaler le changement

### Version handler nommé

```jsx
// Composant enfant : ne possède pas le state, il le reçoit
function Toggle({ checked, onToggle }) {
  return (
    <button onClick={onToggle}>{checked ? "✅ Activé" : "⬜ Désactivé"}</button>
  );
}

// Composant parent : possède le state
function App() {
  const [checked, setChecked] = useState(false);

  const handleToggle = () => {
    setChecked(!checked);
  };

  return (
    <div>
      <Toggle checked={checked} onToggle={handleToggle} />
      <p>État actuel : {checked ? "activé" : "désactivé"}</p>
    </div>
  );
}

export default App;
```

> [!NOTE]
> `Toggle` ne connaît pas `useState` : il reçoit `checked` (la valeur) et `onToggle` (une fonction) via ses props. C'est le parent qui décide quoi faire quand l'enfant déclenche l'événement.

> [!WARNING]
> On ne passe jamais `setChecked` directement en props sous son propre nom : on l'enveloppe dans une fonction (`onToggle`) pour garder le composant enfant indépendant de l'implémentation du state du parent.

### Version arrow function

```jsx
// Composant enfant : ne possède pas le state, il le reçoit
function Toggle({ checked, onToggle }) {
  return (
    <button onClick={onToggle}>{checked ? "✅ Activé" : "⬜ Désactivé"}</button>
  );
}

// Composant parent : possède le state
function App() {
  const [checked, setChecked] = useState(false);

  return (
    <div>
      <Toggle checked={checked} onToggle={() => setChecked(!checked)} />
      <p>État actuel : {checked ? "activé" : "désactivé"}</p>
    </div>
  );
}

export default App;
```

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
