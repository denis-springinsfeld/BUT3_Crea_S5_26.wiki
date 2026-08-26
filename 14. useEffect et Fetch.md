`useEffect` est un **hook** React qui permet d'exécuter du code en réaction à des événements du cycle de vie du composant : après le premier rendu, après chaque mise à jour, ou au démontage.

--

## `useEffect`

```jsx
import { useEffect } from "react";

useEffect(
  () => {
    // code à exécuter
  },
  [
    /* dépendances */
  ],
);
```

Le deuxième argument est le **tableau de dépendances** :

| Tableau    | Comportement                                |
| ---------- | ------------------------------------------- |
| Absent     | S'exécute après **chaque** rendu            |
| `[]`       | S'exécute **une seule fois** (au montage)   |
| `[valeur]` | S'exécute à chaque fois que `valeur` change |

--

## Exemple — titre de page dynamique

```jsx
import { useState, useEffect } from "react";

function Counter() {
  const [count, setCount] = useState(0);

  useEffect(() => {
    document.title = `Compteur : ${count}`;
  }, [count]);

  return <button onClick={() => setCount(count + 1)}>+1 ({count})</button>;
}
```

> [!NOTE]
> Ici l'effet se déclenche à chaque modification de `count` et met à jour le titre de l'onglet.

--

## Fetch — charger des données depuis une API

Le cas d'usage le plus courant de `useEffect` est le **chargement de données** au montage du composant.

```jsx
import { useState, useEffect } from "react";

function UserList() {
  const [users, setUsers] = useState([]);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    fetch("https://jsonplaceholder.typicode.com/users")
      .then((res) => res.json())
      .then((data) => {
        setUsers(data);
        setLoading(false);
      });
  }, []);

  if (loading) return <p>Chargement...</p>;

  return (
    <ul>
      {users.map((user) => (
        <li key={user.id}>{user.name}</li>
      ))}
    </ul>
  );
}
```

> [!NOTE]
> `[]` en dépendances garantit que le fetch ne se déclenche qu'**une seule fois**, au montage.

--

## Gérer les erreurs

```jsx
import { useState, useEffect } from "react";

function UserList() {
  const [users, setUsers] = useState([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  useEffect(() => {
    fetch("https://jsonplaceholder.typicode.com/users")
      .then((res) => {
        if (!res.ok) throw new Error("Erreur réseau");
        return res.json();
      })
      .then((data) => setUsers(data))
      .catch((err) => setError(err.message))
      .finally(() => setLoading(false));
  }, []);

  if (loading) return <p>Chargement...</p>;
  if (error) return <p>Erreur : {error}</p>;

  return (
    <ul>
      {users.map((user) => (
        <li key={user.id}>{user.name}</li>
      ))}
    </ul>
  );
}
```

--

## Exercice 17

En utilisant l'API publique `https://pokeapi.co/api/v2/pokemon?limit=20` :

1. Afficher la liste des 20 premiers noms de Pokémon au chargement.
2. Afficher un message `"Chargement..."` pendant la requête.
3. Afficher un message d'erreur si la requête échoue.

> [!TIP]
> La réponse de l'API contient un tableau `results` avec des objets `{ name, url }`.

--

<details>
<summary>Solution</summary>

```jsx
import { useState, useEffect } from "react";

function PokemonList() {
  const [pokemons, setPokemons] = useState([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  useEffect(() => {
    fetch("https://pokeapi.co/api/v2/pokemon?limit=20")
      .then((res) => {
        if (!res.ok) throw new Error("Erreur réseau");
        return res.json();
      })
      .then((data) => setPokemons(data.results))
      .catch((err) => setError(err.message))
      .finally(() => setLoading(false));
  }, []);

  if (loading) return <p>Chargement...</p>;
  if (error) return <p>Erreur : {error}</p>;

  return (
    <ul>
      {pokemons.map((p) => (
        <li key={p.name}>{p.name}</li>
      ))}
    </ul>
  );
}

export default PokemonList;
```

</details>
