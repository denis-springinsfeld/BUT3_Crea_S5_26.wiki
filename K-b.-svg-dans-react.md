# Utiliser des SVG dans React

## 2 méthodes principales

### 1. Composant React (JSX) ✅ Recommandé

Transformer le SVG en composant React.

**Fichier SVG brut :**

```xml
<svg xmlns="http://www.w3.org/2000/svg" width="20" height="20">
  <path fill="#178FF5" d="M18.896 0H1.104..." />
</svg>
```

**Composant React (`.jsx`) :**

```jsx
export default function IconFacebook({ className }) {
  return (
    <svg
      xmlns="http://www.w3.org/2000/svg"
      width="20"
      height="20"
      className={className}
    >
      <path fill="#178FF5" d="M18.896 0H1.104..." />
    </svg>
  );
}
```

**Utilisation :**

```jsx
import IconFacebook from "./assets/icons/IconFacebook";

<IconFacebook className="w-5 h-5" />;
```

#### ⚠️ Différences HTML → JSX

| HTML (SVG natif) | JSX (React)   |
| ---------------- | ------------- |
| `fill-rule`      | `fillRule`    |
| `clip-path`      | `clipPath`    |
| `stroke-width`   | `strokeWidth` |
| `fill-opacity`   | `fillOpacity` |
| `class`          | `className`   |
| `xmlns:xlink`    | `xmlnsXlink`  |

> En JSX, tous les attributs SVG avec un tiret (`-`) deviennent du **camelCase**.

#### Avantages

- Manipulation dynamique des props (`color`, `size`, `className`)
- Pas de requête HTTP supplémentaire
- Tree-shaking automatique (SVG non utilisé = non inclus dans le bundle)
- Accès au DOM React (événements, refs, animations)

#### Inconvénients

- Conversion manuelle nécessaire (HTML → JSX)
- Le SVG est dans le bundle JS (pas mis en cache séparément)

---

### 2. Import comme image (`<img>`)

Le SVG est importé comme un fichier statique. Vite retourne son URL.

```jsx
import logo from "./assets/images/icon-facebook.svg";

<img src={logo} alt="Facebook" width="20" height="20" />;
```

#### Avantages

- Simple, pas de conversion nécessaire
- Fichier SVG mis en cache par le navigateur
- Garde le bundle JS léger

#### Inconvénients

- ❌ Pas de manipulation dynamique (couleur, taille via CSS)
- ❌ Requête HTTP supplémentaire
- ❌ Pas d'accès au DOM SVG

---

## Résumé : quelle méthode choisir ?

| Critère                          | Composant JSX | `<img>` |
| -------------------------------- | :-----------: | :-----: |
| Changer la couleur dynamiquement |      ✅       |   ❌    |
| Passer des `className` / props   |      ✅       |   ❌    |
| Animations CSS/JS sur les paths  |      ✅       |   ❌    |
| Mise en cache navigateur         |      ❌       |   ✅    |
| Bundle JS léger                  |      ❌       |   ✅    |
| Simplicité                       |      ⚠️       |   ✅    |

> **Règle simple :** si le SVG doit être **interactif ou personnalisable** → composant JSX.
> Si c'est juste une **image décorative statique** → `<img>`.

---

[Heroicons](https://heroicons.com/)
[Heroicons React](https://heroicons.dev)
[React Icons](https://react-icons.github.io/react-icons/)
