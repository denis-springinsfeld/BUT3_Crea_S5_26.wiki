Il est possible de transmettre des données via les **Props**.
Ce sont des paramètres passés à un composant. Les props sont passées au composant à l'aide des attributs HTML.

```jsx
function User(props) {
  return <div>Hi, my name is {props.name}!</div>;
}

function App() {
  return (
    <div>
      <User name="Alice" />
      <User name="Bob" />
      <User name="Charlie" />
    </div>
  );
}
```

--

## Exercice 6

Créer un composant `User` prenant en Props : name , un lien vers une photo, un age et un plat préféré.

> **Hi, my name is John Do !**
>
> ![john Do](https://i.imgur.com/7vQD0fPs.jpg)
>
> Age: 30
>
> Favorite food: Fruits

--

<details>
<summary>Solution</summary>

```bash
src/
├── components/
│   └── User.jsx
├── App.jsx
├── index.css
└── main.jsx
```

```jsx
// components/User.jsx
function User(props) {
  return (
    <section>
      <p>Hi, my name is {props.name}!</p>
      <img src={props.avatar} alt={props.name} />
      <p>Age: {props.age}</p>
      <p>Favorite food: {props.favoriteFood}</p>
    </section>
  );
}

export default User;
```

```jsx
// App.jsx
import User from "./components/User";

function App() {
  return (
    <div>
      <User
        name="John Do"
        avatar="https://i.imgur.com/7vQD0fPs.jpg"
        age={30}
        favoriteFood="Fruits"
      />
    </div>
  );
}

export default App;
```

</details>

--

## Déstructuration

Plutôt que d'accéder aux props via `props.name`, on peut les déstructurer directement dans les paramètres de la fonction.

```jsx
function User({ name, avatar, age, favoriteFood }) {
  return (
    <section>
      <p>Hi, my name is {name}!</p>
      <img src={avatar} alt={name} />
      <p>Age: {age}</p>
      <p>Favorite food: {favoriteFood}</p>
    </section>
  );
}

export default User;
```

### Exercice 7

Réécrire le composant `User` de l'exercice 6 en utilisant la déstructuration des props.

--

<details>
<summary>Solution</summary>

```jsx
// components/User.jsx
function User({ name, avatar, age, favoriteFood }) {
  return (
    <section>
      <p>Hi, my name is {name}!</p>
      <img src={avatar} alt={name} />
      <p>Age: {age}</p>
      <p>Favorite food: {favoriteFood}</p>
    </section>
  );
}

export default User;
```

</details>

--

## Props `children`

`children` est une prop spéciale qui contient tout ce qui est placé **entre les balises ouvrante et fermante** du composant.

```jsx
function Button({ children }) {
  return <button>{children}</button>;
}

function App() {
  return (
    <div>
      <Button>Click me!</Button>
      <Button>Push!</Button>
    </div>
  );
}
```

### Exercice 8

Créer un composant `Card` qui utilise `children` pour afficher n'importe quel contenu dans une boîte.

> **Titre de la carte**
>
> Contenu libre : texte, images, listes...

> [!TIP]
> `Card` ne doit pas connaître son contenu à l'avance.

--

<details>
<summary>Solution</summary>

```jsx
// components/Card.jsx
function Card({ children }) {
  return <div className="card">{children}</div>;
}

export default Card;
```

```jsx
// App.jsx
import Card from "./components/Card";

function App() {
  return (
    <Card>
      <h2>Titre de la carte</h2>
      <p>Contenu libre : texte, images, listes...</p>
    </Card>
  );
}

export default App;
```

</details>

--

## Composition et props drilling

### Le problème : props drilling

Le **props drilling** survient quand on doit faire passer une prop à travers plusieurs composants intermédiaires qui n'en ont pas besoin, juste pour atteindre un composant enfant profond.

```jsx
// username doit traverser Layout et Header sans qu'ils l'utilisent vraiment
function App() {
  const username = "Alice";
  return <Layout username={username} />;
}

function Layout({ username }) {
  return <Header username={username} />;
}

function Header({ username }) {
  return <p>Bienvenue, {username}</p>;
}
```

--

### La solution : composition avec `children`

Plutôt que de faire descendre les données, on **injecte directement les composants** là où ils sont nécessaires.

```jsx
function App() {
  const username = "Alice";
  return (
    <Layout>
      <Header username={username} />
    </Layout>
  );
}

function Layout({ children }) {
  return <div className="layout">{children}</div>;
}

function Header({ username }) {
  return <p>Bienvenue, {username}</p>;
}
```

> [!NOTE]
> `Layout` ne sait plus rien de `username` — il reçoit juste des `children` à afficher. C'est le principe de **composition** : les composants parents délèguent leur contenu plutôt que de transmettre des données.
