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


## Changement du app.js de base

Dans l'environement donné par défaut de cette façon, on peut simplifier le fichier app.js pour pouvoir travailler plus facilement dans se qui nous concerne. Remplacez donc tout le code de ce fichiers par le code suivant:

const express = require('express')

const app = express()

app.get('/', (req, res) => {

    res.send('Hello World!')

})

module.exports = app;

Vous pouvez le tester en lançant le programme avec la commande "npm run start" dans le terminal puis dans vôtre environement de test tel que postman dans ce cas, utiliser la commande GET avec le lien suivant:

http://localhost:3000/

Si tout est correcte, vous receverez un "Hello "World!"