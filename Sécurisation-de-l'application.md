# Identification des risques

## Biens à protéger

1. la base de données:
elle contient toutes les ressources permettant le bon fonctionnement de notre site. il est donc indispensable de mettre en place une veritable politique de sécurité sur cette dernière.

2. le backend qui grâce à l'API communique avec la base de données afin de gérer les requêtes du client

3. le frontend qui est la porte d'entrée de notre site. 

parmi les types d'attaques auxquelles s'exposent un serveur web, nous pouvons citer:
* les attaques par **credential stuffing**: Ils utilisent les identifiants de connexion pour accéder aux comptes d'utilisateurs. Lorsque la tentative réussit, les assaillants peuvent mettre la main sur toutes sortes de données sensibles : coordonnées bancaires, adresses personnelles, numéros de téléphone, etc. Les données récupérées peuvent ensuite être utilisées pour commettre d'autres cybercrimes ou vendues sur le dark web.[[5]](https://www.globalsign.com/fr/blog/les-plus-grandes-menaces-pour-la-securite-web-surveiller-en-2021)

**l'injection SQL**: C'est un type d'attaques sur une application web qui permet à un attaquant d'insérer des instructions SQL malveillantes pouvant potentiellement accéder a des données sensibles dans la base de données ou tout simplement supprimer les données déjà présentes.

**les attaques DDoS**: ce type d'attaques consiste à rendre indisponible un serveur web en le surchargeant, soit par un grand nombre de sessions, ou de requêtes sur ce dernier. les attaquants mettent en place des botnets qui sont de vastes réseaux d'ordinateurs dit "zombie" et chaque zombie est programmé pour envoyer un grand nombre de requêtes au serveur.

**les attaques XSS** consiste à insérer du code malveillant dans des sites web en apparence fiable. Une attaque XSS se produit quand des cybercriminels injectent un script malveillant dans le contenu du site Web ciblé, qui est ensuite inclus dans le contenu dynamique reçu par le navigateur de la victime. Il est impossible pour le navigateur de différencier les balises valides de celles du hacker et il se contente donc de les exécuter.[[6]](https://www.kaspersky.fr/resource-center/definitions/what-is-a-cross-site-scripting-attack)

# contre-mesures possibles
1. injection SQL
il s'existe plusieurs façon de prévenir ce type d'attaques:
* notamment la mise en place d'un pare feu d'application web
* la création de plusieurs comptes utilisateur pour la base de données afin que seuls les individus spécifiques et de confiance puissent accéder a la base de données.
*l'utilisation des procédures stockées a la place du sql dynamique
* l'utilisation des Framework ORM (object relational mapping)

2. credential stuffing
la principale défense à ce type d'attaque reste l'authentification multi facteur

3. DDoS
* Tout d'abord il est tres important de planifier les attaques DDoS à l'avance. Cela permet de réagir rapidement avant qu'elles commencent réellement a nuire au site web. Un plan de cybersécurité approprié comprend une liste de collègues qui s'occuperont de l'attaque. Il décrit également la manière dont le système priorisera les ressources pour maintenir la plupart des applications et des services en ligne, ce qui pourrait empêcher votre entreprise de planter.[[8]](https://cloudsecurityalliance.org/blog/2021/06/04/7-simple-but-effective-tactics-to-protect-your-website-against-ddos-attacks-in-2021/)
* face a ce type d'attaques la mise en place d'un load balancing peut être un bon moyen de s'en prémunir. Ainsi, en cas d'attaque, la redirection de ressources supplémentaires vers le site permet de le maintenir dans un état fonctionnel
* l'utilisation d'un pare feu pour application web est aussi très recommandé
* Passez au cloud. Bien que cela n'élimine pas les attaques DDoS, le passage au cloud peut atténuer les attaques. Le cloud a plus de bande passante que les ressources sur site

4. Les attaques XSS
pour limiter les failles XSS, les développeurs doivent adopter un certain nombre de bonnes pratiques à a savoir:
* Mettre à jour le logiciel de leur site Web et de leur serveur, pour éviter toute exploitation future des vulnérabilités susceptibles d'être visées par une attaque XSS.
* Rechercher les vulnérabilités des applications Web et appliquer les correctifs nécessaires.
* Veiller à ce que toutes les pages de leur site Web acceptant les entrées utilisateur et filtrent les entrées de code, comme le HTML et le JavaScript.
* De plus, il est crucial que vous désactiviez la prise en charge de HTTP TRACE sur tous les serveurs Web. Un attaquant peut voler des données de cookie via Javascript même lorsque document.cookie est désactivé ou non pris en charge par le client.[[9]](https://owasp.org/www-community/attacks/xss/).
# Contre mesures mises en place dans notre application:
1. base de données

grâce a un fichier .env on a garder toutes les informations de connexion (identifiants base de données postgres, clé API) privées. 

Heroku nous garanti une connexion a la base de données via le SSL ce qui permet de crypter les communications entre notre backend et notre base de données.
grâce au module bcrypt, nous avons pu chiffré les mots de passes stockées dans notre base de données

De plus, Les utilisateurs Heroku Postgres se voient accorder toutes les autorisations non-superutilisateur sur leur base de données.
[source](https://devcenter.heroku.com/articles/connecting-heroku-postgres)

2. backend
heroku nous fourni également pour la mise en place du https 

3. frontend
Firebase prendra également en charge la mise en place des certificats pour le https


## Suivi de la sécurisation

[Au quotidien, comment s'assurer que l'application n'est pas compromise?  Où trouver des informations (logs, monitoring, ...) Qui s'occuperait potentiellement de la surveillance et de la maintenance? ]
Etant donnée que nous sommes partis sur des solutions cloud, on dispose que ce soit sur firebase ou heroku d'un dashboard permettant de suivre l'état du site. en cas de crash de l'application on peut grace a la commande ci dessous trouver les logs et donc par consequent les messages d'erreurs:
```
heroku logs
```


# Validation de la sécurité

[Avez-vous utilisé des outils de vérification de la sécurité de votre application?  Ou avez-vous demandé ou effectué un "pentest" de votre application, par ex. avec un autre groupe? ] 

# Cadre légal

## Contraintes légales

[Présentation des contraintes légales s'appliquant à votre application]
Le Règlement général sur la protection des données (RGPD) est entré en application le 25 mai 2018. Ce texte européen encadre l’usage des données personnelles

Qu’est-ce que le RGPD ?

Le [Règlement général sur la protection des données](http://eur-lex.europa.eu/legal-content/FR/TXT/?uri=CELEX:32016R0679) (RGPD ou GDPR, pour General data protection regulation en anglais) est le cadre européen pour le traitement et la circulation des données à caractère personnel, ces éléments sur lesquels les entreprises s’appuient pour proposer des services et des produits. Ce texte couvre l’ensemble des résidents de l’Union européenne.

Où en est le RGPD aujourd’hui ?

Le RGPD est aujourd’hui en vigueur et appliqué comme n’importe quel autre texte de loi. Le Règlement a été adapté dans la loi française, offrant à la population un meilleur contrôle sur leurs données personnelles, et fixant pour les entreprises, les organisations et les administrations un cadre uniformisé, clarifié et simplifié. Mais aussi plus exigeant.

Quel est l’objectif du RGPD ?

L’objectif du RGPD est d’être le nouveau texte de référence dans l’Union européenne au sujet des données personnelles, en remplaçant une directive datant de 1995. Une réforme de la législation européenne apparaissait nécessaire au regard de sa vétusté, révélée par l’explosion du numérique, l’apparition de nouveaux usages et la mise en place de nouveaux modèles économiques.

[source](https://www.numerama.com/politique/329191-rgpd-tout-savoir-sur-le-reglement-sur-la-protection-des-donnees-si-vous-etes-un-internaute.html)

## Mise en œuvre de ces contraintes

[Explication de ce qui a été mis en place pour respecter le cadre légal dans le cadre de ce projet] 
Dans notre projet les seules données sensibles appartenant aux utilisateurs sont les adresses email et les mot de passes. nous mettrons donc en place un page expliquant comment ces derniers sont traitées et quelles sont les démarches a supprimer pour supprimer ces données de notre système

# Bilan

[D'après vous, est-ce que la sécurisation mise en place est suffisante? Pourquoi?]
Nous avons fait le choix de nous tourner vers des solutions cloud pour assurer le déploiement de notre application par conséquent ces infrastructures sont en grande partie responsable de la sécurité de cette dernière. Néanmoins nous sommes conscients que le risque 0 zéro n'existe pas en informatique donc de notre coté nous avons fait l'effort de respecter un maximum les bonnes pratiques de sécurité

