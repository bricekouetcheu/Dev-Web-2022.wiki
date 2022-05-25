# Choix du serveur d'hébergement
Nous avons décidé de déployer notre site en deux etapes:

1. ***FRONTEND***


Pour deployment de la partie frontend de notre application, nous avons choisi [Firebase](https://firebase.google.com/?gclid=Cj0KCQjwhLKUBhDiARIsAMaTLnHtcJwBdmmvUWGSM_Fnz6EOV8HGcq3udRw-Rco1MPlgt0ngHyWAKPcaAu53EALw_wcB&gclsrc=aw.ds) qui est un ensemble de services d'hébergement pour n'importe quel type d'application. Il propose d'héberger en NoSQL et en temps réel des bases de données, du contenu, de l'authentification sociale, et des notifications, ou encore des services, tel que par exemple un serveur de communication temps réel. 

Il nous fourni également un nom de domaine https://projetdev2022.firebaseapp.com/ , des certificats pour le https ce qui rajoute bien évidemment une couche de sécurité et un Dashboard permettant de consulter l'etat du site.

A noter que pour ce projet nous avons choisi la formule gratuite.


![](https://github.com/bricekouetcheu/Dev-Web-2022/blob/main/frontend_deploy.png)

2. ***BACKEND***


le déploiement de notre backend s'est fait sur [Heroku](https://www.heroku.com/home) qui est Heroku est une plateforme en tant que service basée sur le cloud (PaaS). Cette solution aide les développeurs et les entreprises à créer, fournir, faire évoluer et surveiller leurs applications de la meilleure façon possible. 

Dans un premier temps, nous avons déployer notre API et grâce son module HerokuPostgres, nous avons crée une base de données également hébergée dans le cloud qui communique avec cette dernière. 
comme on peut le lire [ici](https://www.heroku.com/policy/security), Heroku garantie a notre application une réelle couche de sécurité, de plus Chaque base de données nécessite un nom d'utilisateur et un mot de passe uniques qui ne sont valides que pour cette base de données spécifique et qui sont uniques à une seule application. Les clients disposant de plusieurs applications et bases de données se voient attribuer des bases de données et des comptes distincts par application pour atténuer le risque d'accès non autorisé entre les applications. Les connexions des clients aux bases de données postgres nécessitent un cryptage SSL pour garantir un niveau élevé de sécurité et de confidentialité 

![](https://github.com/bricekouetcheu/Dev-Web-2022/blob/main/backend_deploy.png)

# Technique de déploiement


![](https://github.com/bricekouetcheu/Dev-Web-2022/blob/main/Architechture%20deploiment.png)

## METHODOLOGIES DE DEPLOIEMENT

1. FRONTEND

* Dans le repertoire frontend de notre application, on installera les outils Firebase
```
npm install firebase-tools -g

```
* Connexion au compte firebase via le terminal
```
npm install firebase-tools -g

```
* Initialisation de firebase dans l'application react
```
firebase init

```
cette commande génèrera une question a laquelle il faudra choisir ***Hébergement : configurez et déployez les sites d'hébergement Firebase*** . Ensuite on choisira un projet existant (crée au préalables le site web firebase).

Vous devrez maintenant spécifier le dossier dans lequel Firebase recherchera les actifs à déployer. Par défaut, Create React App générera un dossier ***build*** qui contiendra les actifs de production.

La dernière option est de savoir si Firebase doit écraser ou non votre fichier build/index.html. Si vous n'avez pas encore créé de build pour votre application, vous ne verrez pas cette option. Cependant, vous voudrez entrer N(Non) pour cette option.

Une fois l'initialisation terminée, vous devriez voir 2 nouveaux fichiers ***.firebaserc***, ***firebase.json***. Ces fichiers sont générés automatiquement et vous souhaiterez les enregistrer et les valider dans votre référentiel git, car ils hébergent votre configuration d'hébergement firebase. Vous pouvez ignorer le ***.firebaserépertoire*** pour l'instant.

* Deploiement de l'application 
´´´
firebase deploy

´´´
Firebase génèrera un nom de domaine qui ressemblerait a ca : https://NOM_DU_PROJET.firebaseapp.com/



2. BACKEND
* on crée un compte heroku, ensuite on crée un projet

* télécharger et installer [The heroku CLI](https://devcenter.heroku.com/articles/heroku-cli) 
 
* Connexion a son compte via heroku CLI
```
heroku login

```

* Utilisation de  Git pour cloner le code source du projet crée au préalable sur votre machine locale.
```
$ heroku git:clone -a Nom_du_projet
$ cd Nom_du_projet

```
*déploiement des changements
```
$ git add .
$ git commit -am "make it better"
$ git push heroku master

```
A noter que l'idée a la base était d'automatiser le déploiement via des commits sur le repo GitHub mais suite a une attaque subie par heroku il y'a quelques jours, cette fonctionnalité n'est pour le moment pas disponible. vous pouvez trouver plus d'informations a ce sujet [ici](https://status.heroku.com/incidents/2413)




