Welcome to the AgrixTech wiki!

Cette documentation consiste à présenter tous les changements importants qui ont été fait dans les dernières mises à jour et dans les versions à venir, présenter les processus mis en oeuvre pour la réalisation de ces changements et l'ensemble des tests éffectués pour chaque changement.

Les différents changements importants éffectués lors des dernières mise à jour associés aux processus mis en oeuvre pour la réalisation de ces changeme. et de sécurité strictents et procédures de test ainsi que les différents changements importants à venir sont :

# 1. # Selection des éléments de farmersProjects ou Farmers dans les dataTable et sauvegarde des élements cochés en fonction d'un user
FarmersProjects et Farmers sont constituées de plusieurs élemennts. Ces éléments sont contenus dans un dataTable. Pour ne pas avoir un datatable saturé, on a mis sur pieds une fonctionnalité qui permet de filtrer/selectionner les éléments. Ce filtrage a été mis sur pieds pour donner la possibilité à un utilisateur de ne voir que ce qu'il veut voir, rendant sa tache plus précise et conçise. Nous avons penser à pouvoir sauvegarder les éléments sélectionnés par l'utilisateur afin que lorsqu'il se déconnecte et se reconnecte qu'il n'ait plus à éffectuer la meme action qui peut s'avérer etre fastidieuse pour utilisateur. Ceci a permit d'améliorer l'expérience utilisateur.
La procédure de test est la suivante:
 * Allez Sur l'interface mobile dans l'instance liée aux tests, et positionnez-vous sur l'interface liée aux FarmersProjets ou aux Farmers.
 * Sur l'interface choisie vous allez remarquer un datatable affiché avec plusieurs éléments dans le tableau;
 * En dessus du datatable, il y'a une icone de filtrage, cliquez sur cette icone;
 * Après avoir cliqué sur cette icone, vous verrez tous les élements qui existent, certains cochés par défaut et d'autres non. Ensuite modifiez la configuration soit en cochant ou en décochant les élements;
 * Cliquez sur "Enregistrer". Lorsque vous revenez sur l'interface des FarmersProjects ou Farmers, vous verez que le datatable est à présent disposé selon votre configuration.

 
 # 2. # Notification lorsqu'il y'a une (des) nouvelles taches pour un projet dans l'interface FarmersProject
Farmers projects est un module lié à la création, l'édition et la suppression des projets. Ce module représente la partie principale de notre application. Selon l'itinéraire technique, plusieurs taches peuvent etre envoyés à un agent à une période, lorsque cet agent recoit la tache il l'éffectue puis répond à la tache. Le changement apporté ici est la notification lorsque la tache est renvoyée, ainsi l'utilisateur(superviseur, admin) saura que l'agent a répondu à la tache. Comme changement apporté, nous avons implémenté une fonctionnalité dans le datatable de FarmersProject pour que lorsque la tache est envoyée, la notification (sous forme de chiffres en fonction du nombre de taches envoyée) apparait.
Les test s'éffectuent comme suite :
 * Après s'etre positionner sur l'instance liée aux tests, accédez à l'interface "Taches";
 * Après avoir crée et envoyé une tache (simple ou de groupe) àpour un(des) projet(s) à un agent;
 * L'agent rempli la tache et la renvoit au superviseur. 
 * Revenez sur la vue des projets et vous verez une notification dans le(s) projet(s) concerné(s). 

Comme changement à venir, il serra question de permettre la création des projets à travers le processus USSD lié à Orange Sénégal.

# 3. # Création, sauvegarde et affichage du formulaire d'analyse d'impact
Cette partie permet de mesurer l’impact positif que l’entreprise a sur ses producteurs. Alors il a été question de créer une interface sur le mobile afin de remplir le formulaire, le sauvegarder et de l'afficher sur l'application web.
La pocédure de test est la suivante : 
 * Un agent(de cette l'instance des test) se connecte à l'application web, va à l'interface liée à l'analyse d'impact.
 * Sélectionnez le projet conçerné, ensuite remplissez toutes les informations;
 * Et cliquez sur Enregistrer;
 * C'est à partir de là qu'on peut visualiser le formulaire d'analyse d'impact sur l'application web dans les sous-onglets de FarmersProjects 

# 4. # Coloriation des dates des taches (simples ou spéciales) assignées selon les périodes.
Cette partie est liée aux différentes taches (simples ou spéciales) qui seront assignées aux agents. Lorsqu'un utilisateur (superviseur) crèe une tache il assigne une date limite de réalisation pour cette tache. Si le superviseur n'entre pas dans chacunes des taches, il ne saura pas exactement quand est ce que les taches sont réalisées, ni lorsqu'elles sont déjà à un jour de la date limite, ni lorsqu'elles ont dépassées la date limite sans etre réalisées. Pour palier à celà nous avons mis un système de coloriage qui lui permettra de savoir lorsque les taches sont à un jour de la date limite et n'ont pas encore été réalisée, si les taches ont déjà été réalisées, si la date limite est déjà passée et les taches n'ont pas encore été réalisées.
Le scénario de test est le suivant : 
 * Après s'etre positionner sur l'instance liée aux tests, accédez à l'interface "Taches";
 * Cliquez sur le bouton soit "Actions taches simples" soit actions taches Spéciales;
 * En fonction de la tache choisie, un formulaire à remplir s'affiche. Remplissez ce formulaire!
 * Puis cliquer sur Enregistrer, vous verrez la tache s'afficher dans le datatable et une couleur sur la date en fonction de son état et de sa période. 

# 5. # Ajout de certaines informations concernant les taches ayant le statut Received, In progress et failed
Lorsqu'une tache est envoyée à un groupe de projets, on avait de la peine à determiner exactement les informations du producteur il fallait rentrer dans l'interface des projets, rechercher le producteur qui y est associé ensuite partir sur l'interface des peoducteurs avant de trouver ses informations. Comme changement apporté nous avons dirctement affiché les informations du farmer là dans l'interface des Taches. Nous avons récupéré la route ces informations à travers la route Backend existante.
Le scénario de test est le suivant : 
 * Positionnez-vous sur l'instance liée aux tests, accédez à l'interface "Taches";
 * Creer une nouvelle tache en respectant les conditions d'envoi préléminaires;
 * Ensuite envoyez là;
 * Entrer dans la tache et vous verrez les informations des farmers dont les projets sont concernés si leur statut est soit à Reçu, soit à Encours, soit à Failed.

# 6. # Sauvegarde de la langue pour un utilisateur
Lorsqu'un user se connecte sur la plateforme, il choisit une langue. Lorsqu'il se deconnecte et se reconnecte, la langue par défaut revient et si elle ne le convient pas il ira encore la changer. Le meme scénario se reproduit chaque fois. Pour palier à ce problème, nous avons permit que lorsqu'il selectionne une langue, lorsqu'il se déconnecte et se reconnecte il aura sa meme langue. Ceci permit d'améliorer l'expérience utilisateur.
Le scénarion de test sera le suivant : 
 * Positionnez-vous sur l'instance liée aux tests;
 * Sur la navbar, au niveau de la navbar, cliquez sur le drapeau et selectionnez la langue qui convient;
 * Aussitot, la langue de l'application change, déconnectez-vous et revenez, la langue sélectionnez avant la deconnexion sera celle qui sera opérotionnelle.

# 7. # Affectation de la langue du créateur lors de la création d'un nouveau user 
Lors de la création d'un utilisateur, il peut arriver que celui qui crèe et le nouveau utilisateur parlent la meme langue. Lorsque les nouveaux utilisateurs se connectent sur la plateforme au lieu qu'ils partent changer la langue, on a trouvé bon d'affecter directement la langue de l'utilisateur qui crèe à ces nouveaux utilisateurs peut importe leur type.
Le scénario de test ets le suivant : 
 * Positionnez-vous sur l'instance liée aux tests;
 * Sélectionnez la langue souhaitée;
 * Dirigez-vous sur l'instance des utilisateurs, cliquez sur "créer un utilisateur";
 * Remplissez toutes les informations du formulaire de création;
 * Ensuite cliquez "Enregistrer";
Votre nouveau utilisateur est enfin crée avec votre langue qui lui est assignée. 

# 8. # Ajout des champs, photos et calculs dans les Financials
Financial représente le formulaire d'analyse de risques financiers. Il est un sous module de farmersProjects dans ce sens qu'un projet poss-de un formulaire d'analyse de risques financiers.
Comme changement apporté dans ce sous module nous pouvons parler de l'ajout d'un algorithme de calculs concernant le Taux de marge brute, le Revenu d'exploitation total, le Revenu d'exploitation total et bien d'autres permettant  d'effectuer une analyse financière fiable et éfficace. Il a juste été question ici d'ajuster l'interface pour permettre ce recupérer certaines données et implémenter certains calcula dans les computed pour retourner les résultats de ces calculs.
Les test s'éffectuent comme suit : 
* Allez Sur l'interface mobile dans l'instance liée aux tests, et positionnez-vous sur l'interface liée à la création des financials
* Recherchez le projet en question et entrez dans ce projet;
* Ensuite, remplissez soigneusement toutes les informations financières, photos et signature;
* Enfin cliquez sur le bouton "Enregistrer" pour enregistrer les informations finançières remplies.
Pour accéder aux informations finançières remplies, dirigez-vous sur l'application Web dans le projet concerné, entrez dans ce projet (Dans la partie Information financières) et vous verrez le formulaire d'analyse de risques financier.

# 8. # Mise sur pieds du module AgriculturalLoan
AgriculturalLoan représente un formulaire d'analyse agropastorale dont l'objectif marque la première étape de la demande du crédit agricole qui sera rempli par un producteur avec l'assistance d'un agent (Si le besoin se fait ressenti). 
Auparavant, lorsqu'un agriculteur voulait un crédit agricole, il éffectuait directement une analyse de risque financiers et à partir de là on pouvait lui accorder un crédit agricole. 

Comme changement apporté, nous avons entièrement mis sur pieds le formulaire d'analyse agropastorale. Avant, c'était lorsqu'on remplissait le formulaire d'analyse finançière qu'on pourvait savoir si le projet était éligible pour le finançement ou pas, à travers la décision donnée par l'analyste financier. Maintenant le processus de demande de crédit se fait d'abord par une analyse agropastorale Ensuite une analyse de risque financier. Lorsqu'un producteur souhaite etre financé, après son enregistrement sur la plateforme, on crée son projet.et on lui envoit le lien qui lui permetta d'acceder au formulaire de demande de crédit en ligne. Lorsqu'il finit de remplir ce formulaire, il soumet. Après analyse et étude de ces réponses, on peut determiner si le crédit peut lui etre accordé ou pas. Si il est éligible, maintenant un agent intervient pour remplir avec lui le formulaire d'analyse de risques finançiers. Celà permet à l'agent de vérifier si les informations remplies sur le formulaire d'analyse agropastorale étaient vraies et du coté du producteur celà lui permet de moins dépenser car après le remplissage du formulaire d'analyse agropastorale il saura si son projet est éligible ou pas avant de remplir le formulaire d'analyse financière qui s'avère etre couteux. Ainsi le processus de demande de crédit se fait en deux étapes : formulaire d'analyse agropastorale et formulaire d'analyse de risque financiers.
Pour réaliser ce changement, nous avons mis sur pieds plusieurs formulaires pour récuperer les informations avec des mesures de validation et de sécurité stricte avec des Champs oblogatoires et une sauvegarde progressive, une Barre de progression lors du remplissage du formulaire, Position du curseur sur le premier input lorsqu'on clique sur Suivant d'un formulaire à l'autre, aussi plusieurs API ont été mise sur pieds notamment l'API de génération du lien (qui ne nécessite pas de s'authentifier pour avoir accès), les APi de sauvegarde et d'édition du formulaire. 
La procédure de test est la suivante : 
* Positionnez-vous sue l'instance liée aux test, créer le producteur en question, ensuite son projet;
* Une fois son projet crée, génerer son lien;
* Ensuite accédez au formulaire d'analyse agropastorale à travers le lien en entrant son url dans la barre de recherche sur n'importe quel navigateur;
* A présent remplissez toutes les informations présentes sur le formulaire et accepter la pollitique de confidentialité;
* Enfin sauvegarder le formulaire
Pour visualiser les informations enregistrées sur le formulaire d'analyse agropastorale, dirigez-vous sur l'application Web. Entrez dans le projet concerné, ensuite vous verrez toutes vos informations.

# 10. # Création des Farmers à travers l'application mobile
Farmers représente le module de création, d'édition et de suppression des producteurs. Initialement, la création des farmers se faisait sur le web mais nous avons décidé de le faire à travers le mobile.
Comme changement éffectué, nous avons permit la création des farmers sur le mobile afin d'alléger la tache à l'agent. Pour l'agent qui est sur le terrain il plus simple, accessible, éfficace et rapide pour lui d'enregistrer directement les farmers car il est en contact direct avec eux. Pour effectuer ce changement, nous avons réaliser une interface mobile afin de créer les producteurs et recupéreret directement ces informations à travers la fonctionnalité de sauvegarde.
La procédure de test s'éxécute comme suite :
* Accéder à l'instance liée aux tests, allez Sur l'interface mobile sur le module des farmers
* Ensuite, remplissez soigneusement les informations liées aux farmers;
* Enfin cliquez sur le bouton "Enregistrer" pour sauvegarder les informations du farmer remplies.
Pour accéder aux informations du farmer remplies, dirigez-vous sur l'application Web dans l'interface des farmers et vous verrez le farmer que vous venez d'enregistrer.

# 11. # Choix des zones pour les supervisuers lors de la création des Users
Users est un des modules phares de l'application qui permet l'enregistrement des utilisateurs qui auront accès à la plateforme. En créant l'utilsateur, on lui donne des droits d'accès associés à différents types d'utilisateurs parmi lesquels : l'agent, le superviseur, l'analyste financier, l'administrateur, le super administrateur, l'utilisateur démo, l'analyste financier démo.
Comme changement apporté nous pouvons parler déjà la création de son interface web, l'implémentation de la fonctionnalité qui permet d'éffectuer les restrictions en fonction des droits d'accès et aussi l'implémentation des phénomènes des zones. Phénomène qui permet de placer un utilisateur dans une zone bien définie. Pour un meilleur management et une meilleure gestion au niveau du superviseur, lorsqu'on crèe un superviseur afin qu'il supervise une(des) zone(s) on lui attribue aussi ses zones. 
* Après s'etre positionner dans l'instance liée aux tests, accédez à l'interface Users;
* Cliquez sur l'onglet "créer un user";
* Ensuite un formulaire s'affiche, veuillez remplir toutes les informations du User, assignez lui une instance et une(ou des zones);
* Enfin cliquez sur le bouton "Sauvegarder". 
Votre User enfin crée, vous pouvez accéder à ce dernier sur l'interface des Utilisateurs, le modifier ou meme le supprimer. 

# 12. # Selection et sauvegarde des diagrammes dans Bashboard et mise sur pieds de la carte
Dashboard est un module de notre application qui est considéré comme l'outil utilisé pour le suivi, l'analyse et l'affichage des données. Auparavant, il n'y avait que les diagrammes diposés qui pouvaient sélectionnés par les utilisateurs alors il était question de sauvegarder ces diagrammes sélectionnés en fonction des users et mettre sur pieds la carte de localisation des projets. Pour les réaliser nous avons mis sur pieds le meme processus implémenté dans la sauvegarde des FarmersProjets et Famers.
La procédure de test est la suivante : 
 * Allez Sur l'interface mobile dans l'instance liée aux tests, et positionnez-vous sur l'interface liée aux FarmersProjets ou aux Farmers.
 * La première interface est celle qui représente le dashboard, Le dashboard est divisé en trois blocs parmi lesquels : Finances, impact social et autre. Il y'a trois compatiments au débuts qui permettent d'évaluer les états sur les PRODUCTEURS ENREGISTRÉS, les PRODUCTEURS FINANCÉS, le MONTANT TOTAL DES CRÉDITS et le MONTANT MÉDIAN DES CRÉDITS. Par défaut, tous les diagrammes sont cochés. 
 * A présent, cochons ou décochons les diagrammes sollicités,l'action est instantanée.
 * Si la carte des projets est cochée, vous verrez les différents projets existants en fonction des statuts (enquete, en banque, en cours, en analyse d'impact, terminés et annulés)
 