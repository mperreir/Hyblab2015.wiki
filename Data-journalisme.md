Le but du jeu du Hyblab est de faire du data-journalisme. Mais encore faut-il savoir ce que c'est ;-). VOici donc quelques ressources générales concernant cette étrange pratique hybride : 
- Des explication et ressources intéressantes sur [le site du Hyblab](http://datajournalisme2014.hyblab.fr/datajournalisme/)
- La [page Wikipedia](http://fr.wikipedia.org/wiki/Journalisme_de_donn%C3%A9es) dédiée au data-journalisme.
- Une [présentation instructive](http://cfj.oeildupirate.com/jan-2012/) de Pierre Romera.
- [Le site web](http://www.pirhoo.com/#works) de Pierre Romera.
- [Un MOOC](http://datajournalismcourse.net/course.php) (en Anglais) sur le data-journalisme
- [Le guide du data-journalisme](http://jplusplus.github.io/guide-du-datajournalisme/) (livre en licence creative commons)

## Data-visualisation ?

Le data-journalisme consiste à analyser des données et à présenter (si possible de manière plaisante) cette analyse de données afin d'éclairer le lecteur sur un sujet. Pour que le lecteur ne se sauve pas face à tous ces chiffre, on utilise généralement de jolie visualisations de données (ou data-visualisations).
Voyons comment faire tout cela...

### D'un point de vue théorique

Vous trouverez ci après des sites donnant des exemples de data-visualisation ou expliquant quelle visualisation est adaptées à quel usage:
- Le [site de David McCandless](http://www.informationisbeautiful.net/), l'un des chantres de la visualisation de données. Voir aussi [ici](http://www.ted.com/talks/david_mccandless_the_beauty_of_data_visualization) une de ses présentations lors d'un TED Talk.
- [Quel type de visualisation pour quelles données ?](http://datavizcatalogue.com/).
- Des [exemples intéressants](http://www.niceone.org/infodesignpatterns/index.php5#/patterns.php5).
- Des exemples de [choses à ne pas faire](http://viz.wtf/)

### En pratique

Il existe des outils sans code et des libraires Javascript. Les deux peuvent être utiles à vos projets. Les outils sans code permettent de réaliser rapidement des maquettes pour se rendre compte de l'adéquation de votre visualisation à votre objectif. Les librairies permettent d'intégrer correctement ces visualisations en prenant en compte tous les éléments de design fournis par les designers.

#### D3js

D3 est une librairie javascript généraliste de visualisation de données. Elle est basée sur un paradigme de manipulation de données un peu particulier, mais qui une fois maîtrisé permet de faire beaucoup de choses de manière très cohérente. L'avantage de cette librairie est qu'elle s'appuie sur les standards du web (HTML, CSSS, SVG). Les connaissance acquises pour manipuler D3 sont donc réutilisables dans d'autres contextes.

Documentation et tutoriels à consulter:
- Le [Wiki officiel](https://github.com/mbostock/d3/wiki) de D3
- Un [tutoriel D3](https://www.dashingd3js.com/table-of-contents) pour bien comprendre... 
- Un [livre en ligne](http://chimera.labs.oreilly.com/books/1230000000345/) qui propose bien plus qu'une simple introduction à D3 (DOM, HTML, CSS, SVG, etc.). 

#### Autres outils

D3js n'est absolument pas la seule librairie de visualisation de données existante. Selon ce que vous souhaitez faire, il peut être plus simple et rapide d'utiliser des librairies plus spécialisées. Vous pourrez trouver des informations sur d'autres outils de data-visualisation (avec ou sans code) ici : 
- [ProcessingJs](http://processingjs.org/) est une implémentation d'un langage de programmation visuelle nommé... Processing. Vous écrivez votre code avec Processing (langage très très proche de java) et ProcessingJS se charge de la faire fonctionenr dans le navigateur. Il faudra tout de même faire un peu de javascript pour fournr des données à processing (plus de détails [ici](http://processingjs.org/articles/PomaxGuide.html)).
- [Vega](http://trifacta.github.io/vega/) est également une librairie intéressante, basée sur une approche déclarative des data-visualisations.
- Un catalogues d'[outils pour la data-visualisation](http://selection.datavisualization.ch/) (avec ou sans code).
- Une [analyse comparative](http://www.miseajournalisme.com/les-20-meilleurs-outils-de-datavisualisation-au-banc-dessai-409/) de quelques outils.
- Une autre [analyse comparative](http://en.wikipedia.org/wiki/Comparison_of_JavaScript_charting_frameworks) un peu plus exhaustive sur Wikipedia.

## Les données

Pour faire du data-journalisme, il faut des données... 

### Récupération

Durant le Hyblab, celles-ci devraient en théorie vous être livrées par votre média partenaire. Mais il peut s'avérer nécessaire de récupérer des données complémentaires !

#### L'Opendata

C'est votre meilleur source de données. La plupart des données ouvertes sont référencées sur <http://data.gouv.fr>, mais chaque ville (ex: [Nantes](http://data.nantes.fr)), région (ex: [Loire Atlantique](http://data.loire-atlantique.fr) ou entreprise (ex: [SNCF](http://data.sncf.com)) a également parfois son propre site.

Ces données sont disponibles soit sous forme de fichier, soit au moyen d'une API (REST ou autre).

Vous trouverez [ici](https://www.data.gouv.fr/fr/dataconnexions) des exemples de projets exploitant des données de l'opendata national (concours Dataconnexions organisé par [etalab](http://www.etalab.gouv.fr/).

#### Les API / services web

De nombreux sites propose des API (souvent REST) permettant de parcourir (une partie) de leurs données. Il serait illusoire de vouloir en faire une liste exhaustive ici, mais on peut citer:
- [Google](https://developers.google.com/) pour ses nombreux services 
- [Facebook](https://developers.facebook.com/)
- [Twitter](https://dev.twitter.com/)
- [Instagram](http://instagram.com/developer/)
- Etc.

#### Le scraping

Le scraping consiste à utilise des outils (logiciels, scripts, etc.) afin de récupérer automatiquement du contenu sur des pages web. Les robots d'indexation des moteurs de recherche sont des scrapers...
Cette méthode permet de récupérer des données qui ne serait pas disponible sinon. Attention toutefois à la légalité de votre scraping. Il faut veiller à respecter les règles de copyright et les conditions d'utilisation des sites (ex: Facebook interdit formellement tout outil automatique de collecte de données sur son site).

Infos supplémentaires : 
- [Page wikipedia dédiée au scraping](http://en.wikipedia.org/wiki/Web_scraping)
- [Scrapy](http://scrapy.org/) : un framework python pour créer facilement des outils de scraping
- [Import.io](https://import.io/) : un service en ligne permettant de transformer des pages webs en données facilement exploitables.
- [kimono](https://www.kimonolabs.com/) : un autre outils d'extraction de données à partir de pages web.

#### Extraction de données dans des documents existants

Par exemple, [Tabula](https://github.com/tabulapdf/tabula) permet d'extraire des données dans des tableaux intégrés dans des documents PDF.

### Traitement des données

#### Traitements offline

Généralement, les données fournies par votre média ou récoltées directement par vous auront besoin de quelques traitements pour être exploitables. Les opérations suivantes seront certainement nécessaires:
- Nettoyage des données (suppression de champs inutiles, vérification des informations, recoupement avec d'autres bases, etc.). Ceci peut être fait dans un tableur (Excel, Calc), directement dans un SGBD (MySQL, MongoDB) ou avec des outils web spécialisés ([import.io](https://import.io/), [google fusion table](http://tables.googlelabs.com), [OpenRefine](http://openrefine.org/)).
- Vous pouvez également souhaiter analyser ces données. Pour cela on peut utiliser des outils génériques tels que [R](http://www.r-project.org/), ou réellement dédiés à la [fouille de données](http://fr.wikipedia.org/wiki/Logiciels_de_fouille_de_donn%C3%A9es) tels que: [Rapidminer](https://rapidminer.com), [Orange](http://orange.biolab.si/), [Weka](http://www.cs.waikato.ac.nz/ml/weka/) ou [Tanagra](http://eric.univ-lyon2.fr/~ricco/tanagra/fr/tanagra.html).
- [Conversion](http://www.convertcsv.com/) dans un format "Web friendly" (ex: JSON, XML, etc.).
- Importation dans un SGBD, le plus souvent en passant par un format de données intermédiaire (ex: CSV).

#### Traitements online

Une fois les données préparées vous aurez certainement à les *filtrer* en temps réel. Pour cela vous pouvez effectuer des requêtes sur une base de données sur le serveur. Vous pouvez également utiliser une mini base de données directement dans votre navigateur par exemple grâce à [TaffyDB](http://www.taffydb.com/). Il existe néanmoins de nombreuses [autres solutions](http://orangevolt.blogspot.fr/2012/12/8-ways-to-query-json-structures.html).

### Le cas particulier des données géographiques

#### Ou trouver des données géographiques et comment les transformer?

Pour les données en France, l'[IGN](http://professionnels.ign.fr/catalogue) est une bonne piste. Une partie de ces données est gratuite et généralement fournie dans des formats peu adaptés au web (ex: Shapefile). Il faudra utiliser un Système d'Information Géographique (SIG) tel que [QuantumGIS](http://www.qgis.org/) pour convertir les données dans un format compatible web (Ex: [GeoJSON](http://geojson.org/)). 

On trouve également quelques site avec des données déjà au format GeoJSON. [Ici](https://github.com/gregoiredavid/france-geojson) on pourra récupérer les région, département, et communes.

Attention au poids de ces données géographique qui peut vite devenir important. Il faudra alors ruser pour [réduire la taille](http://makina-corpus.com/blog/metier/2014/reduire-le-poids-dun-geojson) de ces données.

Attention également au piège des différents référentiels et méthodes de projection (Lambert93, WGS84, etc.). Allez jeter un petit coup d’œil [ici](http://fr.wikipedia.org/wiki/Syst%C3%A8me_de_coordonn%C3%A9es_%28cartographie%29) pour en savoir plus. Notez également qu'il existe des outils de [conversion de données géographiques](http://ogre.adc4gis.com/).


#### Quels outils utiliser pour la cartographie ?

Ce sont principalement des librairies Javascript. Ces outils travaillent généralement avec des services de cartographie en ligne ([google maps](https://developers.google.com/maps/), [open street maps](http://openstreetmap.fr/outils), etc.) et des données externes fournies au format [GeoJSON](http://geojson.org/).
- [D3js](http://d3js.org/) est une libraire de visualisation de données qui a déjà été évoquée dans la partie dédiée aux librairies Javascript conseillées. D3 possède un ensemble d'outils pour [afficher / manipuler](https://github.com/mbostock/d3/wiki/Geo-Paths) des données géométrique en prenant en compte la bonne méthode de [projection](https://github.com/mbostock/d3/wiki/Geo-Projections).
- [Leafletjs](http://leafletjs.com/) permet de créer / manipuler des cartes et est particulièrement optimisé pour les mobiles.
- [Openlayers](http://openlayers.org/) est également une libraire javascript de création / manipulation de cartes.
- [JVectormap](http://jvectormap.com) permet une manipulation très simple des cartes en SVG + javascript et fournit un bon nombre de fonds de carte pour le monde, les pays, les départements français, etc.
- Vous trouverez également [ici](http://techslides.com/50-javascript-libraries-and-plugins-for-maps) une liste de nombreux outils javascript dédiés à la cartographie.