# Utilisation

Cette application permet à aux administrateurices de la base de données de gérer les adhérent·es d'une association. 
La base de données permet actuellement de créer des utilisateurices, de leur donner des rôles prédéfinis, et d'exporter les données si besoin (format CSV ou PDF).

## Rôles


| Rôle | Description |
| ----------- | ----------- |
| Administrateurice de la base de données | Peut consulter ou restaurer les données archivées non sensibles. |
|Administrateurice des données sensibles|Peut consulter ou restaurer les données sensibles archivées.|
|Gestionnaire|Permet d'afficher, éditer, supprimer les données non sensibles d'autres comptes, de créer des comptes utilisateurice,  d'éditer les rôles d''autres comptes (mis à part les rôles sensibles) et de consulter, modifier et supprimer des informations dans l'annuaire des professionnels de santé.|
|Gestionnaire des données sensibles|Permet d'afficher, éditer, supprimer les données sensibles d'autres comptes et  d'éditer les rôles liés aux données sensibles.|
|Informateurice|Permet de créer, afficher, éditer et supprimer un événement ou une newsletter et d''envoyer les newsletters.|
|Adhérent.e|Permet de recevoir la newsletter, les convocations à l'AG, les invitations aux événements, de consulter les documents des AG des années de cotisation, de voir les événements *privés* et de renouveler son adhésion.|
|Ex-adhérent.e|Permet de recevoir une relance pour adhérer à l''association, renouveler son adhésion et  consulter les documents des AG des années de cotisation.|
|Mécène|Peut faire des dons.|
|Sympathisant.e|Peut recevoir la newsletter et adhérer à l''association.|
|Consultation de l'annuaire|Donne l'accès à la consultation de l'annuaire des professionnels de santé.|
|Inscrit.e|Permet de voir les informations de son compte, de les éditer, de les archiver et de demander l'accès à l'annuaire des professionnels de santé.|

## Navigation dans l'application

L'application n'est utilisable qu'en se connectant avec un des comptes créés au préalable.
La navigation dans l'application peut s'effectuer avec les différents boutons présents dans le corps de la page, avec la barre de menu ou avec le fil d'Ariane.

### Partie administration

On peut accéder à cette page à partir du menu déroulant *Administration* ou du fil d'Ariane.

![Capture d'écran de la page d'adminisatration, on y voit un carte avec écrit "Gestion de l'administration" dessus](https://hostpic.xyz/files/1562078980830795275.png)

En passant la souris sur la carte, on a le choix entre afficher la liste des utilisateurices et en ajouter un.e nouvel.le.

**Liste des utilisateurices**

![La vue liste est affichée. On y voit en particulier un.e utilisateurice nommé.e admin qui a 5 rôles, 3 boutons à droite de ces rôles](https://hostpic.xyz/files/1562079138586095513.png)

Cette page permet d'avoir une vue d'ensemble de toustes les utilisateurices . 
Sur chaque ligne de la liste présentant les utilisateurices avec leur nom et leurs rôles, on peut effectuer plusieurs actions (éditer/supprimer/voir le profil d' un·e utilisateurice) rapidement.

Par défaut, les utilisateurices sont trié·es par numéro d'identifiant, en ordre croissant. Un clic sur cette icône à droite de la colonne *Identifiant*![Icône présentant deux flèches, une pointant vers le haut, l'autre vers le bas](https://i.ibb.co/G95vb1K/trier.png) les triera par ordre décroissant. Pour trier selon un autre critère, il faut cliquer sur cette même icône à droite du critère voulu.

En haut de la liste des utilisateurices se trouve une barre de recherche permettant de recherche un.e utilisateurice selon son nom. Au bout de cette barre, un bouton + permet d'ajouter un.e nouvel.le utilisateurice. Les 3 autres icônes permettent d'exporter les données, soit en les copiant dans le presse-papiers, soit au format CSV ou PDF.
![Barre de recherche avec 4 bouton à droite, le bouton d'ajout tout à droite en rose](https://hostpic.xyz/files/15586892011939893637.png)

Le profil des utilisateurices permet d'accéder à d'autres options : 
![Profil de l'utilisateurice admin, avec un menu sur le coté](https://hostpic.xyz/files/1562079945871182837.png)

**Création d'utilisateurice**

On peut accéder à cette page à partir du bouton + sur la liste des utilisateurices, de la page d'admnistration ou à partir du menu déroulant *Administration*. 

Chaque utilisateurice créé·e doit avoir un nom unique, un rôle n'est pas nécessaire.
L'id est renseigné automatiquement.

**Édition**

Cette page est accessible à partir de la page de profil et de la liste des utilisateurices.
Il est possible de modifier le nom d'utilisateurice (pour un nom qui n'existe pas déjà), les rôles, et le mot de passe.