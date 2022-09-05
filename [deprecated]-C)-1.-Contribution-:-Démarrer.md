# Contribution

Ce guide de contribution va présenter en grande partie comment contribuer au code. 

Pour reporter un problème ou une amélioration, vous pouvez ouvrir un ticket (issue) en suivant les templates mis à disposition.

Merci de respecter le [Code de Conduite](https://github.com/LUCILE-DECROZANT-TRIQUENAUX-EIRL/huntington-avenir-bdd/blob/master/CODE_OF_CONDUCT.md) pour chaque contribution.

## Prérequis

## Organisation et gestion du projet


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

