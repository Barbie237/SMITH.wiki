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

├───📄 package-lock.json

Le fichier 📄 package-lock.json joue un rôle crucial dans la gestion des dépendances JavaScript de votre application. Il s'agit d'un fichier généré automatiquement qui contient une arborescence verrouillée des dépendances et de leurs versions exactes, garantissant une reproduction cohérente de l'environnement de développement et de production. Il s'agit d'un fichier JSON qui contient des informations détaillées sur les dépendances de votre projet, y compris les versions, les liens de téléchargement et les dépendances imbriquées. Il garantit une reproductibilité, une installation cohérente et un verrouillage des versions des dépendances, contribuant ainsi à un développement fluide et à un déploiement fiable de votre application.

├───📄 package.json

Le fichier 📄 package.json joue un rôle crucial dans la gestion des dépendances JavaScript et la définition des métadonnées de l'application. Il s'agit d'un fichier standardisé qui décrit les informations essentielles sur notre projet, telles que le nom, la version, les dépendances requises et les scripts de développement. C'est un fichier JSON qui suit une structure définie, comprenant des champs obligatoires et facultatifs. Le fichier 📄 package.json fournit une description claire de notre application, gère les dépendances JavaScript, facilite la reproductibilité et automatise les tâches de développement, contribuant ainsi à un développement efficace et à une maintenance simplifiée de votre projet. Le fichier 📄 package.json répertorie les dépendances déclarées par le projet, tandis que le fichier 📄 package-lock.json enregistre les versions exactes résolues pour toutes ces dépendances et leurs dépendances imbriquées.

├───📄 README.md

Le fichier 📄 README.md joue un rôle crucial en tant que documentation de base pour votre projet. Il s'agit d'un fichier rédigé au format Markdown qui fournit des informations essentielles sur l'application, son installation, son utilisation et ses fonctionnalités. Il s'agit d'un fichier texte brut utilisant la syntaxe Markdown pour formater le texte, ajouter des titres, des listes, des images et d'autres éléments de mise en forme, Dans notre cas ce fichier représente le fichier 📄 README.md.

├───📄 static.json

le fichier 📄 static.json est utilisé pour configurer le routage côté client dans un environnement de déploiement Firebase pour notre application Vue.js. Il définit les règles de réécriture d'URL pour diriger les requêtes vers le fichier index.html de notre application. La decomposition des configurations se fait comme suite :  
* root (chaîne de caractères):Spécifie le répertoire racine de l'application Vue.js compilée à partir de notre code source. Dans notre cas, il est défini sur "dist".
* clean_urls (booléen):Active la fonctionnalité "URL propres" de Firebase Hosting. Dans notre cas c'est **true**, cela garantit que les URL de notre application ne contiennent pas d'extensions de fichier et ressemblent à des URL traditionnelles basées sur un chemin (par exemple, /).
* routes (objet):Définit les règles de réécriture d'URL pour le routage côté client. Dans notre cas, il existe une seule règle qui correspond à toutes les URL (/**) et les réécrit vers le fichier index.html.

└───📄 vite.config.js

Le fichier 📄 vite.config.js joue un rôle crucial dans la configuration du processus de développement et de génération de l'application. Il s'agit d'un fichier JavaScript qui utilise l'API de configuration de Vite pour définir des options et des plugins pour personnaliser l'environnement de développement et de génération.

Maintenant, parlons de l'arborescence générale de l'application :

├───📁 .firebase/  
│   ├───📄 hosting.cHVibGlj.cache  
│   └───📄 hosting.ZGlzdA.cache  
├───📁 .github/  
│   └───📁 workflows/  
│       └───📄 firebase-hosting-push.yml  
├───📁 .vscode/  
│   └───📄 extensions.json  
├───📁 public/  
│   └───📁 img/  
│       ├───📄 frenchFlag.png  
│       └───📄 ukFlag.png  
├───📁 src/  
│   ├───📁 assets/  
│   │   ├───📁 css/  
│   │   │   ├───📄 dashboard.css  
│   │   │   └───📄 main.css  
│   │   ├───📁 images/  
│   │   │   ├───📄 icon3.jpeg  
│   │   │   └───📄 logo.png  
│   │   ├───📄 base.css  
│   │   └───📄 logo.svg  
│   ├───📁 components/  
│   │   ├───📄 AgriculturalLoanForm.vue   
│   │   ├───📄 ChartCredit.vue  
│   │   ├───📄 ChartFarmerAge.vue  
│   │   ├───📄 ChartFarmerAgeFinanced.vue  
│   │   ├───📄 ChartFarmerGenre.vue  
│   │   ├───📄 ChartFarmerSurvey.vue  
│   │   ├───📄 ChartFinancedSource.vue  
│   │   ├───📄 ChartFinancialFarmer.vue  
│   │   ├───📄 ChartProdFinancedZoneGenre.vue  
│   │   ├───📄 ChartProjectFinanced.vue  
│   │   ├───📄 ChartSource.vue  
│   │   ├───📄 ChartWomenFinanced.vue  
│   │   ├───📄 Dashboard.vue  
│   │   ├───📄 DraftFinancial.vue  
│   │   ├───📄 EditProject.vue  
│   │   ├───📄 EmailVerification.vue  
│   │   ├───📄 Farmer.vue  
│   │   ├───📄 FarmerGroup_.vue  
│   │   ├───📄 FarmersGroup.vue  
│   │   ├───📄 FarmersZone.vue  
│   │   ├───📄 FinancialInfoResume.vue  
│   │   ├───📄 FinancialRisk.vue  
│   │   ├───📄 ForgotPassword.vue  
│   │   ├───📄 FullAccessRequest.vue  
│   │   ├───📄 Home.vue  
│   │   ├───📄 LoanDatasInfosResume.vue  
│   │   ├───📄 Login.vue  
│   │   ├───📄 Map_zone_project.vue  
│   │   ├───📄 NoteForm.vue  
│   │   ├───📄 Plant.vue  
│   │   ├───📄 ProjectDetail.vue  
│   │   ├───📄 ProjectInfoResume.vue  
│   │   ├───📄 ProjectResume.vue  
│   │   ├───📄 Recommandation.vue  
│   │   ├───📄 Signup.vue  
│   │   ├───📄 SoilAnalysis.vue  
│   │   ├───📄 Statistics.vue  
│   │   ├───📄 Tasks.vue  
│   │   ├───📄 TasksAssignments.vue  
│   │   └───📄 users.vue  
│   ├───📁 config/  
│   │   ├───📄 apikey.js  
│   │   └───📄 config.js  
│   ├───📁 Icons/  
│   │   ├───📄 croix-plus.png  
│   │   ├───📄 edit.svg  
│   │   ├───📄 left-arrow-square-svgrepo-com.svg  
│   │   ├───📄 right-arrow-square-svgrepo-com.svg  
│   │   └───📄 sack-dollar-solid.svg  
│   ├───📁 img/  
│   │   ├───📄 frenchFlag.png  
│   │   └───📄 ukFlag.png  
│   ├───📁 permissions/  
│   │   └───📄 permissions.js  
│   ├───📁 router/  
│   │   └───📄 index.js  
│   ├───📁 stores/  
│   │   ├───📄 agriculturalLoanForm.store.js  
│   │   ├───📄 auth.store.js  
│   │   ├───📄 farmer.store.js  
│   │   ├───📄 farmergroup.store.js  
│   │   ├───📄 farmerzone.store.js  
│   │   ├───📄 finantial.store.js  
│   │   ├───📄 fullAcess.store.js  
│   │   ├───📄 group.store.js  
│   │   ├───📄 impactanalysis.store.js  
│   │   ├───📄 note.store.js  
│   │   ├───📄 plant.store.js  
│   │   ├───📄 project.store.js  
│   │   ├───📄 recommandation.store.js  
│   │   ├───📄 seed.store.js  
│   │   ├───📄 soilanalysis.store.js  
│   │   ├───📄 statistics.store.js  
│   │   ├───📄 task.store.js  
│   │   ├───📄 taskassignment.store.js  
│   │   ├───📄 user.store.js  
│   │   └───📄 zone.store.js  
│   ├───📁 views/  
│   │   └───📄 AboutView.vue  
│   ├───📄 App.vue  
│   ├───📄 main.js  
│   └───📄 translate.js  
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
 Le dossier 📁 .firebase/ est constitué de deux fichiers qui sont des fichiers cache utilisés par Firebase Hosting pour stocker les métadonnées de l'application Vue.js déployée parmi lesquels : 
* ├───📄 hosting.cHVibGlj.cache : Ce fichier stocke les métadonnées mises en cache pour le répertoire public de votre déploiement Firebase Hosting; Il contient des informations sur les fichiers et les répertoires dans le dossier public, qui est généralement l'endroit où se trouvent les ressources. Il contient des informations sur les fichiers et les répertoires dans le dossier public, qui est généralement l'endroit où se trouvent les ressources compilées de l'application.

* └───📄 hosting.ZGlzdA.cache : Ce fichier stocke les métadonnées mises en cache pour le répertoire de distribution de notre déploiement Firebase Hosting. Il contient des informations sur les fichiers et les répertoires dans le dossier **dist**, qui est généralement l'endroit où se trouvent les fichiers de construction prêts à la production de l'application

├───📁 .github/  
│   └───📁 workflows/

Le dossier 📁 .github/ contient un autre dossier qui s'appelle 📁 workflows/ qui est un repertoire définissant un workflow GitHub Actions automatisé pour déployer notre application Vue.js sur Firebase Hosting. Ce meme dossier contient ensuite un fichier aui se nomme 📄 firebase-hosting-push.yml

* └───📄 firebase-hosting-push.yml : C'est un fichier qui permet de définir les étapes à suivre pour déployer l'application Vue.js sur Firebase Hosting chaque fois que du code est poussé vers le dépôt GitHub.

├───📁 .vscode/

Le dossier 📁 .vscode/ est constituée d'un fichier 📄 extensions.json
* └───📄 extensions.json : Ce fichier JSON stocke des informations sur les extensions Visual Studio Code installées et recommandées pour le projet.

├───📁 public/  
│   └───📁 img/  
│       ├───📄 frenchFlag.png  
│       └───📄 ukFlag.png

Le dossier 📁 public/ est constitué d'un dossier 📁 img/ qui contient deux images : frenchFlag.png et ukFlag.png. Ces deux images sont visibles sur la navbar et permettent aux utilisateurs de changer la langue.

├───📁 src/  
│   ├───📁 assets/  
│   │   ├───📁 css/  
│   │   │   ├───📄 dashboard.css  
│   │   │   └───📄 main.css  
│   │   ├───📁 images/  
│   │   │   ├───📄 icon3.jpeg  
│   │   │   └───📄 logo.png  
│   │   ├───📄 base.css  
│   │   └───📄 logo.svg  

Le repertoire 📁 src/ est constitué de plusieurs dossiers parmi lesquels, le dossier 📁 assets/, qui lui à son tour est constitué de deux sous-dossiers : 📁 css/ et 📁 images/
* Le dossier📁 css/ est composé de deux fichier css: dashboard.css et main.css. Ces fichiers Contrôlent l'apparence visuelle des composants, en définissant les styles pour les éléments HTML.
* Le dossier 📁 images/ est constitué de deux images icon3.jpeg et logo.png. Ces images sont considérées comme des images statiques utilisées dans l'application. Ces deux images sont visibles dans notre navbar.
* Les fichiers 📄 base.css et 📄 logo.svg sont deux fichiers statiques de l'app.

├───📁 components/  
│   │   ├───📄 AgriculturalLoanForm.vue  
│   │   ├───📄 ChartCredit.vue  
│   │   ├───📄 ChartFarmerAge.vue  
│   │   ├───📄 ChartFarmerAgeFinanced.vue  
│   │   ├───📄 ChartFarmerGenre.vue  
│   │   ├───📄 ChartFarmerSurvey.vue  
│   │   ├───📄 ChartFinancedSource.vue  
│   │   ├───📄 ChartFinancialFarmer.vue  
│   │   ├───📄 ChartProdFinancedZoneGenre.vue  
│   │   ├───📄 ChartProjectFinanced.vue  
│   │   ├───📄 ChartSource.vue  
│   │   ├───📄 ChartWomenFinanced.vue  
│   │   ├───📄 Dashboard.vue  
│   │   ├───📄 DraftFinancial.vue  
│   │   ├───📄 EditProject.vue  
│   │   ├───📄 EmailVerification.vue  
│   │   ├───📄 Farmer.vue  
│   │   ├───📄 FarmerGroup_.vue  
│   │   ├───📄 FarmersGroup.vue  
│   │   ├───📄 FarmersZone.vue  
│   │   ├───📄 FinancialInfoResume.vue  
│   │   ├───📄 FinancialRisk.vue  
│   │   ├───📄 ForgotPassword.vue  
│   │   ├───📄 FullAccessRequest.vue  
│   │   ├───📄 Home.vue  
│   │   ├───📄 LoanDatasInfosResume.vue  
│   │   ├───📄 Login.vue  
│   │   ├───📄 Map_zone_project.vue  
│   │   ├───📄 NoteForm.vue  
│   │   ├───📄 Plant.vue  
│   │   ├───📄 ProjectDetail.vue  
│   │   ├───📄 ProjectInfoResume.vue  
│   │   ├───📄 ProjectResume.vue  
│   │   ├───📄 Recommandation.vue  
│   │   ├───📄 Signup.vue  
│   │   ├───📄 SoilAnalysis.vue  
│   │   ├───📄 Statistics.vue  
│   │   ├───📄 Tasks.vue  
│   │   ├───📄 TasksAssignments.vue  
│   │   └───📄 users.vue  

Dans le fichier 📁 src, nous avons un composant appelé 📁 components qui définissent les composants réutilisables qui constituent l'interface utilisateur de votre application. Il est constitué de :

📄 AgriculturalLoanForm.vue : est un composant qui permet d'afficher et gérer l'analyse agro-pastorale. Qui est un processus important dans la demande de crédit agricole par un agriculteur.

📄 ChartCredit.vue : est un composant qui permet d'afficher et degérer le diagramme qui permet de repertorier l'ensemble des crédits accordés aux agriculteurs au cours deux dernières années.

📄 ChartFarmerAge.vue : est un composant qui permet d'afficher et degérer le diagramme qui permet de repertorier les différents agriculteurs par tranche d'age(18-25, 26-35, 35+) au cours des deux dernières années.

📄 ChartFarmerAgeFinanced.vue : est un composant qui permet d'afficher et de gérer le diagramme de la Distribution des âges des producteurs financés (%) au cours des deux dernières années.

📄 ChartFarmerGenre.vue : est un composant qui permet d'afficher et de gérer le diagramme de la Distribution de genre des producteurs enregistrés (%) au cours des deux dernières années.

📄 ChartFarmerSurvey.vue : est un composant qui permet d'afficher et de gérer le diagramme le Nombre de producteurs enregistrés au cours des deux dernières années.

📄 ChartFinancedSource.vue : est un composant qui permet d'afficher et de gérer le diagramme de la Distribution de la source des producteurs financés (%) au cours des deux dernières années.

📄 ChartFinancialFarmer.vue: est un composant qui permet d'afficher et de gérer le diagramme du Nombre de producteurs financés au cours des deux dernières années.

📄 ChartProdFinancedZoneGenre.vue : est un composant qui permet d'afficher et de gérer le diagramme du Nombre de producteurs financés par zone au cours des deux dernières années.

📄 ChartProjectFinanced.vue: est un composant qui permet d'afficher et de gérer le diagramme du Nombre de projets financés au cours des deux dernières années.

📄 ChartSource.vue: est un composant qui permet d'afficher et de gérer le diagramme de la Distribution de la source des prospects (%) au cours des deux dernières années.

📄 ChartWomenFinanced.vue : est un composant qui permet d'afficher et de gérer le diagramme de la Distribution de genre des producteurs financés (%) au cours des deux dernières années.

📄 Dashboard.vue : est un composant qui permet d'afficher et de gérer tous ces diagrammes, les statistiques ainsi que la map permettant de localiser tous les projets.

📄 DraftFinancial.vue : est un composant qui permet de générer les liens des formulaires d'analyse agropastoraux et d'afficher les résultats de ces formulaires.

📄 EditProject.vue : est un composant qui permet d'éditer un projet.

📄 EmailVerification.vue : est un composant qui permet d'éffectuer la vérification de l'émail.

📄 Farmer.vue : est un composant qui permet d'afficher et de gérer les producteurs.

📄 FarmerGroup_.vue : est un composant qui permet d'afficher et de gérer les groupes de producteurs.

📄 FarmersGroup.vue : est un composant qui permet d'afficher et de gérer les groupes de producteurs.

📄 FarmersZone.vue : est un composant qui permet d'afficher et de gérer les zones de producteurs.

📄 FinancialInfoResume.vue : est un composant qui permet d'afficher et de gérer les informations finançières des projets.

📄 FinancialRisk.vue : est un composant constitué de plusieurs composants qui permet d'afficher et de gérer les informations de la partie finançière.

📄 ForgotPassword.vue : est un composant qui permet d'afficher et de gérer le processus de changement de mot de passe une fois oublié.

📄 FullAccessRequest.vue : est un composant qui permet d'afficher et de gérer le formulaire qui permet à un user d'acquérir des accès.

📄 Home.vue : est un composant qui permet d'afficher et de gérer le formulaire qui permet les différents projets agricoles (agriculture comme élévage).

📄 LoanDatasInfosResume.vue : est un composant qui permet de recupérer et d'afficher certaines informations cençernant l'analyse agropastorale.

📄 Login.vue : est un composant qui permet d'afficher et de gérer le processus de connexion des utilisateurs dans la plateforme. 

📄 Map_zone_project.vue: est un composant qui permet d'afficher et de gérer la localisation des projets. C'est un composant qui sera ensuite réutilisé dans Dashboard.

📄 NoteForm.vue: est un composant qui permet d'afficher et de gérer l'itinéraire technique d'un projet. Ici une seule tache peut etre crée pour un projet.

📄 Plant.vue : est un composant qui permet d'afficher et de gérer toutes les plantes et les animaux.

📄 ProjectInfoResume.vue : est un composant qui permet d'afficher et de gérer l'itinéraire technique d'un projet. Ici une seule tache peut etre crée pour un projet.

📄 ProjectResume.vue : est un composant qui permet d'afficher et de gérer les information sur le site d'un projet.

📄 Recommandation.vue : est un composant qui permet d'afficher et de gérer les recommendatons.

📄 Signup.vue : est un composant qui permet d'afficher et de gérer le processus de création des comptes des nouveaux utilisateurs dans la plateforme.

📄 SoilAnalysis.vue : est un composant qui permet d'afficher et de gérer l'analyse des sols.

📄 Statistics.vue : est un composant qui permet d'afficher et de gérer les statistiques concernant les spéculations.

📄 Tasks.vue : est un composant qui permet d'afficher et de gérer les différentes taches concernant les spéculations.

📄 TasksAssignments.vue : est un composant qui permet d'afficher et de gérer les différentes taches assignées à desagents conernant des projets spécifiques.

📄 users.vue : est un composant qui permet d'afficher et de gérer les différents utilisateurs et leurs droits de la plateforme.

│   ├───📁 config/  
│   │   ├───📄 apikey.js  
│   │   └───📄 config.js  

A coté du dossier 📁 components, nous avons aussi le dossier 📁 config/ qui est utilisé pour stocker des configurations spécifiques à l'application, en les séparant du code source principal. Dans ce dossierm nous avons deux fichiers : 
* 📄 apikey.js : qui continet des informations sensibles liées à la clé d'API Firebase.
* 📄 config.js : stocke diverses configurations générales de l'application conçernant les types d'utilisateurs.

├───📁 Icons/  
│   │   ├───📄 croix-plus.png  
│   │   ├───📄 edit.svg  
│   │   ├───📄 left-arrow-square-svgrepo-com.svg  
│   │   ├───📄 right-arrow-square-svgrepo-com.svg  
│   │   └───📄 sack-dollar-solid.svg  
│  

Ensuite, nous avons le dossier 📁 Icons/ qui permet de stocker les différentes icones, qui seront utilisés dans les composants constituées de : croix-plus.png, edit.svg, eft-arrow-square-svgrepo-com.svg et sack-dollar-solid.svg.

│   ├───📁 img/  
│   │   ├───📄 frenchFlag.png  
│   │   └───📄 ukFlag.png  

Le dossier 📁 img/ est constitué de deux images permi lesquelles : frenchFlag.png, ukFlag.png. Ces images sont ensuite utilisées dans App.vue.

│   ├───📁 permissions/  
│   │   └───📄 permissions.js 

Le dossier 📁 permissions/ permet de gérer et appliquer des règles de contrôle d'accès. Dans ce dossier, nous avons un fichier nommé 📄 permissions.js permettant d'attribuer Différentes permissions aux différents types d'utilisateurs : SUPERADMIN, ADMIN, SUPERVISOR, FINANCIAL_ANALYST, DEMO_USER, DEMO_USER_FINANCIAL_ANALYST, FIELD_AGENT.
 
│   ├───📁 router/  
│   │   └───📄 index.js  

Le dossier 📁 router/ est un dossier qui permet de configurer les différentes routes dans le projet. Dans ce dossier, on a le fichier 📄 index.js qui permet d'afficher et les routes utilisables.

├───📁 stores/  
│   │   ├───📄 agriculturalLoanForm.store.js  
│   │   ├───📄 auth.store.js  
│   │   ├───📄 farmer.store.js  
│   │   ├───📄 farmergroup.store.js  
│   │   ├───📄 farmerzone.store.js  
│   │   ├───📄 finantial.store.js  
│   │   ├───📄 fullAcess.store.js  
│   │   ├───📄 group.store.js  
│   │   ├───📄 impactanalysis.store.js  
│   │   ├───📄 note.store.js  
│   │   ├───📄 plant.store.js  
│   │   ├───📄 project.store.js  
│   │   ├───📄 recommandation.store.js  
│   │   ├───📄 seed.store.js  
│   │   ├───📄 soilanalysis.store.js  
│   │   ├───📄 statistics.store.js  
│   │   ├───📄 task.store.js  
│   │   ├───📄 taskassignment.store.js  
│   │   ├───📄 user.store.js  
│   │   └───📄 zone.store.js  
 
Le dossier 📁 stores/ est un dossier chargé de contenie les fichiers Vuex store dédié à la gestion des données et de la logique métier.

📄 agriculturalLoanForm.store.js : est un fichier Vuex store dédié à la gestion des données et de la logique métier liée à l'analyse agropastorale dans le processus de demande de crédit agricole.

📄 auth.store.js :  est un fichier Vuex store dédié à la gestion des données et de la logique métier liée à la connexion et la deconnexion des utilisateurs.

📄 farmer.store.js : est un fichier Vuex store dédié à la gestion des données et de la logique métier liée aux producteurs.

📄 farmergroup.store.js : est un fichier Vuex store dédié à la gestion des données et de la logique métier liée aux groupes de producteurs.

📄 farmerzone.store.js : est un fichier Vuex store dédié à la gestion des données et de la logique métier liée aux zones de producteurs.

📄 finantial.store.js : est un fichier Vuex store dédié à la gestion des données et de la logique métier liée aux informations finançières des projets.

📄 fullAcess.store.js: est un fichier Vuex store dédié à la gestion des données et de la logique métier liée  aux attributions des accès/permissions des users.

📄 group.store.js: est un fichier Vuex store dédié à la gestion des données et de la logique métier liée aux groupes de producteurs.
groupes de producteurs.

📄 impactanalysis.store.js: est un fichier Vuex store dédié à la gestion des données et de la logique métier liée à la mesure de l’impact positif que l’entreprise a sur ses producteurs.

📄 note.store.js : est un fichier Vuex store dédié à la gestion des données et de la logique métier liée aux notes contenues dans l'itinéraire technique d'un projet.

📄 plant.store.js : est un fichier Vuex store dédié à la gestion des données et de la logique métier liée aux spéculations (plantes et animax).

📄 project.store.js : est un fichier Vuex store dédié à la gestion des données et de la logique métier liée aux projets.

📄 recommandation.store.js : est un fichier Vuex store dédié à la gestion des données et de la logique métier liée aux recommendations données pour une spéculation spécifique.

📄 seed.store.js : est un fichier Vuex store dédié à la gestion des données et de la logique métier liée aux variétés des  mesurer  mesurer  mesurer spéculations(améliorées, locales, hybrides).

📄 soilanalysis.store.js : est un fichier Vuex store dédié à la gestion des données et de la logique métier liée aux analyses des sols.

📄 statistics.store.js : est un fichier Vuex store dédié à la gestion des données et de la logique métier lié aux statistiques des spéculations.

📄 task.store.js : est un fichier Vuex store dédié à la gestion des données et de la logique métier liée aux taches des spéculations.

📄 taskassignment.store.js : est un fichier Vuex store dédié à la gestion des données et de la logique métier lié aux taches des spéculations.

📄 user.store.js : est un fichier Vuex store dédié à la gestion des données et de la logique métier liée aux utilisateurs.

📄 zone.store.js : est un fichier Vuex store dédié à la gestion des données et de la logique métier liée aux zones.

│   ├───📁 views/  
│   │   └───📄 AboutView.vue

Le dossier 📁 views est un dossier qui permet de définir les vues de l'application. Dans ce dossier, il y'a un fichier 📄 AboutView.vue qui permet d'implémenter la page About de l'application.

├───📄 App.vue

Le fichier 📄 App.vue représente le composant racine de l'application. C'est là où est implémenté la navbar de l'application.

├───📄 main.js

Le fichier 📄 main.js joue un rôle crucial en tant que point d'entrée principal de l'application. Il orchestre le démarrage, la configuration et l'initialisation des différentes composantes essentielles au bon fonctionnement de l'application.

├───📄 translate.js
Le fichier 📄 translate.js permet de traduire entièrement l'App.