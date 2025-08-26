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

│            └── style.css

├── routes

│   ├── index.js

│   └── users.js

└── views

    ├── error.pug

    ├── index.pug

    └── layout.pug


