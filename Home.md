Welcome to the AgrixTech wiki!

Cette documentation consiste à présenter tous les changements importants qui ont été fait dans les dernières mises à jour et dans les versions à venir, présenter les processus mis en oeuvre pour la réalisation de ces changements et l'ensemble des tests éffectués pour chaque changement.


Les différents changements importants éffectués lors des dernières mise à jour associés aux processus mis en oeuvre pour la réalisation de ces changements et procédures de test ainsi que les différents changements importants à venir sont :

# 1. # Farmers projects
Farmers projects est un module lié à la création, l'édition et la suppression des projets. Ce module représente la partie principale de notre application. Initialement, La création des projets se faisaient sur le web et sur le mobile. 
Concernant les changements éffectués nous avons limités la création de ces projets uniquement sur le web, afin de respecter certaines spécifications et de permettre que ces projets soient uniquement crées par le superviseur ou l'administrateur. Il n'y a eu aucuns processus mis en oeuvre pour le changement car l'interface web des farmersProjects existaient déjà.
Les test s'éffectuent comme suite :
* Après s'etre positionner sur l'instance liée aux tests, accédez à l'interface "Projects";
* Cliquez sur le bouton "créer un projet";
* Ensuite un formulaire s'affiche, veuillez remplir toutes les informations;
* Enfin cliquez sur le bouton "Enregistrer". 
Votre projet enfin crée et enregistré, vous pouvez avoir un appercu de ce dernier sur l'interface des projets, le modifier ou meme le supprimer.

Comme changement à venir, il serra question de permettre la  création des projets à travers le processus USSD lié à Orange Sénégal.

# 2. # Financial
Financial représente le formulaire d'analyse de risques financiers. Il est un sous module de farmersProjects dans ce sens qu'un projet poss-de un formulaire d'analyse de risques financiers.
Comme changement apporté dans ce sous module nous pouvons parler de l'ajout d'un algorithme de calculs concernant le Taux de marge brute, le Revenu d'exploitation total, le Revenu d'exploitation total et bien d'autres permettant  d'effectuer une analyse financière fiable et éfficace. Il a juste été question ici d'ajuster l'interface pour permettre ce recupérer certaines données et implémenter certains calcula dans les computed pour retourner les résultats de ces calculs.
Les test s'éffectuent comme suit : 
* Allez Sur l'interface mobile dans l'instance liée aux tests, et positionnez-vous sur l'interface liée à la création des financials
* Recherchez le projet en question et entrez dans ce projet;
* Ensuite, remplissez soigneusement toutes les informations financières, photos et signature;
* Enfin cliquez sur le bouton "Enregistrer" pour enregistrer les informations finançières remplies.
Pour accéder aux informations finançières remplies, dirigez-vous sur l'application Web dans le projet concerné, entrez dans ce projet (Dans la partie Information financières) et vous verrez le formulaire d'analyse de risques financier.

# 3. # AgriculturalLoan
AgriculturalLoan représente un formulaire d'analyse agropastorale dont l'objectif qui marque la première étape de la demande du crédit agricole qui sera rempli par un producteur avec l'assistance d'un agent (Si le besoin se fait ressenti). Auparavant, lorsqu'un agriculteur voulait un crédit agricole, il éffectuait directement une analyse de risque financiers et à partir de là on pouvait lui accorder un crédit agricole. 
Comme changement apporté, nous avons entièrement mis sur pieds le formulaire d'analyse agropastorale. Avant, c'était lorsqu'on remplissait le formulaire d'analyse finançière qu'on pourvait savoir si le projet était éligible pour le finançement ou pas, à travers la décision donnée par l'analyste financier. Maintenant le processus de demande de crédit se fait d'abord par une analyse agropastorale Ensuite une analyse de risque financier. Lorsqu'un producteur souhaite etre financé, après son enregistrement sur la plateforme, on crée son projet.et on lui envoit le lien qui lui permetta d'acceder au formulaire de demande de crédit en ligne. Lorsqu'il finit de remplir ce formulaire, il soumet. Après analyse et étude de ces réponses, on peut determiner si le crédit peut lui etre accordé ou pas. Si il est éligible, maintenant un agent intervient pour remplir avec lui le formulaire d'analyse de risques finançiers. Celà permet à l'agent de vérifier si les informations remplies sur le formulaire d'analyse agropastorale étaient vraies et du coté du farmer celà lui permet de moins dépenser car après le remplissage du formulaire d'analyse agropastorale il saura si son projet est éligible ou pas avant de remplir le formulaire d'analyse financière qui s'avère etre couteux. Ainsi le processus de demande de crédit se fait en deux étapes : formulaire d'analyse agropastorale et formulaire d'analyse de risque financiers.
Pour réaliser ce changement, nous avons mis sur pieds plusieurs formulaires pour récuperer les informations avec des mesures de validation et de sécurité stricte  aussi plusieurs API ont été mise sur pieds notamment l'API de génération du lien (qui ne nécessite pas de s'authentifier pour avoir accès), les APi de sauvegarde et d'édition du formulaire. 
La procédure de test est la suivante : 
* Positionnez-vous sue l'instance liée aux test, créer le producteur en question, ensuite son projet;
* Une fois son projet crée, génerer son lien;
* Ensuite accédez au formulaire d'analyse agropastorale à travers le lien en entrant son url dans la barre de recherche sur n'importe quel navigateur;
* A présent remplissez toutes les informations présentes sur le formulaire et accepter la pollitique de confidentialité;
* Enfin sauvegarder le formulaire
Pour visualiser les informations enregistrées sur le formulaire d'analyse agropastorale, dirigez-vous sur l'application Web. Entrez dans le projet concerné, ensuite vous verrez toutes vos informations.

# 4. # Farmers
Farmers représente le module de création, d'édition et de suppression des producteurs. Initialement, la création des farmers se faisait sur le web mais nous avons décidé de le faire à travers le mobile.
Comme changement éffectué, nous avons permit la création des farmers sur le mobile afin d'alléger la tache à l'agent. Pour l'agent qui est sur le terrain il plus simple, accessible, éfficace et rapide pour lui d'enregistrer directement les farmers car il est en contact direct avec eux. Pour effectuer ce changement, nous avons réaliser une interface mobile afin de créer les producteurs et recupéreret directement ces informations à travers la fonctionnalité de sauvegarde.
La procédure de test s'éxécute comme suite :
* Accéder à l'instance liée aux tests, allez Sur l'interface mobile sur le module des farmers
* Ensuite, remplissez soigneusement les informations liées aux farmers;
* Enfin cliquez sur le bouton "Enregistrer" pour sauvegarder les informations du farmer remplies.
Pour accéder aux informations du farmer remplies, dirigez-vous sur l'application Web dans l'interface des farmers et vous verrez le farmer que vous venez d'enregistrer.

# 5. # Users
Users est un des modules phares de l'application qui permet l'enregistrement des utilisateurs qui auront accès à la plateforme. En créant l'utilsateur, on lui donne des droits d'accès associés à différents types d'utilisateurs parmi lesquels : l'agent, le superviseur, l'analyste financier, l'administrateur, le super administrateur, l'utilisateur démo, l'analyste financier démo.
Comme changement apporté nous pouvons parler déjà la création de son interface web, l'implémentation de la fonctionnalité qui permet d'éffectuer les restrictions en fonction des droits d'accès et aussi l'implémentation des phénomènes des zones. Phénomène qui permet de placer un utilisateur dans une zone bien définie. Pour un meilleur management et une meilleure gestion au niveau du superviseur, lorsqu'on crèe un superviseur afin qu'il supervise une(des) zone(s) on lui attribue aussi ses zones. 
* Après s'etre positionner dans l'instance liée aux tests, accédez à l'interface Users;
* Cliquez sur l'onglet "créer un user";
* Ensuite un formulaire s'affiche, veuillez remplir toutes les informations du User, assignez lui unz instance et une(ou des zones);
* Enfin cliquez sur le bouton "Sauvegarder". 
Votre User enfin crée, vous pouvez accéder à ce dernier sur l'interface des Utilisateurs, le modifier ou meme le supprimer. 

# 6. # Dashboard
Dashboard est un module de notre application qui est considéré comme l'outil utilisé pour le suivi, l'analyse et l'affichage des données. C'est un module qui n'existait pas auparavant alors nous avons du l'implémenter entièrement. Pour le réaliser, une interface web a été réalisée constituée de plusieurs diagrammes notamment (en ligne et en béignets) ainsi que la localisation des projets à partir de certaines bibliothèques Js.
La procédure de test est la suivante : 
*Lorsqu'on accède à la plateforme, la première interface est celle qui représente le dashboard. Le dashboard est divisé en trois blocs parmi lesquels : Finances, impact social et autre. Il y'a trois compatiments au débuts qui permettent d'évaluer les états sur les PRODUCTEURS ENREGISTRÉS, les PRODUCTEURS FINANCÉS, le MONTANT TOTAL DES CRÉDITS et le MONTANT MÉDIAN DES CRÉDITS. Par défaut tous les diagrammes sont affichés. Et s'il arrive que nous ne voulons garder que quelques diagrammes, nous pouvons juste décocher ceux qui ne nous interèssent pas à travers les checkbox. Tout juste en bas nous avons une map permettant de localiser les différents projets en fonction de leur état (enquete, en banque, en cours, en analyse d'impact, terminés et annulés)
