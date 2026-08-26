[Installation React JS avec ViteJS](https://vite.dev/guide/#scaffolding-your-first-vite-project)

## Installation Basique ReactJS avec ViteJS

- Création d'un répertoire `monProjet` que vous allez ouvrir dans votre éditeur de code (VSCode).

- Ouvrir un terminal dans ce répertoire et exécuter la commande suivante pour créer un projet React avec ViteJS :

```bash
# Installation du projet Vite dans le dossier courant - choisir React JS
npm create vite@latest .

◇  Package name:
│  monProjet
│
◇  Select a framework:
│  React
│
◇  Select a variant:
│  JavaScript
│
◇  Which linter to use?
│  ESLint
│
◇  Install with npm and start now?
│  Yes
```

- Création d'un projet

```bash
# Structure du projet :
my-project/
├── node_modules/
├── public/
├── src/
│   ├── assets/
│   ├── App.css
│   ├── App.jsx
│   ├── index.css
│   └── main.jsx
├── index.html
├── package-lock.json
├── package.json
├── README.md
└── vite.config.js
```

- lancer le projet en mode développement :

```bash
# Lancement du projet
npm run dev
```

`ViteJS` va lancer un serveur de développement et vous donner l'adresse locale pour visualiser votre projet dans le navigateur.

> [!TIP]
> Pour nommer le dossier directement ou utiliser un template :
>
> ```bash
> # Projet dans un nouveau dossier nommé
> npm create vite@latest mon-projet
> cd mon-projet
>
> # Avec le template react sans assistant interactif
> npm create vite@latest my-project -- --template react
> cd my-project
> ```
