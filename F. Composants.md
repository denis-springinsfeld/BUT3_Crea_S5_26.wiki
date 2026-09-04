**Écrivez du code modulaire avec les composants en JSX**

Les composants sont l'un des concepts fondamentaux de React.

Une interface est toujours constituée de différents éléments : des boutons, des listes, des titres, des sous-titres. Une fois rassemblés, ces éléments constituent une interface utilisateur ou UI.

Dans React, ces éléments sont appelés des **composants**. Ils contiennent tout ce qui est nécessaire à leur fonctionnement : la structure, les styles et le comportement de l'élément. Indépendants et autonomes, ils peuvent être imbriqués les uns dans les autres pour créer des interfaces plus complexes et réutilisés dans plusieurs parties de l'application. Pour rappel, un des fondements de React est la **composition** : l'architecture d'une application repose sur l'assemblage de ces composants, qu'ils soient simples ou complexes.

**Les composants React sont des fonctions JavaScript qui retournent du JSX.**

--

## Votre premier composant :

```jsx
function Avatar() {
  return <img src="https://i.imgur.com/MK3eW3Am.jpg" alt="Katherine Johnson" />;
}

function App() {
  return <Avatar />;
}
export default App;
```

--

> [!NOTE]
>
> - Les composants React sont des fonctions JavaScript classiques, mais leurs noms doivent commencer par une **Majuscule**.
> - Le composant renvoie un élément (ici une `<img />` balise avec les attributs `src` et `alt`), cet élément est écrit comme du HTML, mais c'est du Javascript en réalité ! Cette syntaxe s'appelle **JSX** et vous permet d'intégrer le balisage dans JavaScript.
> - Les instructions de `return` peuvent être écrites sur une seule ligne, mais si votre balisage est écrit sur plusieurs lignes, vous devez l'envelopper entre parenthèses.

--

```jsx
return <img src="https://i.imgur.com/MK3eW3As.jpg" alt="Katherine Johnson" />;
```

```jsx
return (
  <div>
    <img src="https://i.imgur.com/MK3eW3As.jpg" alt="Katherine Johnson" />
  </div>
);
```

Sans parenthèses, tout code sur les lignes après `return` sera ignoré !

--

## Exercice 2 : Votre premier composant

- À partir de l'exercice 1, créer un composant `Profil`.
- Rendre ce composant sur la page.
- Rendre plusieurs composants `Profil`

> [!TIP]
> Un composant est une fonction dont le nom commence par une majuscule et qui retourne du JSX.

--

<details>
<summary>Solution</summary>

```jsx
function Profil() {
  return (
    <div>
      <h1>Hedy Lamarr's Todos</h1>
      <img
        src="https://i.imgur.com/yXOvdOSs.jpg"
        alt="Hedy Lamarr"
        className="photo"
      />
      <ul>
        <li>Invent new traffic lights</li>
        <li>Rehearse a movie scene</li>
        <li>Improve the spectrum technology</li>
      </ul>
    </div>
  );
}

function App() {
  return (
    <>
      <Profil />
      <Profil />
      <Profil />
    </>
  );
}

export default App;
```

</details>

--

## Organiser ses composants

En React, chaque composant est généralement placé dans son propre fichier. Cela facilite la lisibilité, la réutilisation et la maintenance du code.

### Architecture recommandée de `src/`

```bash
src/
├── components/
│   └── Profil.jsx
├── App.jsx
├── index.css
└── main.jsx
```

### `Profil.jsx`

```jsx
// components/Profil.jsx
function Profil() {
  return (
    <div>
      <h1>Hedy Lamarr's Todos</h1>
      <img
        src="https://i.imgur.com/yXOvdOSs.jpg"
        alt="Hedy Lamarr"
        className="photo"
      />
      <ul>
        <li>Invent new traffic lights</li>
        <li>Rehearse a movie scene</li>
        <li>Improve the spectrum technology</li>
      </ul>
    </div>
  );
}

export default Profil;
```

### `App.jsx`

```jsx
// App.jsx
import Profil from "./components/Profil";

function App() {
  return (
    <>
      <Profil />
      <Profil />
      <Profil />
    </>
  );
}

export default App;
```

> [!NOTE]
> Un composant exporté avec `export default` s'importe sans accolades : `import Profil from "./components/Profil"`.

## Imbrication de composants

Il est possible d'imbriquer des composants dans des composants.

### Exercice 3

- Créer un composant `Button` dans `src/components/Button.jsx`
- Ajouter ce composant `Button` dans le composant `Profil`
- Mettre à jour l'architecture de `src/` en conséquence

--

<details>
<summary>Solution</summary>

Architecture mise à jour :

```bash
src/
├── components/
│   ├── Button.jsx
│   └── Profil.jsx
├── App.jsx
├── index.css
└── main.jsx
```

```jsx
// components/Button.jsx
function Button() {
  return <button>Click Me</button>;
}

export default Button;
```

```jsx
// components/Profil.jsx
import Button from "./Button";

function Profil() {
  return (
    <div className="profil">
      <h1>Hedy Lamarr's Todos</h1>
      <img
        src="https://i.imgur.com/yXOvdOSs.jpg"
        alt="Hedy Lamarr"
        className="photo"
      />
      <ul>
        <li>Invent new traffic lights</li>
        <li>Rehearse a movie scene</li>
        <li>Improve the spectrum technology</li>
      </ul>
      <Button />
    </div>
  );
}

export default Profil;
```

```jsx
// App.jsx
import Profil from "./components/Profil";

function App() {
  return <Profil />;
}

export default App;
```

</details>
