# Architecture 

Schéma représentant l'architecture de l'application Web :

![image](https://user-images.githubusercontent.com/63115818/158149122-a1eee50d-8ccd-42d5-9ad5-2f16174b3f17.png)

Ce schéma représente l'application et les différentes interactions entre le back end et le front end de notre projet.

L'utilisateur interagit avec l'UI (User Interface) c’est-à-dire l'ensemble des éléments graphiques et textuels qui permettent une interaction entre l'utilisateur et le site. Ensuite l'API permet au frontend et au backend de communiquer entre eux grâce à différentes requêtes.
Le backend contient un serveur qui gère les demandes entrantes (les actions et les clics de l'utilisateur sur le frontend) ainsi, lorsque l'utilisateur clique sur quelque chose sur le site Web, il prépare une requête et la renvoie au serveur. Le backend contient aussi une base de données qui se compose des différentes tables qui contiennent les informations qui sont utilisées pour remplir les différents composants frontend du site Web.

# Backend

## Technologie choisie : Node JS


## 1. Justification du choix 

## Symfony : 

puissant framework PHP, il offre une grande flexibilité.

* une grande communauté derrière, de la documentation forum etc..

* Facile pour les tests et débogage, grâce a un outil de Symfony qui apporte toutes les informations nécessaires, avec des détails précis.

* Bonne sécurité

* Symfony répond parfaitement pour la création d'un site, utilisation des webservices, API
à faire comparatif

##  Django : 

Django est un framework open-source pour les applications Web backend basé sur Python - l'un des meilleurs langages de développement Web. Ses principaux objectifs sont la simplicité, la flexibilité, la fiabilité et l'évolutivité. Django a son propre système de dénomination pour toutes les fonctions.

#### Avantages :

* Grosse communauté
* Permet le développement d'un site web orienté web très rapidement
* Prend en charge le modèle MVC
* Très bonne sécurité
* Administration de MySQL

#### Inconvénients:

* Un processus n'a pas la capacité de gérer plusieurs requêtes simultanément
* Pas de convention

## Node js 

NodeJS est un environnement d'exécution permettant d'utiliser le JavaScript côté serveur.
NodeJS a connu une croissance rapide au cours des dernières années. Cela est dû à la vaste liste de fonctionnalités qu’il offre :

- Facile: NodeJS est assez facile à prendre en main. C’est un choix incontournable pour les débutants en développement web. Grâce à de nombreux tutoriels et à une vaste communauté, il est très facile de se lancer.

- Évolutif: Il offre une grande évolutivité aux applications. Node.js, étant single-thread, est capable de gérer un grand nombre de connexions simultanées avec un débit élevé.

- Backend solide: Node.js est écrit en C et C++, ce qui le rend rapide et ajoute des fonctionnalités comme le support réseau.

- Multi-plateforme: La prise en charge multi-plateforme vous permet de créer des sites web SaaS (Software as a Service), des applications de bureau et même des applications mobiles, le tout en utilisant Node.js.

- Maintenable: Node.js est un choix facile pour les développeurs, car le frontend et le backend peuvent être gérés avec JavaScript comme un seul langage.

- Grace à son modèle non bloquant, il permet plusieurs requêtes en parallèles (asynchrone).

## Express js

Express.js est un framework basé sur Node js. il est utilisé pour créer des API (interface de programmation d'applications) et des applications mobiles. Il prend en charge les détails essentiels du backend tels que les sessions, le traitement des erreurs et le routage.


Il y a plusieurs raisons pour lesquelles Express.js est idéal pour le développement d'application

- Express.js est un logiciel libre et gratuit. Les utilisateurs ont la garantie que le cadre est régulièrement révisé et mis à jour.

- permet de mettre en place des middlewares pour répondre aux requêtes HTTP.7

- il definit une table de routage utilisée pour effectuer differentes actions en fonction de la méthode HTTP et de l'URL

- permet de restituer dynamiquement des pages HTML en fonction de la transmission d'arguments aux modèles.


##  Choix
Nous avons décidé d'utiliser NodeJS comme environnement de developpement et express JS comme Framework car il permet de gérer le frontend et le backend avec Javascript (fullStack).
De plus, NodeJs permet le traitement de nombreuses requêtes simultanée et les gères très efficacement grace à son modèle non bloquant, il permet plusieurs requêtes en parallèles.


## 2. Organisation du code

![image](https://user-images.githubusercontent.com/63115818/158071594-e638f89e-a2ea-4ea9-82e5-6b43c1bafd90.png)

## 3. Diagramme de classes UML

[Diagramme de classes] 
[Explication textuelle du diagramme de classes]

## 4. Fonctionnement

[Explication du fonctionnement du backend.  Par exemple : Explication du "voyage" d'une requête entre la réception de la requête sur une route donnée et l'envoi d'une réponse]

# API

[Explication des choix de conception de l'API : Principes de nommage, technologie utilisée, outils,...]

[Lien vers la liste des endpoints documentés](https://github.com/EphecLLN/Dev-Web-2022/wiki/Documentation-de-l'API)

# Base de données : Technologie choisie : Mongo DB

## 1. Justification du choix 

## Maria DB

MariaDB, un nouveau logiciel créé à partir du code source de MySQL est l’un des systèmes de gestion de bases de données relationnelles SQL (Structured Query Language) open-source les plus populaires, conçu par les développeurs originaux de MySQL. Il est conçu pour la rapidité, la fiabilité et la facilité d’utilisation.

Avantages | Désavantages
--------- | ------------
Mises à jour fréquentes          |Certaines fonctionnalités qui ne sont disponibles que dans l’édition MySQL Enterprise sont absentes de MariaDB.
MariaDB est rétrocompatible, ce qui signifie que sa dernière version est compatible avec les anciennes versions. | 

## MySql

Le système MySQL est très similaire à MariaDB, c'est à dire un système de base de données relationnel utilisant le langage SQL afin d'ajouter, modifier et supprimer des données. Il est distribué sous la licence GLP et sous une licence propriétaire.

Avantages | Désavantages
--------- | ------------
Base de données relationnelle | MySQL n’est pas adapté à la gestion des données de grande taille
MySQL offre une excellente compatibilité.|
Multi-plateforme ( Windows, Mac, Linux, etc ...) |

## MongoDB

MongoDB est un système de base de donnée orienté objet, dynamique, stable, scalable et sans SQL. Les objets sont stockés sous format JSON dans des documents séparés. Au lieu de stocker les données sous format de tables avec des valeurs, on utilise une hierarchie et un système d’objet JSON pour créer un système plus adaptatif.

Avantages | Désavantages
--------- | ------------
Peut gérer des systèmes de données complexes. | Ne fonctionne pas avec un système de tables
Un système de gestion en JSON |
Excellente performances |

##  Choix 
Etant donnée que dans notre application nous possédons plusieurs tables qui sont toutes liées entre elles, nous avons decidé de partir sur un sgbd relation qui ici sera PostgreSql car premièrement il possède une documentation plus fournie que tous les autres, ce qui est un reel avantage dans l'apprentissage de se dernier, deuxièmement Tout ce qui est lié aux requêtes est meilleur avec PostgreSQL car il dispose d’un planificateur de requêtes sophistiqué et d’un optimiseur de requêtes ;

Nous avons également choisi MongoDB car nous voulons apprendre cette base de données. Il s'agit d'une compétence très demandée, grâce à la tendance autour de la stack MEAN ou MERN. Aujourd'hui de nombreux projets en entreprise utilisent la stack Node JS et Mongo Db.

C'est également une solution pratique, MongoDB fonctionne en stockant nos données sous forme d'objets BSON, très similaire à l'objet JSON avec lesquels nous sommes très familiers.

## 2. Diagrammes

![image](https://user-images.githubusercontent.com/63115818/158071722-1fc58e69-1c77-4ae2-9350-2832bcc6c386.png)


# Frontend 

## Technologies choisies : React JS et Bootstrap

## 1. Justification du choix du framework JS

## React :

React est une bibliothèque JavaScript libre développée par Facebook depuis 2013. Le but principal de cette bibliothèque est de faciliter la création d'application web monopage, via la création de composants dépendant d'un état et générant une page HTML à chaque changement d'état.

#### Avantages:
La performance à la portée de l’utilisateur, de façon générale et notamment pour les pages ayant un grand contenu dynamique, React rend l’application plus réactive et plus rapide.
Dans la mesure où les composants sont écrits en JavaScript plutôt que sous la forme de gabarits, vous pouvez facilement utiliser des données complexes dans vos applications et garder l’état hors du DOM.
La page est rafraichie à chaque changement langage simple, (libre car n'imposant aucune bibliothèque spécifique pour la data)
une grosse communauté derrière en cas d'aide.

#### Inconvénients:
Très peu de documentation officielle,
malgré la légèreté de la syntaxe, React JS requiert une connaissance approfondie pour intégrer l’interface utilisateur au framework MVC.

### Comparatif:

#### Angular:
Angular offre un framework officiel de JavaScript et ne documentation très étoffée qui permet aux développeurs de trouver toutes les informations nécessaires rapidement mais il est impossible de changer de framework en cours de route : une application doit être développée en Angular du début à la fin on peut noter aussi des problèmes de migration d’une version à une autre.

#### VueJs:
Le principal avantage du Framework VueJs c’est qu’il est facile à utiliser, la performance est aussi l’un des avantages les plus importants de VueJs puisqu’il est plus performant qu’Angular et React mais pour les applications mobiles l’utilisation du Vue Native reste méconnue et ça lui nécessite encore beaucoup d’améliorations.

### Conclusion:
Nous avons choisi React Js car son implémentation dans des anciennes applications reste très simple et pour les applications mobiles performantes et professionnelles. De plus grâce a la notion de composents qu'intègre React Js, on peut écrire du code qui pourra être réutilisé plusieurs fois dans l'application ce qui peut être un réel avantage 

## 2. Justification du choix pour la mise en oeuvre du CSS (Framework?)

### Material-UI :

Material-UI est un projet open-source qui comprend des composants React qui implémentent la conception matérielle de Google.

#### Avantages:
Material UI permet de concevoir des applications qui s’ajustent parfaitement et automatiquement à n’importe quels devices.
Material UI est une bibliothèque de composants basée sur React. Ils peuvent s’utiliser indépendamment les uns des autres, et ils ne requièrent aucune autre librairie pour fonctionner. Ce qui la rend légère les applis qui sont basées sur lui se chargent rapidement et n’ont aucun souci de performance.


### Bootstrap:

Bootstrap est une bibliothèque orientée mobile, elle permet de proposer les contenus essentiels sur les petits supports, et une fois qu’on passe aux écrans larges de faire apparaître les contenus secondaires. Bootstrap dépend énormément de la bibliothèque Jquery et plusieurs de ces composants ne peuvent pas fonctionnés sans Jquery (popup, carousel,popover, etc).

#### Avantages:
Grande vitesse de développement: Bootstrap fournit des blocs de code entièrement préparés qui permettent d’être rapidement opérationnel. Par conséquent, pas besoin de commencer à coder à partir de zéro.
Bootstrap propose également des thèmes, des modèles et d’autres outils prêts à l’emploi qui peuvent être téléchargés et personnalisés selon ses spécifications, ce qui permet de créer un beau site Web aussi rapidement et efficacement que possible.
Bootstrap dispose aussi d’une pléthore d’outils sur son site officiel et est largement soutenu par la communauté des développeurs.

#### Désavantage: 
Etant donné que Bootstrap est un framework populaire beaucoup de sites sous Bootstrap se ressemblent.

### Conclusion:
Nous avons choisi Bootstrap car l’objectif est de créer un site Web simple mais professionnel et hautement responsive le plus rapidement possible.

## 3. Organisation du code

![image](https://user-images.githubusercontent.com/63115818/158071631-4049f955-5c33-45c8-b518-0359c32b8726.png)

## 4. Apparence

[Quelques screenshots pour montrer le résultat + discussion sur l'évolution depuis les premières maquettes]

## 5.  Fonctionnement

[Explication du fonctionnement du frontend depuis une action utilisateur (clic sur un bouton, envoi de formulaire, ...) jusqu'à l'affichage du résultat. Prendre comme illustration une action qui nécessite un échange avec le backend]