You want to contribute to this project? You are welcome! There is a lot of ways you can contribute to Structura, for example:
- suggesting new features,
- reporting bugs,
- providing us mockups for existing or waiting to be created pages,
- talking about Structura with others,
- hunting bugs and vulnerabilities,
- coding new functionalities,
- reworking existing features to improve performances,
- implementing new mockups,
- providing us a way to package the app for an easier installation (we are not sys admins and we would be glad to have some help on this particular point).

You can discuss with us under the [GitHub Discussions tab](https://github.com/LUCILE-DECROZANT-TRIQUENAUX-EIRL/structura/discussions) or open issues under the [GitHub Issues tab](https://github.com/LUCILE-DECROZANT-TRIQUENAUX-EIRL/structura/issues). We have mainly documented how to contribute by developing but if you have any questions about other ways to contribute, ask us so we will improve this documentation.

Please keep in mind that you have to respect our [Code of conduct](https://github.com/LUCILE-DECROZANT-TRIQUENAUX-EIRL/huntington-avenir-bdd/blob/master/CODE_OF_CONDUCT.md) when contributing (whether it's developing or discussing with us).

# Table of content

## A- Development
### I- Workflow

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

### II- Installing your local environment

#### 1- Prerequisite

- PHP (at least 8.1)
  - Extension xml
  - Extension curl
- Composer
- MySQL or MariaDB (with an existing user)
- Git
- [Symfony client](https://symfony.com/download)

#### 2- Locally run your project

To get the database structure and some data, please follow those steps:

- go to the project root, then execute those commands

- `composer install` (if asked and you don't know it, default MySQL / MariaDB port is 3306): it installs backend libraries and setup the project

- `bin/console doctrine:database:create`: it creates the database schema

- `bin/console doctrine:migration:migrate`: it run all database updates 

- `bin/console doctrine:fixtures:load --append`: it generates dummy data

- `./server_start_aaasso.sh --env=dev`: it starts the local server

:bulb: Toutes les options du démarrage du serveur sont accessibles via `./server_start_aaasso.sh --help`

:bulb: All of the server starting script options are available by doing `./server_start_aaasso.sh --help`

Pour utiliser l'application, se connecter avec le compte `admin` avec le mot de passe `a` (tous les comptes affichés dans la liste ont le même mot de passe).

Si le paquet `phpunit` n'est pas installé à l'échelle du système, les tests doivent être lancés avec `./vendor/bin/simple-phpunit`


#### 3- Git branches
#### 4- Utils
##### a- Git hooks
##### b- PHPCS
### III- Code conventions
### IV- Writing tests
### V- Other points we want to talk about
#### 1- Libraries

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

#### 2- Structura roles' system
