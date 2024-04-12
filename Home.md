# agrix-advisor

This template should help get you started developing with Vue 3 in Vite.

## Recommended IDE Setup

[VSCode](https://code.visualstudio.com/) + [Volar](https://marketplace.visualstudio.com/items?itemName=Vue.volar) (and disable Vetur) + [TypeScript Vue Plugin (Volar)](https://marketplace.visualstudio.com/items?itemName=Vue.vscode-typescript-vue-plugin).

## Customize configuration

See [Vite Configuration Reference](https://vitejs.dev/config/).

## Project Setup

```sh
npm install
```

### Compile and Hot-Reload for Development

```sh
npm run dev
```

### Compile and Minify for Production

```sh
npm run build
```
# Bienvenu au Wiki du projet **OGPA**
***

 Cette documentation consiste à présenter de manière technique le projet OGPA. OGPA signifie Outil de Gestion des Projets Agricoles. Pour une meilleure compréhension de la plateforme, veuillez consulter son guide d'utilisation : [OGPA Guide d'utilisation](https://docs.google.com/document/d/18O7j9M_F_p6R4t_qZ8aNG88efev4IkEY/edit).
***
Soit l'arborescence principale du projet :

├───📁 .firebase/
├───📁 .github/
├───📁 .vscode/
├───📁 public/
├───📁 src/
├───📄 .firebaserc
├───📄 .gitignore
├───📄 firebase.json
├───📄 index.html
├───📄 package-lock.json
├───📄 package.json
├───📄 README.md
├───📄 static.json
└───📄 vite.config.js

├───📁 .firebase/
Le dossier 📁 .firebase contient des fichiers cachés pour Firebase Hosting, un service qui vous permet de déployer et d'héberger votre application Vue.js sur le Web. Ces fichiers de cache utilisés par Firebase Hosting sont des fichiers qui sont générés et utilisés pour améliorer les performances de votre application web.

├───📁 .github/
Le dossier 📁 .github/ contient des fichiers de configuration pour GitHub Actions, une fonctionnalité d'automatisation de workflow intégrée à GitHub. Spécifiquement, le fichier firebase-hosting-push.yml dans le sous-dossier workflows définit un workflow GitHub Actions automatisé pour déployer votre application Vue.js sur Firebase Hosting.

├───📁 .vscode/
Le dosiier 📁 .vscode/ est un dossier spécial qui contient des fichiers de configuration et d'extensions spécifiques au projet à l'éditeur de code.Ce dossier et son fichier facilitent la gestion des extensions requises et recommandées pour le projet, contribuant ainsi à un environnement de développement cohérent, efficace et productif.

├───📁 public/
Le dossier 📁 public/  joue un rôle crucial dans le déploiement de notre application web. Il sert de répertoire racine pour tous les fichiers et ressources statiques qui seront accessibles par les utilisateurs lorsqu'ils visitent votre site web. Le dossier public contient généralement une arborescence de sous-dossiers et de fichiers organisés de manière logique.

├───📁 src/
Le dossier 📁 src/ joue un rôle central dans le développement de l'application. Il sert de conteneur pour tous les fichiers source liés au code de votre application Vue.js. Le dossier 📁 src/ contient généralement une arborescence de sous-dossiers et de fichiers organisés de manière logique pour refléter la structure modulaire de l'application. les fichiers du dossier 📁 src/ sont compilés et transformés en code JavaScript et CSS utilisable par le navigateur. Les outils de développement tels que npm run dev ou yarn dev surveillent les modifications apportées aux fichiers dans le dossier src et déclenchent automatiquement une recompilation et un rechargement de la page web pour refléter les changements.
