# Mediatekformation
## Présentation
Ce site, développé avec Symfony 6.4, permet d'accéder aux vidéos d'auto-formation proposées par une chaîne de médiathèques et qui sont aussi accessibles sur YouTube.
La base de données liée à ce projet est au format MySQL.</br>
Ici ne sera présente que les fonctions ajoutées dans le cadre de l'atelier de mes études. Pour voir le projets et les fonctionnalités de base veuillez consulter ce repository: </br>
https://github.com/CNED-SLAM/mediatekformation


Voici le cas d'utilisation les fonctionnalités ajoutés : </br>
<img width="693" height="691" alt="Cas utilisation final" src="https://github.com/user-attachments/assets/88db1d1e-04a9-45a8-b5e0-34b9d4c9b1b8" />




## Les différentes pages
Voici les 10 pages correspondant aux nouvelles fonctionnalités, 5 d'entre elles sont des formulaires de modification ou d'ajout, ou bien la connexion à la partie administrateur du site.


### Page 1 : Les playlists
Cette page présente les playlists.
Une nouvelle colonne à été ajoutée pour présenter le nombre de formations de chaque playlist. 
2 boutons permettent de trier les lignes en ordre croissant ("<") ou décroissant (">").

<img width="1878" height="921" alt="Page playlists" src="https://github.com/user-attachments/assets/014c8b50-cfd5-4ae5-965c-8883535218cc" />


### Page 2 : Détail d'une playlist
Cette page n'est pas accessible par le menu mais uniquement en cliquant sur un bouton "voir détail" dans la page "Playlists".
La ligne ajoutée ici est pour rappeler le nombre de formations de la playlist sélectionnée.
 
<img width="1878" height="921" alt="Détail playlist" src="https://github.com/user-attachments/assets/58dffc55-152c-4948-b95d-139ec159fa86" />


### Page 3 : Connexion à la partie admin 
Cette page n'est pas accessible par le menu mais uniquement en ajoutant /admin dans l'URL du site via la page d'accueil. </br>
Un formulaire s’affiche.</br>
La première partie demande le login avec un champ pour entrer le texte. La deuxième partie est identique mais elle requiert cette fois-ci le mot de passe. En dessous de ces lignes est le bouton pour se connecter.</br>
En cas de connexion invalide, une ligne s'affiche en haut de page informant que l'authentification n'est pas valide. Le login ayant été entré se remet dans la première zone de texte. 

<img width="1878" height="921" alt="Authentification" src="https://github.com/user-attachments/assets/8059b432-f91c-46f2-bd6d-9c5d1228182a" />


### Page 4 : Gestion des formations 
Cette page présente les formations proposées et permet de faire différentes actions vis-à-vis de celles-ci.

La partie haute est identique à la page d'accueil (bannière) mais les boutons présents changent.
Maintenant les 3 boutons visibles sont : Formations, Playlists, Catégories.

La partie centrale contient un tableau composé de 6 colonnes :</br>
• La 1ère colonne ("formation") contient le titre de chaque formation.</br>
• La 2ème colonne ("playlist") contient le nom de la playlist dans laquelle chaque formation se trouve.</br>
• La 3ème colonne ("catégories") contient la ou les catégories concernées par chaque formation (langage…).</br>
• La 4ème colonne ("date") contient la date de parution de chaque formation.</br>
• La 5ème contient la capture visible sur YouTube, pour chaque formation.</br>
•La 6ème colonne (“Actions) contient les possibilités d'actions pour chaque formation.</br>

En haut des colonnes "formation", "playlist" et "date", 2 boutons permettent de trier les lignes en ordre croissant ("<") ou décroissant (">").
Pour les colonnes "formation" et "playlist", il est possible de filtrer les lignes en tapant un texte : seuls les lignes qui contiennent ce texte sont affichées. Si la zone est vide, le fait de cliquer sur "filtrer" permet de retrouver la liste complète.</br>
Au niveau de la catégorie, la sélection d'une catégorie dans le combo permet d'afficher uniquement les formations qui ont cette catégorie. Le fait de sélectionner la ligne vide du combo permet d'afficher à nouveau toutes les formations.</br>
Par défaut la liste est triée sur la date par ordre décroissant (la formation la plus récente en premier).

Le fait de cliquer sur une miniature permet d'accéder à la page contenant le détail de la formation.</br>
Cliquer sur le bouton “Supprimer" affiche une fenêtre pop-up vous demandant de confirmer votre action. Cliquer sur “Annuler” fera que rien ne sera changé. Cliquer sur “Oui”, supprimera la formation de la liste. À faire avec précaution car aucunes des informations de cette formation ne seront récupérables.</br>
Le bouton “Editer” permet d'accéder à la cinquième page présentée ici, contenant un formulaire de modification de la formulation voulue.

<img width="1878" height="921" alt="Gestion formations" src="https://github.com/user-attachments/assets/0eb0aeee-be15-492d-ab73-e4af34913f26" />


### Page 5 : Modification d'une formation 
Cette page n'est pas accessible par le menu mais uniquement en cliquant sur le bouton “Editer” dans la page "Formations" de la partie administrateur.</br>
La partie haute est identique à la page de gestion des formations (bannière et menu).

Un formulaire avec 6 zones s'affiche avec les informations de la formation voulue : </br>
• La première zone est celle de la date de parution de la formation. Il y a donc 5 champs prévus pour modifier : le jour, le mois, l'année, l'heure, les minutes.</br>
• La seconde zone est à propos du titre de la formation, il suffit de taper les changements dans la zone.</br>
• La troisième zone est pour l’id de la vidéo, c'est une zone de texte. </br>
• La quatrième zone est pour choisir la playlist, c'est une liste et cela ne permet de ne faire qu'un seul choix. </br>
• La cinquième zone est un combo, cela permet d'affilier plusieurs catégories à une même formation. </br>

Enfin en bas de page est un bouton pour enregistrer les éventuels changements.

<img width="1878" height="921" alt="Editer formation" src="https://github.com/user-attachments/assets/444b5643-86a3-4298-9290-5102d471b8ad" />


### Page 6 : Ajout d'une formation 
Cette page n'est pas accessible par le menu mais uniquement en cliquant sur le bouton “Ajouter une nouvelle formation” dans la page "Formations" de la partie administrateur.</br>
La partie haute est identique à la page de gestion des formations (bannière et menu).

Le formulaire est identique à la modification mais les champs sont vides sauf celui de la date qui se met automatiquement à la date et l'heure du jour. 

<img width="1878" height="921" alt="Ajout formation" src="https://github.com/user-attachments/assets/3cf71f21-9667-46ba-94a5-163a0d8543ac" />


### Page 7 : Gestion des playlists
Cette page présente les playlists proposées et permet de faire différentes actions vis à vis de celles-ci.

La partie haute est identique à la page de gestion des formations. Un bouton “Ajouter une nouvelle playlist” est présent. Il mène à la neuvième page présentée.

La partie centrale contient un tableau composé de 4 colonnes :</br>
• La 1ème colonne ("playlist") contient le nom de la playlist</br>
• La 2ème colonne ("nombre de formations") contient le nombre de formation contenu dans la playlist.</br>
• La 3ème colonne ("catégories") contient la ou les catégories concernées par chaque playlist</br>
• La 4ème colonne (“Actions”) contient les possibilités d'actions pour chaque formation.

Au niveau de la colonne "playlist", 2 boutons permettent de trier les lignes en ordre croissant ("<") ou décroissant (">"). Il est possible de filtrer les lignes en tapant un texte : seuls les lignes qui contiennent ce texte sont affichées. Si la zone est vide, le fait de cliquer sur "filtrer" permet de retrouver la liste complète.</br>
Un combo est affiché en haut de la colonne des catégories, la sélection d'une catégorie dans celui-ci permet d'afficher uniquement les playlists qui ont cette catégorie. Le fait de sélectionner la ligne vide du combo permet d'afficher à nouveau toutes les playlists.</br>
Par défaut la liste est triée sur la date par ordre décroissant (la playlist la plus récente en premier).

Un bouton “Supprimer” est présent, il n'est possible de l'actionner seulement si la playlist ne contient aucune formation. Cliquer sur ce bouton affiche une fenêtre pop-up vous demandant de confirmer votre action. Cliquer sur “annuler” fera que rien ne sera changé. Cliquer sur “Oui”, supprimera la playlist de la liste. À faire avec précaution car aucunes des informations de cette playlist ne seront récupérables.</br>
Le fait de cliquer sur le bouton “Editer” permet d'accéder à la huitième page contenant un formulaire de modification de la playlist voulue.

<img width="1878" height="921" alt="Gestion playlists" src="https://github.com/user-attachments/assets/758a8368-5665-476a-b494-6e44211baede" />


### Page 8 : Modification d'une playlist 
Cette page n'est pas accessible par le menu mais uniquement en cliquant sur le bouton “Editer” dans la page "Playlist" de la partie administrateur.</br>
La partie haute est identique à la page de gestion des formations (bannière et menu).

Un formulaire avec 2 zones s'affiche : </br>
• La première zone est à texte et est remplie du nom actuel de la playlist.</br>
• La seconde est identique mais elle est pour la description.</br>

Chacun de ces champs peut être modifié et ensuite enregistré grâce au bouton en dessous de ces deux zones. </br>
Après le formulaire se trouve la liste de toutes les formations liées à cette playlist. 

<img width="1878" height="921" alt="Editer playlist" src="https://github.com/user-attachments/assets/43f91ea0-a74e-41f0-8546-c9c264b0910b" />


### Page 9 : Ajout d'une playlist 
Cette page n'est pas accessible par le menu mais uniquement en cliquant sur le bouton “Ajouter une nouvelle playlist” dans la page "Playlist" de la partie administrateur.
La partie haute est identique à la page de gestion des formations (bannière et menu).

Un formulaire avec 2 zones à texte s'affiche : 
La première est pour le nom de la playlist, la seconde est pour la description.
Un bouton “Enregistrer” est présent juste en dessous.

<img width="1878" height="921" alt="Ajout playlist" src="https://github.com/user-attachments/assets/cad913a8-473a-45c9-9453-d3a9eee19252" />


### Page 10 : Gestion des catégories 
Cette page présente les catégories des playlists et des formations, il est possible de les supprimer et d’en ajouter des nouvelles.

La partie haute est identique à la page de gestion des formations. </br>
Un champ de texte et un bouton “Ajouter” sont présents. Ils permettent de créer une nouvelle catégorie. 

La partie centrale contient un tableau composé de 2 colonnes :</br>
• La 1ère colonne ("Catégorie") contient le nom de chaque catégorie.</br>
•La 2ème colonne (“Suppression”) contient un bouton de suppression pour chaque catégorie.</br>

Le bouton “Supprimer” n'est utilisable seulement si la catégorie n’est liée à aucune formation ou playlist. Cliquer sur ce bouton affiche une fenêtre pop-up vous demandant de confirmer votre action. Cliquer sur “annuler” fera que rien ne sera changé. Cliquer sur “Oui”, supprimera la catégorie de la liste. 

<img width="1878" height="921" alt="Gestion catégories" src="https://github.com/user-attachments/assets/9b731341-9b60-4092-90fc-c59964299f77" />


## Test de l'application en local
- Vérifier que Composer, Git et Wampserver (ou équivalent) sont installés sur l'ordinateur.</br>
- Télécharger le code et le dézipper dans www de Wampserver (ou dossier équivalent) puis renommer le dossier en "mediatekformation".</br>
- Ouvrir une fenêtre de commandes en mode admin, se positionner dans le dossier du projet et taper "composer install" pour reconstituer le dossier vendor.</br>
- Dans phpMyAdmin, se connecter à MySQL en root sans mot de passe et créer la BDD 'mediatekformation'.</br>
- Récupérer le fichier mediatekformation.sql en racine du projet et l'utiliser pour remplir la BDD (si vous voulez mettre un login/pwd d'accès, il faut créer un utilisateur, lui donner les droits sur la BDD et il faut le préciser dans le fichier ".env" en racine du projet).</br>

De préférence, ouvrir l'application dans un IDE professionnel. L'adresse pour la lancer est : http://localhost/mediatekformation/public/index.php

## Tester l’application en ligne 
Le processus est proche de celui de l'application en local.</br>
- Vérifier que Composer et Git sont installés sur votre ordinateur, l’utilisation d’un IDE professionnel est recommandé pour effectuer certains changements. </br>
- Dézipper le projet dans votre ordinateur. Ouvrir une fenêtre de commandes en mode admin, se positionner dans le dossier du projet et taper "composer install" pour reconstituer le dossier vendor.</br>
- Choisir un hébergeur et importer vos fichiers dans le gestionnaire de fichiers de votre hébergeur. </br>
- Dans l'espace base de données de votre hébergeur, créer la BDD 'mediatekformation'.</br>
- Récupérer le fichier mediatekformation.sql en racine du projet de base (voir url en début de readme) et l'utiliser pour remplir la BDD chez votre hébergeur (si vous voulez mettre un login/pwd d'accès, il faut créer un utilisateur, lui donner les droits sur la BDD et il faut le préciser dans le fichier ".env" en racine du projet).</br>
- Modifier le fichier .env pour faire en sorte que l’URL de la base de données soit celui fourni par votre hébergeur. </br>

L’adresse pour lancer l’application sera de ce type : http://votre-domaine/mediatekformation/public/index.php
