#Instalation

node -v
npm -v
npx create-react-app "nom du projet"
cd "nom du projet"
code .
npm i -s react-dom react-router-dom node-sass@4.14.1

# Qualité du code
Dans notre application, nous avons decidé par convention de nommer toutes les fonctions en anglais et les noms de variables en anglais. Nous avons également utilisé ES Lint qui analyse statiquement votre code pour trouver rapidement les problèmes. il est intégré à la plupart des éditeurs de texte et vous pouvez exécuter ES Lint dans le cadre de votre pipeline d'intégration continue.

# Bilan global de la réalisation
Dans l'ensemble nous n'avons pas vraiment atteint les objectifs définies au début du projet en termes de fonctionnalités néanmoins les fonctionnalités réalisées jusqu'ici apportent déjà une réelle plus-value au produit 

## Historique des fonctionnalités
### Description des fonctionnalités réalisées
* MVP : notre site ayant pour principal objectif la mise en commun des passionnés de lecture, la première fonctionnalité réalisée était donc ***la recherche d'un livre***
* Sprint 1 : Il est important pour nous de garder des traces des différents utilisateurs du site; nous avons donc mis en place l'inscription qui se fait via un formulaire que l'utilisateur devra remplir.
* sprint 2  : Afin de profiter des fonctionnalités du site, nous avons mis en place la session utilisateur également via un petit formulaire dans lequel un utilisateur déjà inscrit devra envoyer ses identifiants qui ici seront son adresse email et son mot de passe
* sprint 3 : lors de ce sprint, nous avons développé la fonctionnalité ***ajout d'un commentaire*** qui est la principale fonctionnalité de notre site



## Historique de conception

Lors de la prise de contact avec le client, l'une des demandes qu'il avait émise était l'utilisation des ressources sur site [librel](https://www.librel.be/) pour la recherche des livres, malheureusement ils ne disposaient pas d'une API publique donc sous les conseils du coach, nous avons decidé de travailler avec [l'API BOOKS](https://developers.google.com/books/docs/v1/using) de google.


De plus, nous avons du changé de technologies pour notre base de données. En effet, pendant la phase d'analyse nous avions decidé de partie sur une base de données non relationnelle en l'occurrence mongodb sauf qu'apres la phase d'analyse, nous nous sommes rendu compte que nous avions un schema dans lequel les tables avaient beaucoup trop de relation entre elles; la suggestion de notre coach etait donc de partir sur un truc plus classique c'est à dire une base de données relationnelles; nous avons donc choisi postgres sql

## Bugs résiduels / dette technique

[Description des éventuels "éléments défectueux" identifiés, à corriger dans des versions ultérieures. Pointez éventuellement vers les "issues" de votre repo si ces dernières sont claires et bien organisées.]
L'un des bugs rencontré dans notre application est le format de l'heure . En effet l'idée est d'afficher l'heure exacte à laquelle un avis a été posté. malheureusement la base de données renvoie l'heure au format TIMEZONE. Bien évidemment cela devrait être corrigé dans une version ultérieure du site

# Bilan des implémentations individuelles d'US

## Bilan [brice ronald kouetcheu]

[Lien vers la user story implementée](https://github.com/bricekouetcheu/Dev-Web-2022/issues/7) 


* Bilan de la réalisation

Afin de récupérer les informations de l'auteur du commentaire de façon dynamique, j'ai du mettre en place une session utilisateur dans un premier temps grâce au local storage et au systeme de token, Ensuite coté backend j'ai protégé la route permettant d'ajouter un commentaire, Ainsi, un utilisateur non authentifié ou ayant token erroné ne peut ajouter de commentaire.

* Difficultés rencontrées

la principale difficulté rencontrée fut celle de la gestion des sessions utilisateur coté REACT JS. j'ai également eu des soucis dans la mise a jour instantanée du nombre d'avis a la suite d'un nouvel ajout

## Bilan [nom étud. 2]

... 
