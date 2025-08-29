#Actions dans l'environement

## Préparation environement

Pour aller plus vite, on va utilisez un outil de génération d’applications pour créer rapidement un squelette de l’application. POur cela, dans le terminal de vôtre projet webstorm, utilisez la commande suivante:

-npx express-generator

Puis accepter en écrivant "y" à chaque demande. Sinon, vous pouvez aussi l'installer manuellement et le lancer avec les commandes suivantes

-npm install -g express-generator

-express

Maintenent tout un environement de base aura du apparaitre. Voici tout le nouveau environement qui aurait dû apparaitre:

.

├── app.js

├── bin

│   └── www

├── package.json

├── public

│   ├── images

│   ├── javascripts

│   └── stylesheets

│   │└── style.css

├── routes

│   ├── index.js

│   └── users.js

└── views

    ├── error.pug

    ├── index.pug

    └── layout.pug


## Changement de la structure de base

Dans l'environement donné par défaut de cette façon, on peut changer la structure donnée par defaut pour pouvoir travailler plus facilement dans se qui nous concerne. Changez donc l'infrastructure à celle-ci:

.

├── app.js

├── package.json

├── routes

│   ├── pizzaRoutes.js

├── models

│   ├── pizzaModel.js

├── middlewares

│   ├── authMiddleware.js

├── controllers

│   ├── pizzaController.js

Voici les changements à faire selon les fichiers donnés de base en tenant en compte aussi le sujet de nôtre projet.