# Exercice Bilan — Mini Pokédex

Cet exercice récapitule les notions vues dans le cours : **composants**, **props**, **boucles**, **conditions**, **useState** et **événements**.

---

## Objectif

Créer une mini-application **Pokédex** qui affiche une liste de Pokémon sous forme de cartes, avec un système de favoris et un filtre.

---

## Étape 1 — Afficher les cartes Pokémon

Créer un composant `PokemonCard` qui reçoit les props suivantes et les affiche :

| Prop    | Type     | Exemple        |
| ------- | -------- | -------------- |
| `name`  | `string` | `"Bulbizarre"` |
| `image` | `string` | URL de l'image |
| `type`  | `string` | `"Plante"`     |
| `hp`    | `number` | `45`           |

Dans `App`, déclarer le tableau de Pokémon suivant et l'afficher avec `.map()` :

```js
const pokemons = [
  {
    id: 1,
    name: "Bulbizarre",
    image:
      "https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/other/official-artwork/1.png",
    type: "Plante",
    hp: 45,
  },
  {
    id: 2,
    name: "Salamèche",
    image:
      "https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/other/official-artwork/4.png",
    type: "Feu",
    hp: 39,
  },
  {
    id: 3,
    name: "Carapuce",
    image:
      "https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/other/official-artwork/7.png",
    type: "Eau",
    hp: 44,
  },
  {
    id: 4,
    name: "Pikachu",
    image:
      "https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/other/official-artwork/25.png",
    type: "Électrik",
    hp: 35,
  },
  {
    id: 5,
    name: "Ronflex",
    image:
      "https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/other/official-artwork/143.png",
    type: "Normal",
    hp: 160,
  },
  {
    id: 6,
    name: "Mewtwo",
    image:
      "https://raw.githubusercontent.com/PokeAPI/sprites/master/sprites/pokemon/other/official-artwork/150.png",
    type: "Psy",
    hp: 106,
  },
];
```

**Résultat attendu :** une grille de 6 cartes affichant pour chaque Pokémon son image, son nom, son type et ses HP.

> [!TIP]
> Penser à ajouter `key={pokemon.id}` sur chaque élément du `.map()`.

---

## Étape 2 — Système de favoris

Ajouter un bouton ⭐ sur chaque carte. Quand on clique dessus :

- Si le Pokémon **n'est pas favori** → le bouton affiche ⭐ (étoile vide) et devient ★ (étoile pleine) au clic.
- Si le Pokémon **est déjà favori** → cliquer à nouveau l'enlève des favoris.

**Indications :**

- Dans `App`, ajouter un state `favorites` (tableau d'ids) avec `useState`.
- Passer une fonction `onToggleFavorite` en prop à `PokemonCard`.
- Dans `PokemonCard`, afficher ⭐ ou ★ selon que l'id est dans `favorites`.

```jsx
// Vérifier si un id est dans les favoris
favorites.includes(pokemon.id);

// Ajouter un id aux favoris
setFavorites([...favorites, id]);

// Retirer un id des favoris
setFavorites(favorites.filter((favId) => favId !== id));
```

**Résultat attendu :** chaque carte a un bouton favori fonctionnel.

---

## Étape 3 — Filtrer les favoris

Ajouter un bouton **"Voir mes favoris"** / **"Voir tous"** en haut de la page qui bascule entre deux modes d'affichage :

- **Mode "Tous"** : affiche tous les Pokémon.
- **Mode "Favoris"** : n'affiche que les Pokémon dont l'id est dans `favorites`.

Si aucun favori n'est sélectionné en mode favoris, afficher le message :

> _Aucun favori pour le moment._

**Indications :**

- Ajouter un state `showFavorites` (booléen) avec `useState`.
- Calculer la liste à afficher avant le `return` :

```jsx
const displayedPokemons = showFavorites
  ? pokemons.filter((p) => favorites.includes(p.id))
  : pokemons;
```

---

<details>
<summary>Solution complète</summary>

```
src/
├── App.jsx
└── components/
    └── PokemonCard.jsx
```

**`PokemonCard.jsx`**

```jsx
function PokemonCard({ name, image, type, hp, isFavorite, onToggleFavorite }) {
  return (
    <div
      style={{
        border: "1px solid #ccc",
        borderRadius: "8px",
        padding: "1rem",
        textAlign: "center",
        width: "160px",
      }}
    >
      <img src={image} alt={name} width={100} />
      <h2>{name}</h2>
      <p>Type : {type}</p>
      <p>HP : {hp}</p>
      <button onClick={onToggleFavorite}>{isFavorite ? "★" : "⭐"}</button>
    </div>
  );
}

export default PokemonCard;
```

**`App.jsx`**

```jsx
import { useState } from "react";
import PokemonCard from "./components/PokemonCard";

const pokemons = [
  /* ... le tableau ci-dessus ... */
];

function App() {
  const [favorites, setFavorites] = useState([]);
  const [showFavorites, setShowFavorites] = useState(false);

  function handleToggleFavorite(id) {
    if (favorites.includes(id)) {
      setFavorites(favorites.filter((favId) => favId !== id));
    } else {
      setFavorites([...favorites, id]);
    }
  }

  const displayedPokemons = showFavorites
    ? pokemons.filter((p) => favorites.includes(p.id))
    : pokemons;

  return (
    <div>
      <h1>Mon Pokédex</h1>
      <button onClick={() => setShowFavorites(!showFavorites)}>
        {showFavorites ? "Voir tous" : "Voir mes favoris"}
      </button>

      {displayedPokemons.length === 0 ? (
        <p>Aucun favori pour le moment.</p>
      ) : (
        <div style={{ display: "flex", flexWrap: "wrap", gap: "1rem" }}>
          {displayedPokemons.map((pokemon) => (
            <PokemonCard
              key={pokemon.id}
              name={pokemon.name}
              image={pokemon.image}
              type={pokemon.type}
              hp={pokemon.hp}
              isFavorite={favorites.includes(pokemon.id)}
              onToggleFavorite={() => handleToggleFavorite(pokemon.id)}
            />
          ))}
        </div>
      )}
    </div>
  );
}

export default App;
```

</details>
