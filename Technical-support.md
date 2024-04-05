Welcome to the Technical AgrixTech Wiki.

Ce support technique a pour but de documenter tous les changements éffectués récemment dans l'application du point de vue technique. 
Avant de commencer cette documentation, nous devons savoir que l'application Web est dévelopée à partir des technologies telles que : Le Vuejs, Boostrtap, les bibliothèques Js en frontend; Et en backend NodeJs et Jwt. L'application mobile est éssentiellement developpée à partir de Flutter.

# 1. #Selection des éléments de farmersProjects ou Farmers dans les dataTable et sauvegarde des élements cochés en fonction d'un user
Pour réaliser cette fonctionnalité, nous avons procéder comme suite : 
 Après avoir cocher les éléments qui nous interessent, dans le bouton "Enregistrer", nous avons implémenter une méthode depuis le store userstore qui consomme une API dans le backend. Cette API permet d'éffectuer un patch sur la collection users. Le patch qu'il éffectue actuellement lui permet de modifier cette collection tout en sauvegardant ces modifications à travers l'url : https://us-central1-agrix-chat.cloudfunctions.net/agrixAdvisor/V1/management/users/saveFieldSelectedProject/${currentUserID} ou https://us-central1-agrix-chat.cloudfunctions.net/agrixAdvisor/V1/management/users/saveFieldSelectedProject/${currentUserID} en fonction du besoin (FarmersProjects ou Farmers).

 # 2. # Notification lorsqu'il y'a une (des) nouvelles taches pour un projet dans l'interface FarmersProject
Pour mettre sur pieds cette fonctionnalité, nous avons fait ceci : 
 

 