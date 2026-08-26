`JSX` vous permet d'écrire un balisage de type `HTML` dans un fichier `JavaScript`, en gardant la logique de rendu et le contenu au même endroit. Parfois, vous voudrez ajouter un peu de logique JavaScript ou référencer une propriété dynamique à l'intérieur de ce balisage. Dans cette situation, vous pouvez utiliser des **accolades** dans votre JSX pour ouvrir une fenêtre vers JavaScript.

--

## Passer des chaînes avec des guillemets

```jsx
function Avatar() {
  return (
    <img
      className="avatar"
      src="https://i.imgur.com/7vQD0fPs.jpg"
      alt="Gregorio Y. Zara"
    />
  );
}
```

```jsx
function Avatar() {
  const avatar = "https://i.imgur.com/7vQD0fPs.jpg";
  const description = "Gregorio Y. Zara";
  return <img className="avatar" src={avatar} alt={description} />;
}
```

Ici, `"https://i.imgur.com/7vQD0fPs.jpg"` et `"Gregorio Y. Zara"` sont passés sous forme de chaînes de caractères.

--

Cela va nous permettre d'utiliser des expressions JavaScript valides directement dans notre JSX pour :

- afficher des variables,
- exécuter des fonctions,
- afficher des tableaux,
- faire des maths,
- modifier des chaînes de caractères

--

### Exemple

```jsx
function App() {
  const firstName = "Joe";
  const lastName = "Schmoe";

  return (
    <h1>
      Hello {firstName} {lastName}!
    </h1>
  );
}
```

--

```jsx
function Component() {
  const name = "Bob";
  const multiply = (x, y) => x * y;
  const specialClass = "header";
  return (
    <div>
      {/* affichage d'une variable */}
      <h1 className={specialClass}>Hello {name}</h1>
      {/* appel d'une fonction */}
      <p>2 * 3 = {multiply(2, 3)}</p>
      {/* affichage d'un tableau */}
      <p> My friends list: {["Alice", "Bob", "Charlie"]}</p>
    </div>
  );
}
```

--

### Exercice 4

Compléter le code

```jsx
function Banner() {
  const title = "La maison jungle";
  // retourne un élément h1 avec le titre en capitale
  return ...;
}
```

> **LA MAISON JUNGLE**

--

<details>
<summary>Solution</summary>

```jsx
function Banner() {
  const title = "La maison jungle";
  return <h1>{title.toUpperCase()}</h1>;
}

export default Banner;
```

</details>

--

### Exercice 5

Créer un composant `Cart`

> **Panier**
>
> - Monstera : 8€
> - Lierre : 10€
> - Fleurs : 15€
>
> Total : 33€

--

<details>
<summary>Solution</summary>

--

```jsx
function Cart() {
  const monsteraPrice = 8;
  const ivyPrice = 10;
  const flowerPrice = 15;
  return (
    <div>
      <h2>Panier</h2>
      <ul>
        <li>Monstera : {monsteraPrice}€</li>
        <li>Lierre : {ivyPrice}€</li>
        <li>Fleurs : {flowerPrice}€</li>
      </ul>
      Total : {monsteraPrice + ivyPrice + flowerPrice}€
    </div>
  );
}

export default Cart;
```

</details>
```
