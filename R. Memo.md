# Mémo React

---

## Composant

```jsx
function MonComposant() {
  return <h1>Hello !</h1>;
}

export default MonComposant;
```

- Nom en **PascalCase**
- Retourne du **JSX**
- Un seul élément racine (utiliser `<>...</>` si besoin)

---

## JSX — règles essentielles

```jsx
// ✅ Un seul élément racine
return (
  <div>
    <h1>Titre</h1>
    <p>Paragraphe</p>
  </div>
);

// ✅ Fragment si pas de balise parente
return (
  <>
    <h1>Titre</h1>
    <p>Paragraphe</p>
  </>
);

// class → className | for → htmlFor | onclick → onClick
<div className="card">...</div>
<img src="..." alt="..." />   {/* balises auto-fermantes */}
```

---

## JS dans le JSX — accolades `{}`

```jsx
const name = "Alice";
const price = 9.99;

return (
  <div>
    <p>{name}</p>
    <p>{price * 2} €</p>
    <p>{name.toUpperCase()}</p>
  </div>
);
```

---

## Props

```jsx
// Définition
function Card({ title, description }) {
  return (
    <div>
      <h2>{title}</h2>
      <p>{description}</p>
    </div>
  );
}

// Utilisation
<Card title="React" description="Une bibliothèque JS" />;
```

> Props = **lecture seule**, jamais modifiées dans le composant enfant.

---

## Children

```jsx
function Card({ children }) {
  return <div className="card">{children}</div>;
}

<Card>
  <h2>Titre</h2>
  <p>Contenu libre</p>
</Card>;
```

---

## Conditions

```jsx
// if
if (isLoggedIn) return <p>Bienvenue !</p>;
return <p>Accès refusé</p>;

// ternaire
{
  isLoggedIn ? <p>Bienvenue !</p> : <p>Accès refusé</p>;
}

// && (affiche seulement si vrai)
{
  isLoggedIn && <p>Bienvenue !</p>;
}
```

---

## Listes — `.map()`

```jsx
const fruits = ["Pomme", "Banane", "Cerise"];

return (
  <ul>
    {fruits.map((fruit) => (
      <li key={fruit}>{fruit}</li>
    ))}
  </ul>
);
```

> Toujours ajouter une prop **`key` unique** sur l'élément retourné par `.map()`.

---

## Styles

```jsx
// Inline
<div style={{ color: "red", fontSize: "1.5rem" }}>Texte</div>

// Classe CSS externe
import "./Card.css";
<div className="card">...</div>

// CSS Module
import styles from "./Card.module.css";
<div className={styles.card}>...</div>

// Tailwind CSS
<div className="bg-white rounded-lg shadow p-4">...</div>
```

---

## Images

```jsx
// Import local (src/assets/)
import logo from "../assets/logo.png";
<img src={logo} alt="Logo" />

// URL externe
<img src="https://exemple.com/image.jpg" alt="..." />

// Dossier public/
<img src="/image.png" alt="..." />
```

---

## `useState`

```jsx
import { useState } from "react";

const [count, setCount] = useState(0); // nombre
const [name, setName] = useState(""); // chaîne
const [items, setItems] = useState([]); // tableau
const [show, setShow] = useState(false); // booléen

// Modifier
setCount(count + 1);
setName("Alice");
setItems([...items, nouvelElement]); // ajouter
setItems(items.filter((i) => i.id !== id)); // supprimer
setItems(items.map((i) => (i.id === id ? { ...i, done: true } : i))); // modifier
```

> Les hooks s'appellent **uniquement au niveau supérieur** du composant.

---

## Événements

```jsx
// onClick
<button onClick={() => setCount(count + 1)}>+1</button>;

// Handler nommé (logique complexe)
function handleClick() {
  setCount(count + 1);
}
<button onClick={handleClick}>+1</button>;

// onChange — input contrôlé
const [value, setValue] = useState("");
<input value={value} onChange={(e) => setValue(e.target.value)} />;

// onSubmit — formulaire
function handleSubmit(e) {
  e.preventDefault();
  // traitement...
}
<form onSubmit={handleSubmit}>...</form>;
```

---

## `useEffect`

```jsx
import { useEffect } from "react";

// Au montage uniquement
useEffect(() => {
  // code
}, []);

// À chaque changement de `value`
useEffect(() => {
  // code
}, [value]);
```

---

## Fetch + `useEffect`

```jsx
import { useState, useEffect } from "react";

function UserList() {
  const [data, setData] = useState([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  useEffect(() => {
    fetch("https://api.exemple.com/users")
      .then((res) => {
        if (!res.ok) throw new Error("Erreur réseau");
        return res.json();
      })
      .then((json) => setData(json))
      .catch((err) => setError(err.message))
      .finally(() => setLoading(false));
  }, []);

  if (loading) return <p>Chargement...</p>;
  if (error) return <p>Erreur : {error}</p>;

  return (
    <ul>
      {data.map((item) => (
        <li key={item.id}>{item.name}</li>
      ))}
    </ul>
  );
}
```

---

## Structure de projet (Vite + React)

```
src/
├── assets/          ← images, fonts
├── components/      ← composants réutilisables
│   └── Card.jsx
├── App.jsx          ← composant racine
├── index.css        ← styles globaux
└── main.jsx         ← point d'entrée
```

---

## Commandes utiles

```bash
npm create vite@latest mon-projet -- --template react
cd mon-projet && npm install
npm run dev          # démarrer le serveur de développement
npm run build        # build de production
```
