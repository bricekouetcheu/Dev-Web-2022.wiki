# Architecture 

Schéma représentant l'architecture de l'application Web :

![image](https://user-images.githubusercontent.com/63115818/155528215-8305128b-3e96-4371-bfb5-67247774b961.png)

[Explication textuelle du schéma]

# Backend

**[Technologie choisie]**

Mongo db = https://leblogducodeur.fr/pourquoi-utiliser-mongodb/#:~:text=Le%20gros%20avantage%20de%20MongoDB,qui%20g%C3%A8rent%20beaucoup%20de%20donn%C3%A9es.

1. Justification du choix 

# Symfony : 

puissant framework PHP, il offre une grande flexibilité.

* une grande communauté derrière, de la documentation forum etc..

* Facile pour les tests et débogage, grâce a un outil de Symfony qui apporte toutes les informations nécessaires, avec des détails précis.

* Bonne sécurité

* Symfony répond parfaitement pour la création d'un site, utilisation des webservices, API
à faire comparatif

# Django : 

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

# Node js 

NodeJS est un environnement d'exécution permettant d'utiliser le JavaScript côté serveur.
NodeJS a connu une croissance rapide au cours des dernières années. Cela est dû à la vaste liste de fonctionnalités qu’il offre :

- Facile: NodeJS est assez facile à prendre en main. C’est un choix incontournable pour les débutants en développement web. Grâce à de nombreux tutoriels et à une vaste communauté, il est très facile de se lancer.

- Évolutif: Il offre une grande évolutivité aux applications. Node.js, étant single-thread, est capable de gérer un grand nombre de connexions simultanées avec un débit élevé.

- Backend solide: Node.js est écrit en C et C++, ce qui le rend rapide et ajoute des fonctionnalités comme le support réseau.

- Multi-plateforme: La prise en charge multi-plateforme vous permet de créer des sites web SaaS ( Le Software as a Service ), des applications de bureau et même des applications mobiles, le tout en utilisant Node.js.

- Maintenable: Node.js est un choix facile pour les développeurs, car le frontend et le backend peuvent être gérés avec JavaScript comme un seul langage.

[Cette justification (et toutes celles qui suivent) doit être argumentée avec indication des sources utilisées (par ex. lien vers la biblio spécifiant le n° de la ressource). Elle doit mentionner les technologies concurrentes et indiquer en quoi celle choisie se démarque des autres.  Le choix effectué ne doit pas être trivial.  

Exemples de ce qu'il ne faut pas faire : 
"Nous avons choisi Django" 
- "parce que nous avons fait du Python en Q1 "
- "parce que nous avions envie d'apprendre cette technologique "
- "parce que c'est une technologie très utilisée sur Internet ]

2. Organisation du code

[Présentation La structure/hiérarchie des fichiers et dossiers du code source du backend]

3. Diagramme de classes UML

[Diagramme de classes] 
[Explication textuelle du diagramme de classes]

4. Fonctionnement

[Explication du fonctionnement du backend.  Par exemple : Explication du "voyage" d'une requête entre la réception de la requête sur une route donnée et l'envoi d'une réponse]

# API

[Explication des choix de conception de l'API : Principes de nommage, technologie utilisée, outils,...]

[Lien vers la liste des endpoints documentés](https://github.com/EphecLLN/Dev-Web-2022/wiki/Documentation-de-l'API)

# Base de données : [Technologie choisie]

1. Justification du choix 

2. Diagrammes

[Schémas EA / Relationnel de la DB]
[Texte expliquant les diagrammes et justifiant les choix de conception]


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
Nous avons choisi React car son implémentation dans des anciennes applications reste très simple et pour les applications mobiles performantes et professionnelles le React Native reste meilleur par rapport à Angular et VueJs.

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

[Présentation de la structure/hiérarchie des fichiers et dossiers du code source du frontend]

## 4. Apparence

[Quelques screenshots pour montrer le résultat + discussion sur l'évolution depuis les premières maquettes]

## 5.  Fonctionnement

[Explication du fonctionnement du frontend depuis une action utilisateur (clic sur un bouton, envoi de formulaire, ...) jusqu'à l'affichage du résultat. Prendre comme illustration une action qui nécessite un échange avec le backend]