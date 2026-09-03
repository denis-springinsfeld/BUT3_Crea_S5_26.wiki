# Rendu conditionnel

En plus de nous permettre de faire des listes de composants, le JSX nous permet également d'afficher des éléments de manière conditionnelle dans nos composants.

- `if` statement
- `ternary` operator
- `&&` operator

--

### Instruction `if`

```jsx
const ValidPasswordMsg = () => {
  return <p>Valid password 🙂</p>;
};
const InvalidPasswordMsg = () => {
  return <p>Invalid password 😕</p>;
};

const Password = ({ value }) => {
  if (value) {
    return <ValidPasswordMsg />;
  }
  return <InvalidPasswordMsg />;
};
```

--

### Condition ternaire

```jsx
const Password = ({ value }) => {
  return <div>{value ? <ValidPasswordMsg /> : <InvalidPasswordMsg />}</div>;
};
```

--

### Opérateur `&&`

```jsx
const Emoticon = ({ value }) => {
  return <div>{value && <span>😃</span>}</div>;
};
```

### Exercice 9

- Créer un composant `Greeting` qui reçoit une prop `isLoggedIn`.
- Afficher `"Bienvenue !"` si l'utilisateur est connecté, `"Accès refusé"` sinon.
- Utiliser les trois syntaxes : `if`, ternaire, `&&`.

--

<details>
<summary>Solution</summary>

```jsx
// avec if
function Greeting({ isLoggedIn }) {
  if (isLoggedIn) return <p>Bienvenue !</p>;
  return <p>Accès refusé</p>;
}

// avec ternaire
function Greeting({ isLoggedIn }) {
  return <p>{isLoggedIn ? "Bienvenue !" : "Accès refusé"}</p>;
}

// avec &&
function Greeting({ isLoggedIn }) {
  return (
    <div>
      {isLoggedIn && <p>Bienvenue !</p>}
      {!isLoggedIn && <p>Accès refusé</p>}
    </div>
  );
}

export default Greeting;
```

</details>

--

## Listes avec `map()`

`function map()` permet de créer une liste de composants à partir d'un tableau de données.

La méthode JavaScript `map()` passe sur chaque élément d'un tableau. Elle lui applique une fonction, et renvoie un nouveau tableau contenant les résultats de cette fonction appliquée sur chaque élément.

```jsx
const numbers = [1, 2, 3, 4, 5];
const doubledNumbers = numbers.map((number) => number * 2);
console.log(doubledNumbers);
// [2, 4, 6, 8, 10]
```

--

```jsx
function App() {
  const numbers = [1, 2, 3, 4, 5];
  return (
    <ul>
      {numbers.map((number) => (
        <li key={number}>{number}</li>
      ))}
    </ul>
  );
}
```

Dans notre cas, elle va nous permettre de prendre une liste de données, et de la transformer en liste de composants.

La méthode `map()` permet facilement d'itérer sur des données et de retourner un tableau d'éléments. Comme elle, les méthodes `forEach()`, `filter()`, `reduce()`, etc., qui permettent de manipuler des tableaux, seront également vos alliés en React.

--

```jsx
const data = [
  { id: "1a", name: "Monstera", price: 15 },
  { id: "1b", name: "Ficus lyrata", price: 16 },
  { id: "2a", name: "Calathea", price: 14 },
  { id: "2b", name: "Olivier", price: 19 },
];

function PlantItem({ name, price }) {
  return (
    <li>
      {name} — {price}€
    </li>
  );
}

function PlantList() {
  return (
    <ul>
      {data.map((plant) => (
        <PlantItem key={plant.id} name={plant.name} price={plant.price} />
      ))}
    </ul>
  );
}
```

--

> [!NOTE]
>
> - La `key` doit être **unique** au sein du tableau.
> - Elle doit être **stable** dans le temps (ne pas utiliser l'index si la liste peut changer).
> - Préférer l'`id` de la donnée source.
> - La `key` se place sur l'**élément retourné par `map()`**, pas à l'intérieur du composant.

--

```jsx
function ShoppingList() {
  return (
    <ul>
      {plantList.map((plant, index) => (
        <PlantItem key={`${plant}-${index}`} name={plant} />
      ))}
    </ul>
  );
}
```

### Exercice 10

À partir du tableau `data` ci-dessus, afficher la liste des plantes avec leur prix.

> [!TIP]
> Utiliser `map()` avec `key={plant.id}`.

--

<details>
<summary>Solution</summary>

```jsx
function PlantList() {
  return (
    <ul>
      {data.map((plant) => (
        <PlantItem key={plant.id} name={plant.name} price={plant.price} />
      ))}
    </ul>
  );
}

export default PlantList;
```

</details>

--

## Condition + liste

### Exercice 11

Créer un composant `Cart` qui :

- affiche `"Panier vide"` si la liste est vide
- sinon affiche les articles et le total

--

<details>
<summary>Solution</summary>

```jsx
const items = [
  { id: 1, name: "Monstera", price: 15 },
  { id: 2, name: "Lierre", price: 10 },
  { id: 3, name: "Fleurs", price: 15 },
];

function Cart() {
  const total = items.reduce((sum, item) => sum + item.price, 0);
  return (
    <div>
      <h1>Panier 🛒</h1>
      {items.length === 0 ? (
        <p>Panier vide</p>
      ) : (
        <>
          <ul>
            {items.map((item) => (
              <li key={item.id}>
                {item.name} — {item.price}€
              </li>
            ))}
          </ul>
          <p>Total : {total}€</p>
        </>
      )}
    </div>
  );
}

export default Cart;
```

</details>
