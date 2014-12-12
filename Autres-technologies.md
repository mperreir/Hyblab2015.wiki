## HTTP
*[Obligatoire]*

LE protocole utilisé pour échanger des données entre serveur web et navigateur. Il faut savoir comment il marche pour pouvoir faire communiquer client et serveur.

Documentation à consulter:
- Un [tutoriel](http://mathieu-lemoine.developpez.com/tutoriels/web/http/) de Mathieu Lemoire sur HTTP.
- D'autres explications sur le site [Comment ça marche](http://www.commentcamarche.net/contents/520-le-protocole-http).

## AJAX
*[Facultatif mais recommandé]*

AJAX n'est par une technologie à part entière, mais 'juste' une façon d'échanger des données de manière asynchrone entre un client (navigateur) et un serveur afin de mettre à jour une page web sans la recharger entièrement. Pour comprendre AJAX, on a besoin de comprendre : Javascript, le protocole HTTP, le format XML (ou JSON).

Documentation à consulter:
- Référence AJAX [W3Schools](http://www.w3schools.com/ajax).
- Quelques précision sur la manière (simple) d'effectuer des [requêtes AJAX avec JQuery](http://www.w3schools.com/jquery/jquery_ajax_intro.asp).
- Cours AJAX [OpenClassRooms](http://openclassrooms.com/courses/ajax-et-l-echange-de-donnees-en-javascript/le-concept-d-ajax).


## REST
*[Facultatif]*

REST n'est pas un protocole mais une convention pour accéder aux ressources que propose un service web. On utilise le protocole HTTP et un format de sérialisation de données (XML, JSON, etc.) pour communiquer de manière simple avec le serveur afin d'accéder à des données, les mettre à jour, en ajouter, etc. L'accès à ces ressources s'effectue de manière *Stateless* (le S de REST), c'est à dire que chaque requête effectué par un client est indépendantes (pas de notion de session).
Si vous accédez à des données temps réel disponibles via un service web (ex: places de parking disponibles à Nantes) il se peut que vous ayez à interroger un serveur via une API REST.

Documentation à consulter:
- La page Wikipédia de [REST](http://fr.wikipedia.org/wiki/Representational_State_Transfer).
- Une explication de [ce qu'est REST](http://www.croes.org/gerald/blog/qu-est-ce-que-rest/447/).

## Serialisation des données (JSON, XML, CSV, etc.)

Généralement votre serveur va devoir envoyer des données au navigateur par le biais d'un format de [sérialisation de données](http://fr.wikipedia.org/wiki/S%C3%A9rialisation). Ces données peuvent provenir d'une base de données hébergée par le serveur ou d'un fichier stocké dans son arborescence. Dans tous les cas il va falloir que votre code javascript coté client puisse transformer ces données en objets javacript qu'il saura manipuler. Ce 'décodage' des données est plus ou moins direct, en fonction du format initiale renvoyé par le serveur:
* Les données JSON sont nativement supportés par les navigateurs récents via la commande `JSON.parse()`
* Les données XML peuvent être manipulés simplement avec les opérateurs classique que propose JQuery pour le HTML
* Il faudra passer par une libraire spécialisée  pour le [décodage du format CSV](http://papaparse.com/)
* Il faudra passer par une libraire spécialisée  pour le [décodage du format XLS](https://github.com/SheetJS/js-xls)
* Il faudra passer par une libraire spécialisée  pour le [décodage du format XLSX](https://github.com/SheetJS/js-xlsx)

## Quelques éléments de sécurité
*[A consulter !]*

Ça n'est pas le souci principal dans le cadre de ces projets Hyblab, mais attention tout de même, en particulier si vous proposez des services coté serveur.

Documentation à consulter:
- Un cours présentant quelques [bases de sécurité Web](http://pierre.senellart.com/enseignement/2008-2009/mnt/cours7/cours7.pdf).
    
## Responsive iFrame
*[Important...]*

Permet d'intégrer correctement vos page dans les sites des médias tout en maintenant un comportement *Responsive*. A consulter à l'adresse suivantes : <http://npr.github.io/responsiveiframe/>

## Trucs à la mode

Les designer vont vous parler de site *one page* ou *parallax*. Restez stoïques et hochez la tête. Puis faites une requête google ou consultez ce wiki, la solution n'est pas loin...

### One page et parallax

Le principe est d'avoir tout sur une seule page. On scroll alors pour passer d'une *section* de la page à une autre. Le scroll peut être *normal* ou *parallaxe* (il y a plusieurs plans dans la page, qui défilent à des vitesses différentes). Une explication du concept de single page application est consultable [ici](http://en.wikipedia.org/wiki/Single-page_application).

Quelques exemples de librairie utiles pour ce genre de site:
- [Parallax.js](http://stolksdorf.github.io/Parallaxjs/).
- [un second Parallax-JS](https://github.com/razorfish/Parallax-JS).
- [Un autre Parallax.js](http://matthew.wagerfield.com/parallax/).
- [One Page Scroll](http://www.thepetedesign.com/demos/onepage_scroll_demo.html).
- [Fullpage.js](http://alvarotrigo.com/fullPage/#firstPage).
- [Cool Kitten](https://github.com/jalxob/cool-kitten).
- [Skrollr](http://prinzhorn.github.io/skrollr/).

### Animations CSS

On risque de vous demander de faire voler des élements, exploser des images, etc. Divers librairies peuvent vous aider !
- JQuery et sa [méthode *animate*](http://api.jquery.com/animate/).
- [JqueryUI](http://jqueryui.com/) et ses *Effects*.
- [Velocity.js](http://julian.com/research/velocity/), plus optimisé que JQuery.Animate

Attention de bien vérifier que ces scripts se comportent bien sur mobile !

### Site web *responsive* ou *adaptive*

Un site web *[responsive](http://en.wikipedia.org/wiki/Responsive_web_design
)* est un site dont le design s'adapte à la taille du périphérique sur lequel il est affiché. Vous trouverez plus d'explications [ici](http://www.alsacreations.com/article/lire/1615-cest-quoi-le-responsive-web-design.html).
On a déjà cité [Bootstrap](http://getbootstrap.com/) comme une libraire capable de simplifier le développement de site web adaptatif, mais il existe bien sûr d'autres solutions comme [Adapt.js](http://adapt.960.gs/)(très léger) ou [Restive.js](http://restivejs.com/).

### Intégration de vidéos et de son

Si vous souhaitez intégrer des vidéos dans votre site, le plus évident est bien sûr d'intégrer une [video Youtube](https://developers.google.com/youtube/player_parameters?hl=fr). Mais vous pouvez également utiliser d'autres librairies telles que [Video.js](http://www.videojs.com/).

Il est également possible de faire interagir votre site web avec le déroulement d'une vidéo ou une bande sonore. Par exemple déclencher des animations ou modifier le contenu d'une page web en fonction du temps. [Popcorn.js](http://popcornjs.org/) vous permet de faire ceci.