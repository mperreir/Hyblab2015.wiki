## Cloud9
*[IDE Conseillé / Machine virtuelle obligatoire]*

[Cloud9](https://c9.io) propose à la fois un environnement de développement en ligne (dans le cloud) et une machine virtuelle pour pouvoir faire tourner le code produit. Nous allons nous en servir pour faire tourner nos application durant les phases de développement et de test. C'est également un bon outil de codage collaboratif !

Vous pourrez en effet utiliser les [fonctionnalités de partage](https://docs.c9.io/share_a_workspace.html) fournies par C9 afin de:
- Travailler ensemble en temps réel sur le même code (à la manière de Google docs).
- Exécuter votre code en ligne et permettre à d'autres d'en voir le résultat.

A titre d'illustration et afin que vous puissiez vous former rapidement aux technologies que vous aurez à utilisez durant le Hyblab, nous avons créé et partagé un workspace d'exemple d'application de visualisation de données. Vous pourrez le consulter ici : <https://ide.c9.io/mperreir/simple-hyblab-example>. Si vous suivez les indications fournies dans le fichier Readme de ce projet et réussissez à lancer le code sur le serveur, vous pourrez consulter l'application de visualisation ici : <https://simple-hyblab-example-mperreir.c9.io/> (si vous avez de la chance, le serveur est peut être déjà lancé et vous pouvez directement consulter l'application).

*Note importante:* Compte tenu du nombre d'étudiants participant au Hyblab, la connexion internet est parfois assez capricieuse. L'utilisation de l'IDE de cloud9 peut donc poser des problèmes. Dans ce cas, vous pouvez effectuer votre développement en local et le synchroniser via Github. Vous devez cependant toujours utiliser C9 pour mettre en ligne votre application web et la partager avec les autres membres de votre groupe et l'équipe d'encadrement.

## Dépot GitHub
*[Obligatoire]*

Nous regrouperons tous les projets **finalisés** sur le dépot GitHub Hyblab2016. Nous vous demandons donc de stocker votre code sur GitHub en suivant la procédure décrite ci-dessous.

Chaque équipe projet devra à minima se créer un compte GitHub (si ce n'est pas déjà fait). Vous devrez également lier votre environnement C9.io avec votre compte GitHub, ainsi vous pourrez facilement effectuer vos commit à partir de C9 (en ligne de commande).

Une fois tout ceci mis en place, voici la marche à suivre:
* A partir de votre compte, effectuez un *fork* du dépot [Hyblab2016](https://github.com/mperreir/Hyblab2016) ou  [DataSport2016](https://github.com/mperreir/DataSport2016).
* Immédiatement  après le Fork, créez une branche dont le nom sera celui de votre projet, et qui devrait également correspondre au nom d’un des répertoires déjà présents dans le dépôt (ex:  france3)
* Choisissez cette branche comme la branche active de votre projet
* Développez votre application web comme bon vous semble en effectuant vos commits et synchronisations avec votre Fork du projet sur GitHub. **Note importante:** il n’y a donc pour l’instant aucune interaction avec le dépôt Hyblab2016 que nous avons créé, hormis lors du fork initial
* Lorsque votre projet sera terminé et que vous devrez livrer votre code (et seulement à ce moment là). Allez dans votre dépôt sur le site de GitHub et effectuez un  « Pull Request » de votre branche vers la branche Master du dépôt ‘mperreir/Hyblab2016’
* Une fois que nous aurons accepté et intégré votre ‘Pull request’, votre code sera dans la branche ‘Master’ du dépôt ‘mperreir/Hyblab2016’.


