Welcome to the Technical AgrixTech Wiki.

Ce support technique a pour but de documenter tous les changements éffectués récemment dans l'application du point de vue technique. 
Avant de commencer cette documentation, nous devons savoir que l'application Web est dévelopée à partir des technologies telles que : Le Vuejs, Boostrtap, les bibliothèques Js en frontend; Et en backend NodeJs et Jwt. L'application mobile est éssentiellement developpée à partir de Flutter.

 # 1. Selection des éléments de farmersProjects ou Farmers dans les dataTable et sauvegarde des élements cochés en fonction d'un user
Pour réaliser cette fonctionnalité, nous avons procéder comme suite : 
 Après avoir cocher les éléments qui nous interessent, dans le bouton "Enregistrer", nous avons implémenter une méthode depuis le store userstore qui consomme une API dans le backend. Cette API permet d'éffectuer un patch sur la collection users. Le patch qu'il éffectue actuellement lui permet de modifier cette collection tout en sauvegardant ces modifications.

 # 2. Notification lorsqu'il y'a une (des) nouvelles taches pour un projet dans l'interface FarmersProject
Pour mettre sur pieds cette fonctionnalité, nous avons fait ceci : 
 Dans le datatable nous avons implémenté un computed qui permet de vérifier lorsqu'il y'a une nouvelle tache pour ce projet. Dans le cas où il y'en a il retourne le nombre de taches pour ce projet, dans le cas où il n'y en a aucunes il ne retourne rien.

 # 3. Création, sauvegarde et affichage du formulaire d'analyse d'impact
Pour implémenter ceci nous avons éffectué comme suite :
 Cette fonctionnalité a été réalisée depuis l'application web. Il était question de réaliser une interface web pour récupérer avec plusieurs champs à remplir, ensuite sur le bouton "Enregistrer" nous avons implémenté une methode depuis le store qui consomme une API d'enregistrement et de mise à jour du formulaire. Pour l'affichage, nous avons implémenté une API qui "GET" le formulaire en question et le display une fois sur la vue.

# 4. Coloriation des dates des taches (simples ou spéciales) assignées selon les périodes.
Pour éffectuer ce coloriage, nous avons procédé ceci : 
 Dans le datatable, nous récupérons toutes les dates, et nous les traitons dans une méthode. Si nous sommes à un jour de la date limite et que les taches n'ont pas encore été traitées nous affectons la couleur jaune aux dates, si les taches ont déjà été traitées nous affectons la couleur verte, dans le cas contraire nous les affectons la coleur rouge. 

# 5. Ajout de certaines informations concernant les taches ayant le statut Received, In progress et failed
Pour mettre sur pieds ceci, nous avons exploité les données que nous avions déjà pour récuperer le nom, le numéro de téléphone et le groupe pour les différents statuts : Reçu, Envoyé et Echoué.

# 6. Sauvegarde de la langue pour un utilisateur
Le processus de sauvegarde de la langue est le meme que la sauvegarde des élements de FarmersProjects et Farmers. La langue est sauvegardée en fonction des users.

# 7. Affectation de la langue du créateur lors de la création d'un nouveau user 
Lors de la création d'un nouveau utilisateur on affecte directement la langue de l'utilisateur au nouveau user. Dans le formulaire de création des utilisateurs, dans le bouton "Enregistrer", nous avons inséré une methode qui permet d'enregistrer le nouveau utilisateur et de lui affecter une langue.

# 8. Ajout des champs, photos et calculs dans les Financials
Pour réaliser cela, nous avons juste rajouter quelques champs recquis, ensuite implémenté quelques computed pour retourner les resultats de nos calculs.

# 9. Mise sur pieds du module AgriculturalLoan
Pour mettre sur pieds le module AgriculturalLoan, nous avons premièrement crée une API dans le backend qui permet de générer les liens pour accéder à un formulaire. Une fois le lien généré, nous pouvons accéder au formulaire d'analyse agropastorale. Nous avons crée trois API, une API qui permet d'enregistrer le formulaire, une autre pour le modifier et une dernière qui permet de recupérer et afficher ce formulaire. Ce formulaire est constitué de plusieurs mini-formulaires, avec des mesures de validation et de sécurité stricte avec des Champs obligatoires, une sauvegarde progressive et une sauvegarde définitive. une Barre de progression qui change en fonction de la sauvegarde progressive. 

# 10. Création des Farmers à travers l'application mobile
Pour ceéer les producteurs à travers le mobile, il était question de créer une interface pour pouvoir récupérer les différentes informations sur le pharmer avec des critères de validatons strictes. Aussi nous avons créer une API qui permettra de sauvegarder ces farmers.

# 11. Selection et sauvegarde des diagrammes dans Bashboard et mise sur pieds de la carte
Lescénario est le meme que celui de la sauvegarde des projets et des producteurs en fonction des utilisateurs.


