# Analyse de la sécurité

## Biens à protéger

### Les éléments importants qu'il faut absolument sécuriser sont : 

#### l'authentification

L’authentification consiste à savoir lier, grâce à une caractéristique discriminante, une identité à une entité donnée d’un système, Elle s’applique à l’utilisateur.

- Comment s’assure-t-on que notre utilisateur est bien la personne qu’il prétend être ?
- Comment lutter contre l’espionnage, la capture et la réutilisation des mots de passe dans une autre partie du système ou sur autre application par exemple ?

#### le contrôle d'accès
####  l'intégrité des données
####  la confidentialité des données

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


## Suivi de la sécurisation

[Au quotidien, comment s'assurer que l'application n'est pas compromise?  Où trouver des informations (logs, monitoring, ...) Qui s'occuperait potentiellement de la surveillance et de la maintenance? ]

# Validation de la sécurité

[Avez-vous utilisé des outils de vérification de la sécurité de votre application?  Ou avez-vous demandé ou effectué un "pentest" de votre application, par ex. avec un autre groupe? ] 

# Cadre légal

## Contraintes légales

[Présentation des contraintes légales s'appliquant à votre application]

## Mise en oeuvre de ces contraintes

[Explication de ce qui a été mis en place pour respecter le cadre légal dans le cadre de ce projet]

# Bilan

[D'après vous, est-ce que la sécurisation mise en place est suffisante? Pourquoi?]
