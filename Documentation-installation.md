# Configuration de l'environnements de travail I-321
Commençons par créer un répositoire de github. Entrez dans vôtre compte github et crée un nouveau répositoire avec le debut du nom "I321" (vous pouvez le completer comme vous voulez. Vous pourez utiliser ce répositoire directement pour tester le bon fonctionement du nouveau environement.


## Installation git
Entrez dans la page de Git https://git-scm.com/downloads puis regardez dans la section de téléchargements l'option pour windows. Vérifiez bien que la version qui vous proposent est bien la version 2.51.0 au minimum. Si c'est le cas, cliquez sur l'option Git for Windows/x64 Setup. En executant le .exe, vous pouvez laisser tout par défaut dans l'installation. Une fois installé, lancez-le pour voir si il marche.
<img width="649" height="366" alt="Capture d'écran 2025-08-19 094712" src="https://github.com/user-attachments/assets/add0a96d-8b53-47f5-8527-ca27ca0da0e6" />

Voici un exemple de la fenêtre que vous devriez obtenir à la fin


## Installation WebStorm
Allez dans la page de Jetbrains https://www.jetbrains.com/fr-fr/webstorm/ puis cliquer sur le bouton Télécharger. Dans ce cas, faire cela nous donne déjà une bonne version de l'environement. Au moment de lancer le .exe téléchargé, vous pouvez selectioner le bouton du racourci pour le bureau de l'ordinateur mais appart ça vous pouvez laissé par defaut l'installation de base. 
Une fois dans WebStorm, choisissez l'option Activate License et cliquez sur l'option en bleu "Register" pour vous connecter avec votre compte. Une fois connecté, retourné dans WebStorm et appuyé sur "Activer". Vous povez importer des choses des autres environements mais vous pouvez sauter cette partie.

<img width="776" height="394" alt="Capture d'écran 2025-08-19 100612" src="https://github.com/user-attachments/assets/48abcf90-2f6a-4738-9611-fb45b42c1ab4" />

Normalement maintenent vous devriez avoir la page de vienvenue dans Webstorm. Pour voir si tout est en orde, clonez le répositoire github et testez si tout fonctionne correctement.

## Installation Node.js
Allez dans la page de NodeJs https://nodejs.org et dans le menu en haut, tapez l'option download.
<img width="697" height="109" alt="Capture d'écran 2025-08-19 102049" src="https://github.com/user-attachments/assets/3a368a2d-719f-4c2b-9c6d-8337b1c7ab06" />

En bas de la page, vous devriez avoir l'option pour l'installer directement dans windows comme ceci. Une fois dans l'instalation, acceptez les termes d'usages et acceptez le bouton qui permet d'installer les outils necesaires pour des modules npm.


## Installation NPM
Normallement npm s'installe automatiquement avec node mais c'est possible que la version de soit pas la bonne. Entrez dans l'invite de commande et depuis vôtre répertoire de travail, vérifiez la version de chauque outil installé avec la commande -v. Si npm est dans une mauvaise version, vous pouvez la mettre à jour grâce à la commande "npm install -g npm@latest".
<img width="549" height="180" alt="Capture d'écran 2025-08-19 103811" src="https://github.com/user-attachments/assets/43e58933-2123-491a-8854-b45fc2e8d524" />

Voici le resultat que vous devriez avoir.


## Préparation de l'environement

Une fois que tout est bien installé avec la bonne version, on va mettre tout en place. Entrez dans vôtre projet github depuis webstorm et allez dans les settings. Dans la section Languages & Frameworks, allez dans la section Node.js et dans la première option (celle de Node interpreter) selectionez le node.exe que vous avez intallé juste avant en le trouvant dans son emplecement dans l'ordinateur grâce au bouton Add -> Add Local. Verifiez que la version de Node et de npm sont bien les bonnes et appliquez les changements.
<img width="738" height="160" alt="Capture d'écran 2025-08-19 105020" src="https://github.com/user-attachments/assets/857a42a9-bbc8-4437-b021-b9d5b55e1baf" />

Voici comment cela devrait être installé. Si besoin, redemarez WebStorm pour être sure que tout marche correctement.


## Installation express

Maintenent que NodeJs est bien installé, faisons de même pour express, ce qui nous permettra de nous aider avec les API plus tart. Vous devez juste suivre ces étapes dans le terminal de vôtre projet:

-npm init

Cela créera un fichier package.json qui vous demandera de verifier ses paramètres par defaut. Vous vouvez laisser tout par defaut en appuyant sur Enter sauf le premier paramètre qui est le nom (ajouter un nom au fichier). Une fois le fichier crée, tapez ces dernières lignes de commandes pour finir avec son installation:

-npm install express

-npm install

Une fois tout installé, créez un gitignore au niveau du node_modules et écrivez à l'interieur de ce fichier "/node_modules. Avec cela tout devrait être bon. Testez de mettre tout dans vôtre répertoire dans github pour verifier.


## Préparation environement

Pour aller plus vite, on va utilisez un outil de génération d’applications pour créer rapidement un squelette de l’application. POur cela, dans le terminal de vôtre projet webstorm, utilisez la commande suivante:

-npx express-generator

Puis accepter en écrivant "y" à chaque demande. Sinon, vous pouvez aussi l'installer manuellement et le lancer avec les commandes suivantes

-npm install -g express-generator

-express

Maintenent tout un environement de base aura du apparaitre.
