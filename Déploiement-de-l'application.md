# Choix du serveur d'hébergement

[Présentation et justification du serveur choisi : configuration matérielle, prix, garanties fournies par le fournisseur, ...]
Nous avons décidé de déployer notre site en deux etapes:

1. ***FRONTEND***


Pour deployment de la partie frontend de notre application, nous avons choisi [Firebase](https://firebase.google.com/?gclid=Cj0KCQjwhLKUBhDiARIsAMaTLnHtcJwBdmmvUWGSM_Fnz6EOV8HGcq3udRw-Rco1MPlgt0ngHyWAKPcaAu53EALw_wcB&gclsrc=aw.ds) qui est un ensemble de services d'hébergement pour n'importe quel type d'application. Il propose d'héberger en NoSQL et en temps réel des bases de données, du contenu, de l'authentification sociale, et des notifications, ou encore des services, tel que par exemple un serveur de communication temps réel. 

Il nous fourni également un nom de domaine https://projetdev2022.firebaseapp.com/ , des certificats pour le https ce qui rajoute bien évidemment une couche de sécurité et un Dashboard permettant de consulter l'etat du site.

A noter que pour ce projet nous avons choisi la formule gratuite.


![](https://github.com/bricekouetcheu/Dev-Web-2022/blob/main/frontend_deploy.png)

2. ***BACKEND***


le déploiement de notre backend s'est fait sur [Heroku](https://www.heroku.com/home) qui est Heroku est une plateforme en tant que service basée sur le cloud (PaaS). Cette solution aide les développeurs et les entreprises à créer, fournir, faire évoluer et surveiller leurs applications de la meilleure façon possible. 

Dans un premier temps, nous avons déployer notre API et grâce son module HerokuPostgres, nous avons crée une base de données également hébergée dans le cloud qui communique avec cette dernière.

# Technique de déploiement

[Schéma + explication de la méthodologie de déploiement du code sur le serveur.  Quand le code est-il déployé/mis à jour?  Quelles sont les étapes?  Les outils utilisés?  Avez-vous mis de l'automatisation en place? ]