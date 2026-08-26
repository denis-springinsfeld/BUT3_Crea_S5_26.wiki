La prop **`children`** permet de passer du contenu JSX directement **entre les balises ouvrante et fermante** d'un composant, comme en HTML.

--

## `children`

```jsx
function Card({ children }) {
  return (
    <div style={{ border: "1px solid #ccc", padding: "1rem" }}>{children}</div>
  );
}

function App() {
  return (
    <Card>
      <h2>Titre</h2>
      <p>Contenu de la carte.</p>
    </Card>
  );
}
```

> [!NOTE]
> `children` est une prop comme les autres, automatiquement remplie par React avec ce qui est placé entre les balises du composant.

--

## Composition de composants

`children` est la base du pattern de **composition** : on crée des composants "enveloppes" réutilisables qui ne savent pas à l'avance ce qu'ils contiendront.

```jsx
function Alert({ type, children }) {
  const colors = {
    info: "#d0eaff",
    success: "#d4edda",
    error: "#f8d7da",
  };

  return (
    <div
      style={{
        backgroundColor: colors[type],
        padding: "1rem",
        borderRadius: "4px",
      }}
    >
      {children}
    </div>
  );
}

function App() {
  return (
    <div>
      <Alert type="info">
        <strong>Info :</strong> Voici une information.
      </Alert>
      <Alert type="success">
        <strong>Succès !</strong> L'opération a réussi.
      </Alert>
      <Alert type="error">
        <strong>Erreur :</strong> Quelque chose a mal tourné.
      </Alert>
    </div>
  );
}
```

--

## Combiner `children` et d'autres props

`children` se combine naturellement avec d'autres props pour créer des composants flexibles.

```jsx
function Modal({ title, children }) {
  return (
    <div
      style={{ border: "1px solid #000", padding: "1rem", maxWidth: "400px" }}
    >
      <h2>{title}</h2>
      <hr />
      {children}
    </div>
  );
}

function App() {
  return (
    <Modal title="Confirmation">
      <p>Êtes-vous sûr de vouloir supprimer cet élément ?</p>
      <button>Confirmer</button>
      <button>Annuler</button>
    </Modal>
  );
}
```

--

## Exercice 18

Créer un composant `Section` qui :

- Accepte une prop `title` (string) affichée dans un `<h2>`.
- Affiche son `children` en dessous du titre.
- Accepte une prop optionnelle `color` (string) pour la couleur de fond (défaut : `"#f5f5f5"`).

Utiliser `Section` dans `App` pour afficher deux sections avec des contenus différents.

--

<details>
<summary>Solution</summary>

```jsx
function Section({ title, color = "#f5f5f5", children }) {
  return (
    <div
      style={{
        backgroundColor: color,
        padding: "1rem",
        marginBottom: "1rem",
        borderRadius: "8px",
      }}
    >
      <h2>{title}</h2>
      {children}
    </div>
  );
}

function App() {
  return (
    <div>
      <Section title="React" color="#d0eaff">
        <p>
          React est une bibliothèque JavaScript pour créer des interfaces
          utilisateur.
        </p>
      </Section>
      <Section title="Les composants">
        <p>
          Les composants sont des morceaux de code autonomes et réutilisables.
        </p>
        <ul>
          <li>Props</li>
          <li>State</li>
          <li>Children</li>
        </ul>
      </Section>
    </div>
  );
}

export default App;
```

</details>
