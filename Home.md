Welcome to the AgrixTech wiki!

Cette documentation consiste à présenter tous les changements importants qui ont été fait dans les dernières mises à jour et dans les versions à venir ainsi et présenter les processus mis en oeuvre pour la réalisation de ces changements et présenter l'ensemble des tests éffectués pour chaque changement.


Les différents changements importants éffectués lors des dernières mise à jour, les différents changements importants à venir et les tests éffectués pour ces changements sont :

# 1. # Farmers projects
Farmers projects est un module lié à la création, l'édition et la suppression des projets. Ce module représente la partie principale de notre application. Initialement, La création des projets se faisaient sur le web et sur le mobile. 
Concernant les changements éffectués nous avons limités la création de ces projets uniquement sur le web, afin de respecter certaines spécifications et permettre que ces projets soient uniquement crées par le superviseur ou l'administrateur. Il n'y a eu aucuns processus de migrations car l'interface web des farmersProjects existaient déjà.
Les test s'éffectuent comme suite :
* Après s'etre positionner dans l'instance lié aux tests, accedez à l'interface home;
* Cliquez sur l'onglet "creer un projet";
* Ensuite un formulaire s'affiche, veuillez remplir toutes les informations du projet;
* Enfin cliquez sur le bouton "Save". 
Votre projet enfin crée, vous pouvez acceder à celui-ci sur l'interface des projets, le modifier ou meme le supprimer.

Comme changement à venir, il serra question de permettre la  création des projets à travers le processus USSD lié à Orange Sénégal.

# 2. # Financial
Financial représente le formulaire d'analyse de risques financiers. Il est un sous module de farmersProjects dans ce sens qu'un projet poss-de un financial.
Comme changement apporté dans ce sous module nous pouvons parler de l'ajout d'un algorithme de calculs permettant d'effectuer une analyse financière fiable et éfficace. Il a juste été question ici d'ajuster l'interface afin de permettre le remplissage de certaines données et quelques fonctions permettant d'éffectuer ces calculs.
Les test s'éffectuent comme suit : 
* Après avoir acceder à l'instance lié aux tests, allez Sur l'interface mobile lié à la création des financials
* Ensuite, remplissez soigneusement les informations financières;
* Enfin cliquez sur le bouton "Save" pour enregistrer les informations finançières remplies.
Pour acceder aux informations finançières remplies, dirigez-vous sur l'application Web dans le projet concerné, entrez dans ce projet et vous verrez toutes les informations finançières remplies.

# 3. # AgriculturalLoan
AgriculturalLoan est un formulaire de demande de crédit rempli par un agriculteur avec l'assistance d'un agent (Si le besoin se fait ressenti). Auparavant, lorsqu'un agriculteur voulait un crédit, il éffectuait l'analyse de risque financiers qui était validé ou pas par un analyste financier. 
Comme changement apporté, nous avons mis sur pieds le formulaire de demande de crédit. Avant, c'était lorsqu'on remplissait le formulaire d'analyse finançière qu'on pourvait savoir si le projet était éligible pour le finançement ou pas, à travers la décision donnée par l'analyste financier. Maintenant le processus est le suivant, lorsqu'un farmer souhaite etre financé, après son enregistrement dans la base de données, un lien lui est envoyé sur son numéro, lien qui lui permet l'accès au formulaire de demande de crédit en ligne. Lorsqu'il finit de remplir ce formulaire, il soumet. Après analyse et étude de ces réponses, on peut definit si le crédit peut lui etre accordé ou pas. Si il est éligible, maintenant un agent intervient pour remplir avec lui le formulaire d'analyse de risques finançiers. Celà permettra à l'agent de vérifier si les informations remplies sur le formulaire d'analyse de risques fincançiers étaient vraies et du coté du farmer celà lui permettra de moins dépenser car apres le remplissage du formulaire de demande de crédit il saura si son projet est éligible ou pas avant de remplir le formulaire d'analyse financière qui s'avère etre couteux. Ainsi le processus de demande de crédit se fait en deux étapes : formulaire de demande de crédit et formulaire d'analyse de risque financiers.
Pour réaliser cet changement, de nouvelles interfaces a été mise sur pieds pour récupérer les données entrées par le farmer et aussi il y'a eu lieu la création de nouvelles API notamment ceux de la génération des liens pour acceder au formulaire de demande de crédit, celui de l'enregistrement et la mise à jour des informations.
La procédure de test est la suivante : 
* Après avoir génerer le lien, accedez au formulaire de demande de crédit. Entrez son url dans la barre de recherche sur n'importe quel navigateur;
* A présent remplissez toutes les informations présents sur le formulaire et accepter la pollitique de confidentialité;
* Enfin sauvegarder le formulaire
Pour visualiser les informations enregistrées sur le formulaire de demande de crédit, dirigez-vous sur l'application Web dans le projet concerné, entrez dans ce projet et vous verrez toutes les informations du crédit agricole.

# 4. # Farmers
Farmers représente le module de création, d'édition et de suppression des farmers. Initialement, la création des farmers se faisait sur le web.
Comme changement éffectué, nous avons permit la création des farmers sur le mobile afin d'alléger la tache à l'agent. Pour l'agent qui est sur le terrain il plus simple, accessible, efficace, rapide pour lui d'enregistrer directement les farmers car il est en contact direct avec eux. Pour effectuer ce changement, une interface mobile et une fonctionnalité d'enregistrement ont été réalisés pour permettre ces enregistrement.
La procédure de test s'éxécute comme suite :
* Après avoir acceder à l'instance lié aux tests, allez Sur l'interface mobile lié à la création des farmers
* Ensuite, remplissez soigneusement les informations liées aux farmers;
* Enfin cliquez sur le bouton "Save" pour enregistrer les informations du farmer remplies.
Pour acceder aux informations du farmer remplies, dirigez-vous sur l'application Web dans l'interface des farmers et vous verrez le farmer que vous venez d'enregistrer.

# 5. # Users
Users est un des modules de l'application qui permet l'enregistrement des utilisateurs qui auront accès à la plateforme. En créant l'utilsateur, on lui donne des droits d'accès associés à différents types d'utilisateurs parmi lesquels : l'agent, le superviseur, l'analyse financier, l'administrateur, le super administrateur, l'utilisateur démo, l'analyse financier démo.
Comme changement apportés nous pouvons parler déjà la création de son interface web, l'implémentation de la fonctionnalité qui permettait d'éffectuer les restrictions en fonction des droits d'accès et aussi l'implémentation des phénomènes des zones. Phénomène qui permet de placer un utilisteur dans une zone bien définie. Pour un meilleur management et une meilleure gestion au niveau du superviseur, lorsqu'on crèe un superviseur afin qu'il supervise une(des) zone(s) on lui attribue aussi ses zones. 
* Après s'etre positionner dans l'instance lié aux tests, accedez à l'interface Users;
* Cliquez sur l'onglet "creer un user";
* Ensuite un formulaire s'affiche, veuillez remplir toutes les informations du projet, selon votre);
* Enfin cliquez sur le bouton "Save". 
Votre projet enfin crée, vous pouvez acceder à celui-ci sur l'interface des projets, le modifier ou meme le supprimer.

Comme changement à venir, il serra question de permettre la  création des projets à travers le processus USSD lié à Orange Sénégal.

# 6. # Speculations
Spéculations dans notre contexte signifie plantes ou animaux.  

# 7. # Dashboard
Dashboard est un module de notre application représentant l'outil utilisé pour le suivi, l'analyse et l'affichage des données. C'est un module qui n'existait pas auparavant alors nous avons du l'implémenter. Pour les réaliser, une interface web a été réalisée constituée de plusieurs en diagrammes notamment en ligne et en béignets ainsi que la localisation des projets.
La procédure de test est la suivante : 
Lorsqu'on accède à la plateforme, la première interface est celle qui représente le dashboard. Le dashboard est divisé en trois blocs parmi lesquels : Finances, impact social et autre. Il y'a trois compatiments au débuts qui permettent d'évaluer les états sur PRODUCTEURS ENREGISTRÉS, les PRODUCTEURS FINANCÉS, le MONTANT TOTAL DES CRÉDITS et le MONTANT MÉDIAN DES CRÉDITS. Par défaut tous les diagrammes sont affichés. Et s'il arrive que nous ne voulons garder que quelques diagrammes, nous pouvons juste décocher ceux qui ne noius interèsse pas à travers les checkbox. Tout juste en bas nous avons une map permettant de localiser les différents projets en fonction de leur état (en quete, en banque, en cours, en analyse d'impact, terminés et annulés)
