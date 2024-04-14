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

Le dossier 📁 src/ joue un rôle central dans le développement de l'application. Il sert de conteneur pour tous les fichiers source liés au code de votre application Vue.js. Le dossier 📁 src/ contient généralement une arborescence de sous-dossiers et de fichiers organisés de manière logique pour refléter la structure modulaire de l'application. les fichiers du dossier 📁 src/ sont compilés et transformés en code JavaScript et CSS utilisable par le navigateur. Les outils de développement tels que npm ```npm run dev``` surveillent les modifications apportées aux fichiers dans le dossier 📁 src/ et déclenchent automatiquement une recompilation et un rechargement de la page web pour refléter les changements.

├───📄 .firebaserc

Le fichier 📄 .firebaserc joue un rôle crucial dans la configuration de l'outil de ligne de commande Firebase (Firebase CLI). Il permet de définir des paramètres par défaut pour l'authentification, la sélection de projet et d'autres options CLI. Il s'agit d'un fichier JSON qui contient des paires clé-valeur pour définir les options de configuration CLI.  le fichier 📄 .firebaserc est un outil précieux pour simplifier l'utilisation de Firebase CLI dans notre projet Firebase, en nous permettant de gérer l'authentification, de définir des paramètres par défaut et d'automatiser des tâches courantes, ce qui vous fait gagner du temps et améliore votre productivité. Dans notre cas, il est juste renseigné le nom du projet sur firebase :
{
  "projects": {
    "default": "agrix-chat"
  }
}

├───📄 .gitignore

Le fichier 📄 .gitignore est un fichier de configuration utilisé par Git pour spécifier les fichiers et les répertoires qui doivent être ignorés lors des opérations de suivi et de commit empêchant ainsi leur inclusion dans les commits et les mises à jour du dépôt. Le fichier 📄 .gitignore est un fichier important pour maintenir un dépôt Git propre et organisé. C'est un outil éssentiel pour gérer efficacement le suivi des modifications dans notre projet. Dans notre cas nous ignorons certains logs, dossiers et fichiers.

├───📄 firebase.json

Le fichier 📄 firebase.json joue un rôle crucial dans la configuration de notre application Firebase. Il contient des informations essentielles sur le projet, telles que les services Firebase activés, les règles de base de données et les paramètres de déploiement. Il s'agit d'un fichier JSON qui contient des paires clé-valeur pour définir les différentes configurations de notre application. l permet de définir et de gérer les paramètres de configuration de notre application, garantissant une expérience de développement fluide, un déploiement simplifié et une sécurité des données renforcée. Dans notre cas, il est constitué comme suit : 
![https://github.com/Barbie237/Barbie237/assets/90659365/99b19c0a-d628-43c1-996a-b2f3a0c7a3a0](FirebaseJson)

**hosting**: Ce bloc de clés définit les paramètres liés à l'hébergement Firebase.
**public** (chaîne de caractères): Définit le répertoire contenant les fichiers statiques de votre application Vue.js à déployer (par exemple, HTML, CSS, JavaScript). Dans ce cas, il est défini sur "dist";
**ignore** (tableau de chaînes de caractères): Spécifie une liste de fichiers et de modèles à exclure du déploiement. Voici ce qui est exclu dans notre cas: firebase.json, les fichiers cachés, le repertoire node 📁 node_modules.
**rewrites** (tableau d'objets): Définit les règles de réécriture pour le routage côté client dans une application monopage (SPA) constitué du champ source qui ne correspond à n'importe quel chemin et du champ destination qui en cas de route non correspondante, réécrit la requête vers /index.html. 

├───📄 index.html

le fichier 📄 index.html joue un rôle crucial en tant que point d'entrée de notre application web monopage (SPA). Il sert à initialiser l'environnement de l'application et à charger les composants Vue.js qui constituent l'interface utilisateur. Il s'agit d'un fichier HTML standard qui contient la structure de base de la page web, dans lequel notre application Vue.js s'exécute. Le fichier 📄 index.html agit comme le point d'entrée de votre application SPA, initialisant l'environnement, chargeant les composants Vue.js et intégrant les services Firebase.






