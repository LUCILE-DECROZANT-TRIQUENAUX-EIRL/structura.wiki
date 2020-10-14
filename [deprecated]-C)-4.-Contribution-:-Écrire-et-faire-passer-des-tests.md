# Tests 

Les tests sont réalisés via [PHPUnit](https://phpunit.readthedocs.io/fr/latest/index.html).

Les tests sont automatiquement effectués lors d'un push, voir la partie sur les [Git Hooks](https://github.com/LUCILE-DECROZANT-TRIQUENAUX-EIRL/huntington-avenir-bdd/wiki/C\)-1.-Contribution-:-D%C3%A9marrer#git-hooks), mais ils peuvent aussi être lancés manuellement.

## :play_or_pause_button: Lancer manuellement les tests

Une base de données vierge dédiée est automatiquement créée à chaque fois que les tests sont exécutés.

:bulb: Pensez à faire un composer install avant de lancer les tests pour être sûr.e d'avoir les libraries utilisées à jour.

### Lancer le serveur de test

Le serveur web doit être lancé dans l'environnement de test : 

`php bin/console server:run -e test`

### Lancer le navigateur utilisé pour les tests

Chrome ou Chromium doit être ouvert pour permettre l'exécution des tests fonctionnels. Utilisez au choix en fonction de celui que vous avez installé :

#### Mode actif (la fenêtre du navigateur va prendre le focus)
 
`google-chrome-stable --remote-debugging-address=0.0.0.0 --remote-debugging-port=9222` *(pour Chrome)*

`chromium-browser --remote-debugging-address=0.0.0.0 --remote-debugging-port=9222` *(pour Chromium)*

#### Mode headless (les tests se feront en tâche de fond)

`google-chrome-unstable --disable-gpu --headless --remote-debugging-address=0.0.0.0 --remote-debugging-port=9222` *(pour Chrome)*

`chromium-browser --disable-gpu --headless --remote-debugging-address=0.0.0.0 --remote-debugging-port=9222` *(pour Chromium)*

### Excécuter les tests

Dans le répertoire du projet : 

`./vendor/bin/simple-phpunit`

## :woman_technologist: Développer des jeux de test

:information_source: Nous nous réservons le droit de refuser les pull requests ne passant pas les tests.

:information_source: Nous nous réservons le droit de refuser les pull requests faisant baisser le code coverage. Pour cette raison, veillez à développer en parallèle des fonctionnalités que vous ajoutez des jeux de test conséquents.

### Tests unitaires

Les méthodes des modèles (Entity) doivent être testées au même titre que les méthodes des services.

### Tests fonctionnels

Chaque page créée doit être testée, ainsi que ses interactions avec les autres pages (liens entrants et sortants) et ce pour chaque rôle. Ce travail est fastidieux mais nous évitera beaucoup de problème au fil du développement. Merci de maintenir l'application en ajoutant les tests fonctionnels liés à vos développements ainsi qu'en maintenant les tests existants.

#### Tester une page n'utilisant pas de JavaScript

Pour les tests sur les pages qui fonctionnent sans interaction Javascript, la connexion à l'application par un utilisateur (nécessaire pour la tester) s'effectue de la façon suivante : 

```php
// Session creation
$client = static::createClient();
$container = static::$kernel->getContainer();
$session = $container->get('session');

// Get the user
$person = self::$kernel->getContainer()->get('doctrine')->getRepository('AppBundle:User')->findOneByUsername('username');
// Create the token used to connect the user
$token = new UsernamePasswordToken($person, null, 'main', $person->getRoles());

// Set the session
$session->set('_security_main', serialize($token));
$session->save();

// Set the cookie
$client->getCookieJar()->set(new Cookie($session->getName(), $session->getId()));
$crawler = $client->request('GET', '/url');
```

Plusse d'information ici :

https://github.com/dmaicher/doctrine-test-bundle#debugging
https://github.com/dmaicher/doctrine-test-bundle/blob/master/tests/Functional/FunctionalTest.php

#### Tester une page utilisant du JavaScript

Pour exécuter le JavaScript, il est nécessaire de faire appel à un navigateur capable de l'exécuter. Le navigateur utilisé par défaut dans les tests fonctionnels Symfony ne le permettant pas, nous avons choisi d'utiliser dans le cadre de ce projet [Mink couplé à ChromeDriver](http://mink.behat.org/en/latest/drivers/chrome.html). Chrome offre plus de fonctionnalités que les autres drivers, et Mink permet de coupler ce driver avec PHPUnit.

Pour tester une page de l'application, il faut être connecté.
La connexion avec Mink s'effectue de la façon suivante : 
```php
$mink = new Mink(array(
            'browser' => new Session(new ChromeDriver('http://localhost:9222', null, 'http://www.google.com'))
        ));
$mink->setDefaultSessionName('browser');
$mink->getSession()->visit('http://127.0.0.1:8000/');

// !! Keep the same double fillField, otherwise it can lead to errors
// The browser prefills the form fields and it's the only way to erase them
$mink->getSession()->getPage()->fillField("_username", "username");
$mink->getSession()->getPage()->fillField("_username", "username");
$mink->getSession()->getPage()->fillField("_password", "password");
$mink->getSession()->getPage()->fillField("_password", "password");
```