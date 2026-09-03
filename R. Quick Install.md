# Quick Install

---

## 1. Créer le projet React + Vite

```bash
npm create vite@latest mon-projet -- --template react
cd mon-projet
npm install
```

---

## 2. Ajouter Tailwind CSS

```bash
npm install tailwindcss @tailwindcss/vite
```

**`vite.config.js`**

```js
import { defineConfig } from "vite";
import react from "@vitejs/plugin-react";
import tailwindcss from "@tailwindcss/vite";

export default defineConfig({
  plugins: [react(), tailwindcss()],
});
```

**`src/index.css`** — remplacer tout le contenu par :

```css
@import "tailwindcss";
```

Supprimer `src/App.css` et retirer son import dans `App.jsx`.

> **Extensions VSCode recommandées :**
>
> - [Tailwind CSS IntelliSense](https://marketplace.visualstudio.com/items?itemName=bradlc.vscode-tailwindcss)
> - Prettier + tri automatique des classes : `npm install -D prettier prettier-plugin-tailwindcss`

---

## 3. Déployer sur GitHub Pages

### Configuration Vite

**`vite.config.js`** — ajouter `base` avec le nom du dépôt :

```js
import { defineConfig } from "vite";
import react from "@vitejs/plugin-react";
import tailwindcss from "@tailwindcss/vite";

export default defineConfig({
  plugins: [react(), tailwindcss()],
  base: "/<NOM-DU-REPO>/",
});
```

### Activer GitHub Pages

Dans le dépôt GitHub : **Settings → Pages → Source → GitHub Actions**

### Créer le workflow

Créer le fichier `.github/workflows/deploy.yml` :

```yml
name: Deploy static content to Pages

on:
  push:
    branches: ["main"]
  workflow_dispatch:

permissions:
  contents: read
  pages: write
  id-token: write

concurrency:
  group: "pages"
  cancel-in-progress: true

jobs:
  deploy:
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: lts/*
          cache: "npm"
      - run: npm ci
      - run: npm run build
      - uses: actions/configure-pages@v4
      - uses: actions/upload-pages-artifact@v3
        with:
          path: "./dist"
      - id: deployment
        uses: actions/deploy-pages@v4
```

### Pousser et vérifier

```bash
git add .
git commit -m "deploy"
git push
```

Le site sera disponible sur `https://<USERNAME>.github.io/<NOM-DU-REPO>/`
Suivre l'état du déploiement dans l'onglet **Actions** du dépôt.
