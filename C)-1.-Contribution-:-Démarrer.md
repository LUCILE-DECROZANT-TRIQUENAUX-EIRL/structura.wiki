# Contribution

Ce guide de contribution va présenter en grande partie comment contribuer au code. 

Pour reporter un problème ou une amélioration, vous pouvez ouvrir un ticket (issue) en suivant les templates mis à disposition.

Merci de respecter le [Code de Conduite](https://github.com/LUCILE-DECROZANT-TRIQUENAUX-EIRL/huntington-avenir-bdd/blob/master/CODE_OF_CONDUCT.md) pour chaque contribution.

## Prérequis

### Librairies utilisées

**Back** 

- Symfony 4.3.2
- PHPunit 7.5
- Mink 1.7.1 (lastest)
- Google Chrome ou Chromium
- Symfony PHPUnit-Bridge 4.3.1
- Doctrine Migrations 2.0.0
- Doctrine Test Bundle 5.0.3
 

**Front**

- Bootstrap 4
- jQuery
- DataTables

### À installer

- PHP en version 7.2 au minimum
  - Extension xml
  - Extension curl
- Composer (gestionnaire de dépendance)
- MySQL (avec un user créé)
- Git
- Symfony client (https://symfony.com/download)

## Lancer le projet

Afin d'obtenir la structure de la base de données et des utilisateurices basiques :

- Se placer à la racine du projet puis exécuter les commandes suivantes

- `composer install` (port MySQL : 3306)    

- `bin/console doctrine:database:create`

- `bin/console doctrine:migration:migrate`

- `bin/console doctrine:fixtures:load --append`  

- `./server_start_aaasso.sh --env=dev` 

:bulb: Toutes les options du démarrage du serveur sont accessibles via `./server_start_aaasso.sh --help`

Pour utiliser l'application, se connecter avec le compte `admin` avec le mot de passe `a` (tous les comptes affichés dans la liste ont le même mot de passe).

Si le paquet `phpunit` n'est pas installé à l'échelle du système, les tests doivent être lancés avec `./vendor/bin/simple-phpunit`

## Organisation et gestion du projet


### Organisation des fichiers

Symfony utilise un modèle **MVCRF** : Modèle Vue Controller Repository Form

- **src/AppBundle**
  - *Controller* : contrôleurs
  - *Entity* : modèles
  - *Form* : formulaires
  - *Repository* :  classes utilitaires qui permettent d'enregistrer des méthodes en lien direct avec la base de données
  - *Resources* : views
- **web** : ressources à envoyer (images, css, javascript)
- **tests/AppBundle** : fichiers de test
  - *Functionnal* : Tests fonctionnels. Les données sont issues d'une connection à une BDD de test dédiée.
    - *Page* : Tests des interractions utilisateur sur les pages de l'application (accès, clic, formulaires, etc...). Un fichier par page et par rôle. (Ex: `MemberListRoleAdminTest.php`)
    - *Repository* : Tests des repository. Un fichier par repository. (Ex: `UserRepositoryTest.php`)
  - *Unit* : Tests unitaires. Les données sont mockées et n'utilisent pas de connection à une BDD
    - *Entity* : Tests unitaires des entités. Un fichier de test par entity. (Ex: `UserTest.php`)
    - *Service* : Tests unitaires des services. Un fichier par service. (Ex: `RouteServiceTest.php`)


### Workflow 
Afin de respecter le workflow, merci d'utiliser le Kanban de l'onglet projet. Ce kanban présente différentes colonnes avec les issues et leur état d'avancement :

- **À faire** : les issues à résoudre pour la version du logiciel en cours
- **En cours** : les issues sur lesquelles on est en train de travailler
- **En attente de validation** : une fois qu'une issue a été développée en local, elle passe dans en attente de validation par une autre personne qui reteste l'issue.
  - *Si tout est bon* : la personne qui reteste clôt l'issue
  - *Sinon* :
  - Si c'est une fonctionnalité listée dans l'issue qui manque, un commentaire sera ajouté sur l'issue et déplacée dans À faire
  - S'il y a des bugs, pour chacun des bugs, une issue sera ouverte pour chaque bug rencontré et clôture de l'issue qui décrit les fonctionnalités à rajouter.
- **Terminé** : les fonctionnalités développées / bugs résolus et validés (les issues closes se mettent automatiquement dans cette colonne)

### Organisation des branches

 - `master` : Branche stable. On fusionne dessus : 
   - `test` quand une release stable est sortie
   - les branches hot fix une fois qu'elles ont été testées et approuvées
 - `develop` : Branche non stable. Le code est poussé dessus.
 - `test` : Branche non stable. On fusionne dessus : 
   - `develop` quand on veux la tester avec travis ou quand un sprint est terminé
   - les branches hot fix qu'on utilise pour corriger les bugs urgents
   - les pull-requests des contributeurices qui ne sont pas membres du projet

### Git Hooks

Les git hooks sont placés dans dans le dossier hooks à la racine du projet. Afin qu'ils soient utilisées un lien symbolique doit être créé entre .git/hooks et les hooks correspondant. Ces liens sont créés automatiquement après exécution de la commande `composer install`

**pre-push**

Ce hook se lance avant la commande `git push`. 
- Le hook lance les tests via la commande `./vendor/bin/simple-phpunit`. Le résultat est logué dans tmp et le hook bloque le push si les tests échouent.
- Le hook vérifie également si le code correspond au standard défini dans .phpcs.xml.  Le résultat est logué dans tmp et le hook bloque le push si des erreurs ou warnings sont détectés.

Note : l'option `--no-verify` permet d'ignorer le hook

**post-merge**

Après la commande `git pull`, le hook vérifie si la branche correspond à une branche de la liste des branches de développement. Si oui, le script propose de mettre à jour la base de données.

**composer**

Dans le fichier composer.json à la racine, section `post-install-cmd`, les commandes suivantes créent les liens symboliques :
- `ln -s -f ../../hooks/post-merge .git/hooks/post-merge`
- `ln -s -f ../../hooks/pre-push .git/hooks/pre-push`

### PHPCS

Dans le fichier composer.json à la racine, section "require-dev", `"squizlabs/php_codesniffer": "3.*"` permet l'installation de PHPCS via composer.
Le fichier `.phpcs.xml` contient le standard utilisé pour tester le code.

Actuellement, le standard vérifie les fichiers placés dans `src` .
Les propriétés vérifiées sont : 
- la présence de documentation
- que l'indentation suit un style Allman
- que l'indentation est exactement de 4 espaces
- l'absence de code commenté
- que la complexité cyclomatique est inférieure à 4
- que les opérateurs sont espacés correctement (un espace avant et après)

Pour utiliser manuellement phpcs, la commande `vendor/bin/phpcs` peut être utilisé.
- Il est possible de spécifier un fichier particulier à vérifier : `vendor/bin/phpcs chemin/vers/fichier.php` 
- différent type de rapport sont disponible, à selectionner via l'option `--report=[type]`. Parmi les possibilités, 
  - `--report=source` montre les erreurs les plus courantes
  - `--report=summary` montre le nombre d'erreurs par fichier
  - `--report=info` propose des statistique sur la manière dont est écrite le code

L'ensemble de la documentation est disponible ici : [PHPCS](https://github.com/squizlabs/PHP_CodeSniffer/wiki)

## Créer une pull-request

Les seules pull-requests acceptées sont celles faites sur la branche `test` en externe et dont les tests passent.

