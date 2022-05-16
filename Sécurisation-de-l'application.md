# Analyse de la sécurité


## Les éléments importants qu'il faut absolument sécuriser sont : 

### l'authentification

L’authentification consiste à savoir lier, grâce à une caractéristique discriminante, une identité à une entité donnée d’un système, Elle s’applique à l’utilisateur.
- Comment s’assure-t-on que notre utilisateur est bien la personne qu’il prétend être ?
- Comment lutter contre l’espionnage, la capture et la réutilisation des mots de passe dans une autre partie du système ou sur autre application par exemple ?

### le contrôle d'accès

Une fois authentifié, l’utilisateur souhaite accéder à des fonctionnalités offertes par l’application. Au préalable, il faut contrôler s’il a le droit d’y accéder.
Par exemple avoir la capacité de lier une ressource (une base de données par exemple) avec des droits d’accès à cette ressource.


###  l'intégrité des données

Elle fait référence à la fiabilité et à la crédibilité des données de notre application.
Il s’agit ici de prévenir l’altération volontaire ou accidentelle d’une donnée ou des services d’un système.

###  la confidentialité des données

La confidentialité des données est la protection des communications ou des données stockées contre l'interception et la lecture par des personnes non autorisées.
La confidentialité des données doit être assurée lors d’échange de données sensibles (mot de passe, données bancaires ou médicales.) 

## Risques

Les plus grands risques possible sont : 

- les injections
- authentification interrompue et gestion des sessions
- mauvaise configuration de la sécurité
- script inter-sites

## Contre-mesures

- Nous avons mit en place un système de hashage pour les mots de passes, elles sont cryptés et enregistré dans notre base de données.
- Aucun mot-de-passe ne figure dans notre code tels que la base de données ou ceux des utilisateurs.
- Pour tout les champs texte les charactères spéciaux permettant de faire des injections ne sont pas accessible tels que : "<>/\"'&?:;[]{}"
- authentification par identifiant et mot de passe, authentification par certificat, authentification par carte
- Nous avons attribué à l’utilisateur un rôle (utilisateur, éditeur, administrateur) qui va lui octroyer des privilèges sur des ressources manipulées par l’application.

## Suivi de la sécurisation

[Au quotidien, comment s'assurer que l'application n'est pas compromise?  Où trouver des informations (logs, monitoring, ...) Qui s'occuperait potentiellement de la surveillance et de la maintenance? ]
l'idée ici est de mettre en  place des scripts qui de façon régulière feront des requetés sur la base de données et nous devrons comparer les données obtenues a chaque iteration.


# Validation de la sécurité

[Avez-vous utilisé des outils de vérification de la sécurité de votre application?  Ou avez-vous demandé ou effectué un "pentest" de votre application, par ex. avec un autre groupe? ] 

# Cadre légal

## Contraintes légales

[Présentation des contraintes légales s'appliquant à votre application]
Dans notre projet les seules données sensibles que nous recueillons sont les adresses email des différents utilisateurs. Il est donc de notre responsabilité de les garder confidentielles

## Mise en œuvre de ces contraintes

[Explication de ce qui a été mis en place pour respecter le cadre légal dans le cadre de ce projet]

# Bilan

[D'après vous, est-ce que la sécurisation mise en place est suffisante? Pourquoi?]

