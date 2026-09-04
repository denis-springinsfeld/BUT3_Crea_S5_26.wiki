# Exercice Bilan — Todo List

Cet exercice récapitule les notions vues dans le cours : **composants**, **props**, **boucles**, **conditions**, **useState**, **événements** et **formulaire contrôlé**.

---

## Objectif

Créer une application de **liste de tâches** permettant d'ajouter, de cocher et de supprimer des tâches.

---

## Étape 1 — Afficher la liste

Créer un composant `TodoItem` qui reçoit les props suivantes :

| Prop   | Type      | Description                      |
| ------ | --------- | -------------------------------- |
| `text` | `string`  | Le texte de la tâche             |
| `done` | `boolean` | Si la tâche est complétée ou non |

Afficher le texte en ~~barré~~ (`text-decoration: line-through`) quand `done` vaut `true`.

Dans `App`, déclarer le state suivant et afficher la liste avec `.map()` :

```jsx
const [todos, setTodos] = useState([
  { id: 1, text: "Apprendre React", done: false },
  { id: 2, text: "Faire l'exercice bilan", done: false },
  { id: 3, text: "Pousser sur GitHub", done: false },
]);
```

**Résultat attendu :** une liste de 3 tâches affichées avec leur texte.

---

## Étape 2 — Cocher et supprimer une tâche

Ajouter dans chaque `TodoItem` :

- Une **case à cocher** (`<input type="checkbox" />`) liée à `done` qui bascule l'état de la tâche.
- Un **bouton "Supprimer"** qui retire la tâche de la liste.

Passer les fonctions nécessaires en props depuis `App`.

```jsx
// Basculer le done d'une tâche
setTodos(todos.map((t) => (t.id === id ? { ...t, done: !t.done } : t)));

// Supprimer une tâche
setTodos(todos.filter((t) => t.id !== id));
```

**Résultat attendu :** chaque tâche peut être cochée (texte barré) et supprimée.

---

## Étape 3 — Ajouter une nouvelle tâche

En haut de la liste, ajouter un **formulaire contrôlé** composé d'un `<input type="text" />` et d'un bouton **"Ajouter"**.

- Le champ est lié à un state `inputValue`.
- Au clic sur "Ajouter" (ou à la soumission du formulaire), la tâche est ajoutée à la liste et le champ est vidé.
- Si le champ est vide, ne pas ajouter de tâche.

```jsx
// Ajouter une tâche avec un id unique
setTodos([...todos, { id: Date.now(), text: inputValue, done: false }]);
setInputValue("");
```

**Résultat attendu :** on peut saisir du texte, appuyer sur "Ajouter" et voir la tâche apparaître dans la liste.

> [!TIP]
> Utiliser `onSubmit` sur le `<form>` et penser à appeler `e.preventDefault()` pour éviter le rechargement de la page.

---

<details>
<summary>Solution complète</summary>

```
src/
├── App.jsx
└── components/
    └── TodoItem.jsx
```

**`TodoItem.jsx`**

```jsx
function TodoItem({ text, done, onToggle, onDelete }) {
  return (
    <li style={{ display: "flex", gap: "0.5rem", alignItems: "center" }}>
      <input type="checkbox" checked={done} onChange={onToggle} />
      <span style={{ textDecoration: done ? "line-through" : "none" }}>
        {text}
      </span>
      <button onClick={onDelete}>Supprimer</button>
    </li>
  );
}

export default TodoItem;
```

**`App.jsx`**

```jsx
import { useState } from "react";
import TodoItem from "./components/TodoItem";

function App() {
  const [todos, setTodos] = useState([
    { id: 1, text: "Apprendre React", done: false },
    { id: 2, text: "Faire l'exercice bilan", done: false },
    { id: 3, text: "Pousser sur GitHub", done: false },
  ]);
  const [inputValue, setInputValue] = useState("");

  function handleToggle(id) {
    setTodos(todos.map((t) => (t.id === id ? { ...t, done: !t.done } : t)));
  }

  function handleDelete(id) {
    setTodos(todos.filter((t) => t.id !== id));
  }

  function handleSubmit(e) {
    e.preventDefault();
    if (inputValue.trim() === "") return;
    setTodos([...todos, { id: Date.now(), text: inputValue, done: false }]);
    setInputValue("");
  }

  return (
    <div>
      <h1>Ma Todo List</h1>

      <form onSubmit={handleSubmit} style={{ display: "flex", gap: "0.5rem" }}>
        <input
          type="text"
          value={inputValue}
          onChange={(e) => setInputValue(e.target.value)}
          placeholder="Nouvelle tâche..."
        />
        <button type="submit">Ajouter</button>
      </form>

      <ul>
        {todos.map((todo) => (
          <TodoItem
            key={todo.id}
            text={todo.text}
            done={todo.done}
            onToggle={() => handleToggle(todo.id)}
            onDelete={() => handleDelete(todo.id)}
          />
        ))}
      </ul>
    </div>
  );
}

export default App;
```

</details>
