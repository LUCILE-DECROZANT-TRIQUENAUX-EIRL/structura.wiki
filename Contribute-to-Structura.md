You want to contribute to this project? You are welcome! There is a lot of ways you can contribute to Structura, for example:
- suggesting new features,
- reporting bugs,
- providing us mockups for existing or waiting to be created pages,
- talking about Structura with others,
- hunting bugs and vulnerabilities,
- coding new functionalities,
- reworking existing features to improve performances,
- implementing new mockups,
- developing tests (unit or functional),
- providing us a way to package the app for an easier installation (we are not sys admins and we would be glad to have some help on this particular point).

You can discuss with us under the [GitHub Discussions tab](https://github.com/LUCILE-DECROZANT-TRIQUENAUX-EIRL/structura/discussions) or open issues under the [GitHub Issues tab](https://github.com/LUCILE-DECROZANT-TRIQUENAUX-EIRL/structura/issues). We have mainly documented how to contribute by developing but if you have any questions about other ways to contribute, ask us so we will improve this documentation.

Please keep in mind that you have to respect our [Code of conduct](https://github.com/LUCILE-DECROZANT-TRIQUENAUX-EIRL/huntington-avenir-bdd/blob/master/CODE_OF_CONDUCT.md) when contributing (whether it's developing or discussing with us).

# I- Workflow

We (try to) use GitHub projects to manage Structura development. Each Kanban represents a big milestone and contains issues sorted by progression:

- **Todo**: issues to be solved for this milestone to end
- **In progress**: issues currently worked on
- **Wainting tests**: when an issue is developed, another person contributing to Structura will test it.: until it's tested, the issue will stay in this column, and when it's tested, it will be sorted according to this algorithm:
  - *everything is alright*: the issue is closed
  - *a feature (listed in the issue) is missing*: a comment is added to specify what is missing and the issue is put in the **Todo** column
  - *if there is a bug in a feature (listed in the issue)*: a comment is added to specify the problem and the issue is put in the **Todo** column
  - *if there is a bug in another feature as a side effect*: for each bug, a new issue is opened and added to the project in the **Todo** column
- **Done**: closed issues

Please use the issue templates when opening a new one to make it easier for us to resolve it.

The only accepted pull requests are those on the `develop` branch **and** with which tests run smoothly.

# II- Installing your local environment

## 1- Prerequisite

- PHP (at least 8.1)
- PHP extensions:
  - xml
  - curl
  - mysql
  - mbstring
  - intl
  - gd

- Composer
- MySQL or MariaDB (with an existing user)
- Git
- [Symfony client](https://symfony.com/download)

## 2- Locally run your project

To get the database structure and some data, please follow those steps:

- go to the project root, then execute those commands

- `composer install` (if asked and you don't know it, default MySQL / MariaDB port is 3306): it installs backend libraries and setup the project

- `bin/console doctrine:database:create`: it creates the database schema

- `bin/console doctrine:migration:migrate`: it run all database updates 

- `bin/console doctrine:fixtures:load --append`: it generates dummy data

- `./server_start_aaasso.sh --env=dev`: it starts the local server

:bulb: All of the server starting script options are available by doing `./server_start_aaasso.sh --help`

You will then need to open http://127.0.0.1:8000 in your favorite web browser. 

To connect to the app, a dummy account is available, its username is `admin` and its password is `a`.

Before pushing, you'll need to run Structura tests. if the `phpunit` package is not installed on your system, you will have to do `./vendor/bin/simple-phpunit`.

## 3- Git branches

We maintain several branches:

- `main`: the stable branch, nothing is directly pushed on it
- `develop`: the main development branch, containing the milestone code until it is done
- `l10n_develop`: used when we maintained a translation of Structura with Crowdin

You are asked to name your branches like so when working:
- `develop-[issue-identifier]`, e.G. `develop-43`: a branch to develop a specific issue, it will be merged on `develop` until the whole milestone is done
- `hotfix-[issue-identifier]`, e.G. `hotfix-14`: a branch to develop a hotfix, it will be merged on `main` as soon as the bug is fixed and the code is tested

## 4- Utils
### a- Git hooks

Git hooks are placed in the `hooks` folder at project root. To be available, a symbolic link has to be created between `.git/hooks` and `hooks`. Those links are automatically created during the Composer installation, using the `post-install-cmd` section:
- `ln -s -f ../../hooks/post-merge .git/hooks/post-merge`
- `ln -s -f ../../hooks/pre-push .git/hooks/pre-push`

**Pre-push hook:**

This hook is run before the `git push` command:
- it runs the tests using `./vendor/bin/simple-phpunit`. Result is stored in tmp and the hook prevent pushing if a test fails.
- it runs PHPCS, checking standards defined in .phpcs.xml. Result is stored in tmp and the hook prevent pushing if a test fails or a warning occurs.

Note : you can run `git push --no-verify` to ignore the hook but only do so when tests are broken because of an external cause.

**Post-merge hook:**

This hook is run after the `git pull` command:
- it checks the current branch and if it's a development one, it propose to update the local database by running migrations.

### b- PHPCS

[PHPCS documentation](https://github.com/squizlabs/PHP_CodeSniffer/wiki)

Currently, PHPCS reads files under `src` and checks:
- if there is documentation
- the indentation is Allman style
- the indentation is 4 spaces
- if there isn't any commented code left by error
- the cyclomatic complexity is less than 4
- the operator are surrounded by spaces

You can manually run PHPCS with `vendor/bin/phpcs`.
Use the `--report=[type]` option to change its report type, e.G.:
- `--report=source` shows ordinary errors
- `--report=summary` counts errors by file
- `--report=info` gives stats

# III- Code conventions

We code in English. The only French data we accept is the one put in fixtures.

## Naming conventions

- **function names**: name starts lowercase, each new word is capitalized (camel case). Note: we prefer long and clear names than short imprecise ones (e.g. `isCurrentlyDonatingLotsOfMoney()` is preferred over `isRich()` or `bRich()`)
- **filenames**:
  - **PHP files**: name starts with a cap, each new word starts is capitalized
  - **twig files**: name is fully lowercased

## Indent

We use the Allman style:

```php
function()
{
}
```

## Comments

They start with a capital letter.

## Misc

- **routes**: they are configured by annotations
- **ORM annotations**: we use comments but we may switch to new PHP annotations

# IV- Writing tests

A [deprecated page in French](https://github.com/LUCILE-DECROZANT-TRIQUENAUX-EIRL/structura/wiki/%5Bdeprecated%5D-Contribution-:-%C3%89crire-et-faire-passer-des-tests) is available for now, we will try to update it as soon as possible (Symfony crawler has been updated since the last time we wrote documentation, we need to learn it before giving instruction about testing).

# V- Other points we want to talk about
## 1- Libraries

We use the following libraries:

**Backend:** 

- Symfony
- PHPunit
- Mink
- Google Chrome or Chromium
- Symfony PHPUnit-Bridge
- Doctrine Migrations
- Doctrine Test Bundle
- DOMPdf
 

**Frontend**

- Bootstrap 4
- jQuery
- DataTables
- Select2

## 2- Structura roles' system

Structura uses a custom roles architecture. Please follow its rules when working to avoid leaking sensible data to simple users.

| ID | Rôle                                    |&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Description  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;                                                                                                                                                                                                                                                                                    | Va avec | Ne va pas avec | Automatique |&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Autoriser &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;                                                |&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Révoquer &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;                                              | 
|:----:|:---------:|:---------------:|:-----------------------:|:---------------:|:---------------------:|:---------------------------------------:|:------------------------------------------------------------------------------:| 
| 1  | Administrateurice de la base de données | Peut consulter ou restaurer les données archivées non sensibles.                                                                                                                                                                                                                                 | 11  | /  | Non         | Donner l’accès à l’administration                          | Retirer l’accès à l’administration                        | 
| 2  | Administrateurice des données sensibles | Peut consulter ou restaurer les données sensibles archivées.                                                                                                                                                                                                                                     | 1,11    | /              | Non         | Donner l’accès aux données sensibles                       | Retirer l’accès aux données sensibles                     | 
| 3  | Gestionnaire                            | Permet d'afficher, éditer, supprimer les données non sensibles d'autres comptes, de créer des comptes utilisateurice, d'éditer les rôles d''autres comptes (mis à part les rôles sensibles) et de consulter, modifier et supprimer des informations dans l'annuaire des professionnels de santé. | 11      | /              | Non         | Donner l’accès à la gestion                                | Retirer l’accès à la gestion                              | 
| 4  | Gestionnaire des données sensibles      | Permet d'afficher, éditer, supprimer les données sensibles d'autres comptes et d'éditer les rôles liés aux données sensibles.                                                                                                                                                                    | 3, 11   | /              | Non         | Donner l’accès aux données sensibles                       | Retirer l’accès aux données sensibles                     | 
| 5  | Informateurice                          | Permet de créer, afficher, éditer et supprimer un événement ou une newsletter et d''envoyer les newsletters.                                                                                                                                                                                     | 11      | /              | Non         | Autoriser à rédiger et envoyer des newsletters             | Révoquer le droit à rédiger et envoyer des newsletters    | 
| 6  | Adhérent.e                              | Permet de recevoir la newsletter, les convocations à l'AG, les invitations aux événements, de consulter les documents des AG des années de cotisation, de voir les événements privés et de renouveler son adhésion.                                                                              | 10,11   | 7,9            | Oui         | /                                                          | /                                                         | 
| 7  | Ex-adhérent.e                           | Permet de recevoir une relance pour adhérer à l''association, renouveler son adhésion et consulter les documents des AG des années de cotisation.                                                                                                                                                | 11      | 6              | Oui         | /                                                          | /                                                         | 
| 8  | Mécène                                  | A fait au moins un don.                                                                                                                                                                                                                                                                          | 9,11    | /              | Oui         | /                                                          | /                                                         | 
| 9  | Sympathisant.e                          | Peut recevoir la newsletter et adhérer à l''association.                                                                                                                                                                                                                                         | 11      | 6              | Non         | Enregistrer en tant que sympathisant                       | Retirer de la liste des sympathisants                     | 
| 10 | Consultation de l'annuaire              | Donne l'accès à la consultation de l'annuaire des professionnels de santé.                                                                                                                                                                                                                       | 11      | /              | Non         | Autoriser l’accès à l’annuaire des professionnels de santé | Révoquer l’accès à l’annuaire des professionnels de santé | 
| 11 | Inscrit.e                               | Permet de voir les informations de son compte, de les éditer, de les archiver et de demander l'accès à l'annuaire des professionnels de santé.                                                                                                                                                   | /       | /              | Oui         | /                                                          | /                                                         | 

