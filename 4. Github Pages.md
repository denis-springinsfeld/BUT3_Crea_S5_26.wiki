Déployer une application React/Vite sur GitHub Pages. [Documentation ViteJS](https://vite.dev/guide/static-deploy)

Créer un dépôt GitHub pour votre projet et poussez votre code vers ce dépôt.

## Configuration de Vite

Configurer la base in `vite.config.js`.

```js
import { defineConfig } from "vite";
import react from "@vitejs/plugin-react";

export default defineConfig({
  plugins: [react()],
  base: "/<REPO>/", // Remplacez <REPO> par le nom de votre dépôt GitHub
});
```

> [!NOTE]
>
> - Déploiement sur `https://<USERNAME>.github.io/` → base = `'/'
> - Déploiement sur `https://<USERNAME>.github.io/<REPO>/` → base = `'/<REPO>/'`

## Activation de GitHub Pages

`[Paramètres → Pages]` Sous `Build and deployment`, ouvrez le dropdown `Source` et sélectionnez `GitHub Actions`.

GitHub déploiera maintenant votre site en utilisant un flux de travail GitHub Actions, ce qui est nécessaire car Vite nécessite une étape de build pour le déploiement.

## Création d'un Workflow

Créez un nouveau fichier dans votre dépôt à `.github/workflows/deploy.yml`. Vous pouvez également cliquer sur "create your own" à partir de l'étape précédente, ce qui générera un fichier de flux de travail de démarrage pour vous.

Voici un exemple de workflow qui installe les dépendances avec npm, construit le site et le déploie chaque fois que vous poussez des modifications vers la branche main :

> [!NOTE]
> Les identifiants SHA après `@` (ex: `actions/checkout@3d3c42e...`) sont des épinglages de version pour la sécurité. Le commentaire `# v7` indique la version correspondante.

```yml
# Simple workflow for deploying static content to GitHub Pages
name: Deploy static content to Pages

on:
  # Runs on pushes targeting the default branch
  push:
    branches: ["main"]

  # Allows you to run this workflow manually from the Actions tab
  workflow_dispatch:

# Sets the GITHUB_TOKEN permissions to allow deployment to GitHub Pages
permissions:
  contents: read
  pages: write
  id-token: write

# Allow one concurrent deployment
concurrency:
  group: "pages"
  cancel-in-progress: true

jobs:
  # Single deploy job since we're just deploying
  deploy:
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7
      - name: Set up Node
        uses: actions/setup-node@820762786026740c76f36085b0efc47a31fe5020 # v7
        with:
          node-version: lts/*
          cache: "npm"
      - name: Install dependencies
        run: npm ci
      - name: Build
        run: npm run build
      - name: Setup Pages
        uses: actions/configure-pages@45bfe0192ca1faeb007ade9deae92b16b8254a0d # v6
      - name: Upload artifact
        uses: actions/upload-pages-artifact@fc324d3547104276b827a68afc52ff2a11cc49c9 # v5
        with:
          # Upload dist folder
          path: "./dist"
      - name: Deploy to GitHub Pages
        id: deployment
        uses: actions/deploy-pages@cd2ce8fcbc39b97be8ca5fce6e763baed58fa128 # v5
```

## Déploiement

- Push vos modifications vers la branche main.
- GitHub Actions va automatiquement construire et déployer votre site sur GitHub Pages.
- Vous pouvez vérifier l'état de votre déploiement dans l'onglet Actions de votre dépôt.
- Une fois le déploiement terminé, vous pouvez accéder à votre site à l'URL fournie par GitHub Pages.
