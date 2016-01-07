## Serveur web et scripting - NodeJs 
*[Obligatoire]*

Plateforme permettant l'exécution de code javascript sur un serveur. Pour plus d'information sur le langage javascript, voir la documentation des technologies client.

Documentation et tutoriels à consulter:
- [La doc officielle de nodejs](http://nodejs.org/api/).
- [Un tutoriel bien fait pour apprendre les bases de nodejs](https://github.com/rvagg/learnyounode).

Cette plateforme peut être étendue à l'aide de nombreux modules additionnels en utilisant un [gestionnaire de packets dédié (npm)](https://nodejsmodules.org/).

## Base de données 
*[Facultatif - Dépend de la taille de vos données et des manipulation a effectuer dessus]*

### MongoDb 
Base de données orientée document (NoSQL), stockant en particulier des paires clé / valeur (à la JSON)

Documentation et outils à consulter:
- [La doc officielle de mongo DB](http://docs.mongodb.org).
- [MongoDB avec cloud9](https://docs.c9.io/setting_up_mongodb.html).
- [Driver pour utiliser mongoDB avec NodeJS](https://github.com/mongodb/node-mongodb-native). S'installe aussi avec npm.

### Les autres SGBD

Il existe bien entendu de nombreux moteurs de base de données utilisables avec NodeJS (et c9.io) : [MySQL](http://www.mysql.fr/), etc.
Dans le cadre des projets Hyblab on n'utilisera que MongoDb ou MySQL (pour faciliter l'intégration de vos applications web chez l'hébergeur de Ouest Médialab). N'hésitez pas à consulter la documentation de C9 concernant [l'intégration de MySQL](https://docs.c9.io/setting_up_mysql.html) dans vos projets.

## Framework pour applications web - Express.js 
*[Facultatif mais vivement conseillé pour se simplifier la vie]*

Express est un framework minimaliste pour faciliter la création d'applications web avec NodeJS. Il fournit en particulier une gestion des routes, des cookies, des sessions, etc.
**Attention** : je vous conseille de ne **pas** utiliser 'Express generator', le générateur de projet pour Express fourni avec celui-ci. Il marche très bien mais crée un squelette d'application prévu pour fonctionner avec une base de données (MongoDB par exemple) et un moteur de template (ex: jade, ejs, handlebar ou hogan). C'est très utile et efficace pour une application de plus grande ampleur, mais risque d'être plus dur à prendre en main (et est assez inutile dans le cas de la création d'une data-visualisation).

Documentation à consulter:
- [Un exemple minimaliste](http://expressjs.com/starter/hello-world.html).
- [La documentation complète d'Express](http://expressjs.com/4x/api.html).