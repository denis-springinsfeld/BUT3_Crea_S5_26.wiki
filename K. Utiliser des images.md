Dans le dossier `src`, créez un dossier `assets` et placez-y une image de votre choix.
Pour l’importer dans votre code, vous pouvez maintenant faire de la manière suivante:

```jsx
// On déclare en fait une variable logo à laquelle on assigne le contenu de notre image.

import logo from "../assets/logo.png";
import "../styles/Banner.css";

function Banner() {
  const title = "La maison jungle";
  return (
    <div className="lmj-banner">
      <img src={logo} alt="La maison jungle" className="lmj-logo" />
      <h1 className="lmj-title">{title}</h1>
    </div>
  );
}

export default Banner;
```

--

## Image externe — URL

Pour les images hébergées sur un serveur externe, passer l'URL directement dans `src`.

```jsx
function Avatar() {
  return <img src="https://i.imgur.com/yXOvdOSs.jpg" alt="Hedy Lamarr" />;
}
```

> [!WARNING]
> L'image dépend d'un serveur tiers — si l'URL change ou tombe, l'image disparaît.

--

## Image statique — `public/`

Les fichiers dans `public/` sont copiés tels quels dans le build sans traitement. On les référence avec un chemin absolu depuis la racine.

```jsx
function Favicon() {
  // vite.svg est dans public/vite.svg
  return <img src="/vite.svg" alt="Vite" />;
}
```

> [!NOTE]
> Utiliser `public/` pour les images référencées en dehors de JSX (Open Graph, favicons, `index.html`).

--

## Exercice 14

- Ajouter une image de votre choix dans `src/assets/`
- L'importer et l'afficher dans le composant `Banner` avec un titre

> [!TIP]
> L'import d'une image locale fonctionne comme n'importe quel import ES module.

--

<details>
<summary>Solution</summary>

```bash
src/
├── assets/
│   └── banner.jpg
├── components/
│   └── Banner.jsx
```

```jsx
// components/Banner.jsx
import bannerImg from "../assets/banner.jpg";

function Banner() {
  const title = "La maison jungle";
  return (
    <div className="banner">
      <img src={bannerImg} alt="La maison jungle" />
      <h1>{title}</h1>
    </div>
  );
}

export default Banner;
```

</details>
