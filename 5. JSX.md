Les équipes de React ont créé le **JSX**.

Syntaxe basée sur du JavaScript, qui permet de mêler HTML et JS.

--

Le JSX permet l'utilisation de la syntaxe ES6 pour les fonctions.

- gabarits littéraux (template literals) : `${variable}`
- fonction fléchée : `const maFonction = () => {}`
- déstructuration : `const {name, age} = person`
- spread operator : `const myArray = [1,2,3]; const newArray = [...myArray, 4, 5, 6];`
- operateurs ternaires : `const isTrue = true; const myVar = isTrue ? 'yes' : 'no';`
- operateurs logiques : `const myVar = isTrue && 'yes';`
- etc.

--

## Règles du JSX

JSX nous permet d'écrire du HTML dans du JavaScript.

Mais il y a quelques règles à respecter :

- **1. Renvoyer un seul élément racine** — un composant ne peut retourner qu'un seul élément parent
- **2. Fermez toutes les balises** — `<img />`, `<br />`, etc.
- **3. Utilisation du camelCase** — `className` au lieu de `class`, `onClick` au lieu de `onclick`

--

## Hello JSX !

Ouvrir le fichier `App.jsx` et écrire le code suivant :

```jsx
function App() {
  return <h1>Hello JSX!</h1>;
}

export default App;
```

Cette fonction est du JSX. Elle retourne un élément `<h1>`.

Comme dans le HTML, on peut ajouter des attributs à nos balises.

```jsx
function App() {
  return (
    <h1 id="title" className="header">
      Hello JSX!
    </h1>
  );
}
```

> [!WARNING]
> Utiliser `className` au lieu de `class` pour les classes CSS (le terme `class` est réservé en JavaScript).
> Le JSX ne peut **retourner qu'un seul élément**. Pour renvoyer plusieurs éléments d'un composant, enveloppez-les d'une seule balise parent.
> Si vous souhaitez écrire l'élément retourné sur plusieurs lignes, utilisez des parenthèses.

--

## Fragments

React met également à notre disposition un outil, les **Fragments**, si on veut wrapper deux composants dans un seul parent sans que le parent apparaisse dans le DOM.

```jsx
function App() {
  return (
    <>
      <h1 className="header">This is JSX</h1>
      <p>And this is a paragraph</p>
    </>
  );
}

export default App;
```

--

## Exercice 1 : Affiche la page suivante.

> **Hedy Lamarr's Todos**
>
> ![Hedy Lamarr](https://i.imgur.com/yXOvdOSs.jpg)
>
> - Invent new traffic lights
> - Rehearse a movie scene
> - Improve the spectrum technology

> [!TIP]
> `src="https://i.imgur.com/yXOvdOSs.jpg"`

--

<details>
<summary>Solution</summary>

```jsx
function App() {
  return (
    <>
      <h1>Hedy Lamarr's Todos</h1>
      <img src="https://i.imgur.com/yXOvdOSs.jpg" alt="Hedy Lamarr" />
      <ul>
        <li>Invent new traffic lights</li>
        <li>Rehearse a movie scene</li>
        <li>Improve the spectrum technology</li>
      </ul>
    </>
  );
}
```

</details>

---

## Utilisation de variables dans le JSX (Interpolation de variables)

Il est possible d'utiliser des **variables dans le JSX**, en les entourant de `{}`.

```jsx
const name = "Bob";
function App() {
  return <h1>Hello {name}!</h1>;
}
```

> [!TIP]
> Entre les accolades, vous pouvez mettre n'importe quelle expression JavaScript.

Il est possible d'utiliser des variables dans un attribut.

### Cas de l'attribut style :

```jsx
function App() {
  return <h1 style={{ color: "red" }}>Hello World!</h1>;
}
```

```jsx
const myStyle = {
  color: "red",
  fontSize: "1.2rem",
  backgroundColor: "lightgray",
};

function App() {
  return <h1 style={myStyle}>Hello World!</h1>;
}
```
