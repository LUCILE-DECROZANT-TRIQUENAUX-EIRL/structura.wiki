# Contribution

Ce guide de contribution va présenter en grande partie comment contribuer au code. 

Pour reporter un problème ou une amélioration, vous pouvez ouvrir un ticket (issue) en suivant les templates mis à disposition.

Merci de respecter le [Code de Conduite](https://github.com/LUCILE-DECROZANT-TRIQUENAUX-EIRL/huntington-avenir-bdd/blob/master/CODE_OF_CONDUCT.md) pour chaque contribution.

## Prérequis

### Librairies utilisées

**Back** 

- Symfony 3.4.28
- PHPunit 7.5
- Symfony PHPUnit-Bridge 4.3.1
- Doctrine Migrations 2.0.0
- Doctrine Test Bundle 5.0.3
 

**Front**

- Bootstrap 4
- jQuery
- DataTables

### À installer

- PHP en version 7.2 au minimum
- Composer (gestionnaire de dépendance)
- MySQL (avec un user créé)
- Git

## Lancer le projet

Afin d'obtenir la structure de la base de données et des utilisateurices basiques :

- Se placer à la racine du projet puis exécuter les commandes suivantes

- `composer install` (port MySQL : 3306)    

- `bin/console doctrine:database:create`

- `bin/console doctrine:migration:migrate`

- `bin/console doctrine:fixtures:load --append`  

- `php bin/console server:run` 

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


## Conventions de code

### Conventions de nommage

De manière générale, les noms doivent être les plus clairs possibles (quitte à ce qu'ils soient longs) et en anglais.

- **Fichiers php** (dans src/AppBundle/..) : le nom commence par une majuscule, chaque  nouveau mot commence par une majuscule.
- **Fichiers twig** (dans src/AppBundle/Resources) : le nom commence par une minuscule
- **Variables et méthodes** : le nom commence par une minuscule, chaque nouveau mot commence par une majuscule.


### Indentation 

L'alignement des accolades ouvrantes et fermantes respecte le style Allman

```
fonction()
{
}
```


### Commentaires 

Les commentaires, comme le nom des variables et des fichiers, seront en anglais, avec un espace après le caractère de commentaire et une majuscule pour commencer le commentaire.


### Code

Dans les contrôleurs, les routes configurées en mode annotation.


###  Tests 

**Tests fonctionnels**

Chaque page créée doit être testée, ainsi que ses interactions avec les autres pages et ce pour chaque rôle.

De ce fait une architecture a été mise en place selon le modèle suivant : 

Une base de données de test dédiée est créee à chaque fois que les tests sont exécutés.

https://github.com/dmaicher/doctrine-test-bundle#debugging
https://github.com/dmaicher/doctrine-test-bundle/blob/master/tests/Functional/FunctionalTest.php

**Tester l'interface**

Pour tester les scripts Javascript, il est nécessaire de faire appel à un émulateur de navigateur qui fera appel à la logique de Javascript.
Nous avons choisi dans le cadre de ce projet [Mink couplé à ChromeDriver](http://mink.behat.org/en/latest/drivers/chrome.html). Chrome offre plus de fonctionnalités que les autres drivers, et Mink permet de coupler ce driver avec PHPUnit.

`composer require dmore/chrome-mink-driver` permet d'installer Mink couplé à ChromeDriver.

Pour lancer ChromeDriver afin de l'utiliser pour un test, il faut utiliser une des ces deux commandes :
 
`google-chrome-stable --remote-debugging-address=0.0.0.0 --remote-debugging-port=9222
`
`chromium-browser --remote-debugging-address=0.0.0.0 --remote-debugging-port=9222
`
Le serveur devra aussi être lancé en parallèle pour pouvoir effectuer les tests. une fois le serveur lancé, les tests sont exécutés avec `./vendor/bin/simple-phpunit`.

**Tests unitaires**

Les méthodes des modèles (Entity) doivent aussi être testées.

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

Actuellement, le standard vérifie les fichiers placés dans `src/AppBundle` .
Les propriétés vérifiées sont : 
- la présence de documentation
- que l'indentation suit un style Allman
- que l'indentation est exactement de 4 espaces
- l'absence de code commenté
- que la complexité cyclomatique est inférieure à 4
- que les opérateurs sont espacés correctement (un espace avant et après)

Pour utiliser manuellement phpcs, la commande `vendor/bin/phpcs` peut être utilisé.
- Il est possible de spécifier un fichier particulier à vérifier : `vendor/bin/phpcs src/AppBundle/AppBundle.php` 
- différent type de rapport sont disponible, à selectionner via l'option `--report=[type]`. Parmi les possibilités, 
  - `--report=source` montre les erreurs les plus courantes
  - `--report=summary` montre le nombre d'erreurs par fichier
  - `--report=info` propose des statistique sur la manière dont est écrite le code

L'ensemble de la documentation est disponible ici : [PHPCS](https://github.com/squizlabs/PHP_CodeSniffer/wiki)

