### Jour 1. Lundi 4 octobre 2021

* Via Google Meet, participation à une réunion que l'équipe technique réalise chaque lundi et jeudi matin pour décider les implémentations à faire dans la semaine et le travail réalisé jusqu'à présent.
* L'équipe technique est composé par Arthur, Nicolas et Geoffrey qui sont les développeurs Full-Stack, par Sara qui est la design graphique et Joris qui est le chef technique.
* Joris il a pris un moment pour m'expliquer quelques détails à tenir compte pour me préparer pour le stage :
   * Django : savoir lancer le serveur, fonctionnement et comment il se combine avec VueJS
   * VueJS : il y aura une formation bref prévu avec Geoffrey et Nicolas, comment il s'intègre avec GraphQL (savoir faire des requêtes et des mutations avec la bdd)
   * Asana : l'application web qu'ils utilisent pour organiser le travail
* Dans la journée j'ai préparé la documentation technique qui pourra m'être utile pendant le stage comme la doc officielle, des tutoriels et des articles sur les technologies utilisées à zerosix et plus précisément celles que je serai emmené à utiliser (Front : VueJS, Back : Django, SQL : GraphQL, Server : AWS, BDD : PostgreSQL et PostGIS, Carto : Leaflet, OpenLayers, Carto, Mapbox, Design : SCSS). Pour la partie Carto je dois mener un travail de recherche sur les librairies JS qui font du mapping, comment fonctionne l'ensemble AWS-PostgreSQL-PostGIS
* Aussi, j'ai commencé à lire la doc pour la partie Carto : choix des librairies JS (surtout comparer Leaflet, OpenLayers et Mapbox GL)

### Jour 2. Mardi 5 octobre 2021

* Lecture, installation et test basique de VueJS + création guide dans la wiki
   * Création projet + lancement server
* Par priorisation de savoir lancer un serveur Django : lecture, installation et test de Python [Django](https://code.visualstudio.com/docs/python/tutorial-django) + création guide dans la wiki
   * Création projet Django + création app + lancement server
* Réunion de présentation bilan de zerosix (projet participés, etc.)

### Jour 3. Mercredi 6 octobre 2021

* Continuation avec les test Python : continuation du [tutoriel](https://code.visualstudio.com/docs/python/tutorial-django) + alimenter la wiki

### Jour 4. Jeudi 7 octobre 2021

* Réunion de l'équipe technique, comme chaque lundi et jeudi
* Mise en place de mon espace de travail : bureau et pc
* Installation de VS Code, invitation à Slack, invitation au GitHub du projet et suivi tutoriel pour installer le nécessaire pour travailler
* Les pas suivis : 
  * Téléchargement de VS Code
  * Installation extensions : Git Extension Pack, Git Graph, GitHub Pull Requests and Issues, Django, Python, Markdown Preview Enhanced (afin de lire les Readme proprement), Vue
  * [Installation](https://www.jcchouinard.com/install-git-in-vscode/) de GIT dans mon pc
  * Création d'un espace de travail dans VS Code : Webmapping
  * Connexion à mon GitHub dans VS Code
  * Clone le projet zerosix et ouverture dans mon espace de travail Webmapping
  * Création d'une nouvelle branche cloneMaster afin d'avoir le projet dans une branche différente à celle de master : git checkout -b webmapping
  * Config de user.name et user.email dans le Git Bash pour pouvoir faire des commits

### Jour 5. Vendredi 8 octobre 2021

* Changement d'environnement de travail -> passage à travailler sous Ubuntu
  * Suivi [tutoriel partition](https://lecrabeinfo.net/installer-ubuntu-20-04-lts-dual-boot-windows-10.html) 
* Installation VS Code, clone du projet, création branche webmap et installation environnement de travail du projet (suivi tutoriel en interne : INSTALL.md + lancement serveur pour voir que cela fonctionne)
* Correction du tutoriel sur ma branche et création pull request sur la branche preprod avec ces modifs
* Lecture [Highcharts](https://www.highcharts.com/) afin de voir si on utilise cette libraire JS pour faire des cartes web interactives ou bien OpenLayers

### Jour 6. Lundi 11 octobre 2021

* Réunion équipe technique : la partie des filtres essayer de la faire avec VueJS, création menu avec 3 onglets (entre lesquels Map), data avec 5 company (info filtres) et chaqu'une avec 10 stores (géoloc)
* Lister les informations nécessaires pour réaliser la mission
* Voir comment est structuré le projet : BUSINESS
* Lecture sur Highcharts (highmaps) pour approfondir dans les fonctionnalités dont on a besoin (en théorie ça serait bon, mais il faudrait voir si c'est réellement ok)

### Jour 7. Mardi 12 octobre 2021

* Lecture sur Highmaps, Vue (components) et graphQL pour préparer rdv avec Geoffrey
* Rdv Geoffrey pour explication doutes sur l'organisation du code projet (VueJS), requêtes (graphQL) et lui expliquer ma logique pour du fonctionnement de la fonctionnalité webmapping
* Création branche componentWebMap afin de créer component map, vue, etc. 
* Dans new_frontend>src>business>App>children création dossier Map avec index.ts, style.scss, template.html = component qui est au même niveau que Home et Sms, qui hébergera les components displayMap et displayMapFilter. Ca sera une vue à part entière.
* Dans new_frontend>src>business>components création dossier displayMap  avec index.ts, style.scss, template.html et query.graphql = component qui affichera la carte, il faudra importer le module de highmaps
* Dans new_frontend>src>business>components création dossier displayMapFilter  avec index.ts, style.scss, template.html et query.graphql = component qui affichera le menu avec les items pour réaliser le filtrage de la data qu'on veut afficher dans la carte
* Dans new_frontend>zs_graphql>business ajouter un fichier maps_query.py, au même niveau que query.py qui contiendra le resolver (qui est le lien entre le front et le back, c'est la requête niveau backend, en Django qui fera appel à toutes les données dont j'ai besoin pour travailler et ce resolver sera appelé dans nos query de displayMap et displayMapFilter)
* [Installation](https://github.com/highcharts/highcharts-vue#loading-maps) du module map dans le component StatsCard qui est dans new_frontend>src>common>components>StatsCard>index.ts : lancement commande `npm i @highcharts/map-collection` et ajout dans index.ts de `import * as HighchartsMapModule from 'highcharts/modules/map'` et appel du module `HighchartsMapModule(Highcharts)`, à voir s'il faudra toucher quelque. Lorsque je voudrai utiliser une carte de Highmaps, j'importerai dans mon component displayMap `import mapData from '@highcharts/map-collection/custom/world.geo.json'` et ferai appel `
Highcharts.maps['myMapName'] = mapData` au lieu de world.geo.json utiliser la ou les cartes qui me conviennent ou laisser celle-ci
* Réalisation tutoriel installation environnement


### Jour 8. Mercredi 13 octobre 2021

* Implémentation code : composant Map, displayMap & displayMapFilter (en cours) prenant d'autres composants du projet comme base pour comprendre comment ça marche la strcuture de chaque type de fichier
* Création tutoriel expliquant l'implémentation du code (en cours)
* Commenter le code
* Recherche dans la doc pour les doutes et surtout pour la partie highmaps (displayMap) et pour le boucles for et la partie html pour vueJS (displayMapFilter)

### Jour 9. Jeudi 14 octobre 2021

* Ressortir doutes code & voir code avec Geoffrey
* Faire partie Routes
* Finir vue Map & arriver à afficher la page Map sans carte ni data, mais l'afficher tout simplement
  * Afin de voir le résultat des modifs, il faut builder, pour cela on ouvre la console de notre pc et on tape : `workon zerosix` et après `make watch-business` pour lui dire quel projet il faut qu'il build et on laissera notre terminal ouvert
  * Ensuite on ouvre une URL avec : `http://localhost:8091/#/?__site=06test&__username=adv&__password=adv`
  * Une fois connecté on pourra requêter notre page : `http://localhost:8091/#/webmap`
* Que la liaison entre les components soient OK : displayMap et diplayMapFilter avec Map
* Commenter le code de dsiplayMap et displayMapFilter afin qu'ils affichent qu'un paragraphe, mais au moins pour voir que la liaison et affichage se fait correctement
* Faire le design de la vue du component Map
* Init design de la vue component displayMapFilter

### Jour 10. Vendredi 15 octobre 2021

* Réalisation demo Django ORM
* Créer from scratch une carte avec data dans [https://jsfiddle.net/BlackLabel/q34tue8a/](https://jsfiddle.net/BlackLabel/q34tue8a/) afin de comprendre bien ce dont j'ai vraiment besoin et pas

### Jour 11. Lundi 18 octobre 2021

* Initialisation des query dans le component DisplayMap comme test : récupérer la data et l'afficher dans la vue

### Jour 12. Mardi 19 octobre 2021

* Continuation des query : travail sur query.graphql, index.ts, template.html, map_query.py
* Réalisation de la barre de navigation dans le header (commun à toutes les pages) avec 3 icones pour naviguer aux pages : home, grilles tarifaires et carte. Il me manquerai le mettre jolie

### Jour 13 et 14 : arret maladie

### Jour 15. Vendredi 22 octobre 2021

* Lancement du build des query : `make introspect-graphql` && `make build-graphql` sur le terminal (le serveur doit être lancé en amont)
* Travail sur l'affichage d'une carte vierge dans Display Map : highmaps
* Régler problème de node_module : reinstall tout 
  
### Jour 16. Lundi 25 octobre 2021

* Finir le template.html afin de dire quelles propriétés afficher
* Lancement du build des query : `make introspect-graphql` && `make build-graphql` sur le terminal (le serveur doit être lancé en amont)
* Travail sur l'affichage d'une carte vierge dans Display Map : highmaps
* Add `"resolveJsonModule": true` to tsconfig.json to import module with '.json' extension
  
### Jour 17. Mardi 26 octobre 2021

* Install à la mano "@highcharts/map-collection": "1.1.3", dans le fichier package.json afin que la machine sache où aller chopper les map collection
* Faire un `make clean-front` et relancer le `make watch-business` lorsqu'on fait des modifs "importantes" dans le code
* Réunion Geoffrey et Joris sur l'avancement de la mission + priorités : faire resolver coordinates_for_maps pour créer coordonnées ['lat','long'] et pas ['lat,long'] + modifier query avec l'ajout du resolver et getAll de toute la data + Afficher carte avec tous les points (sans filtre)
* Dans un deuxième temps : choix custom menu pour filtrer depuis le front (datajs)
* Geoofrey va regarder la partie d'afficher la carte, car par rapport à la structure du projet il faut modifier le code pour que cela fonctionne et cela va au delà de mes compétences vs le temps que j'ai

### Jour 18. Mercredi 27 octobre 2021

* Faire en sorte que le resolver coordinates_for_maps renvoie les coordonnées en float et lat-long
* Dans displayMap : async fetchData() rajouter l'import de la data (push)
* Install [Proj4js library](https://assets.highcharts.com/errors/21/) afin d'afficher des points dans la carte

### Jour 19. Jeudi 28 octobre 2021

* Resolver fini
* Query fini
* Import data dans index.ts fini
* Carte avec la data affichée
* Exploration des [clusters](https://www.highcharts.com/demo/maps/marker-clusters)
* MaJ de Highcharts pour pouvoir utiliser les clusters [le pourquoi](https://stackoverflow.com/questions/62299203/react-highcharts-cannot-use-marker-clusters)
* La Maj avec la dernière version. Il a fallu faire des modifications dans le code afin que highcharts fonctionne
* Version 9.3.0 mais avec des bugs (trop récente) -> 9.2.2 ça marche correct, on peut afficher les clusters, on reste avec celle-là

### Jour 20. Vendredi 29 octobre 2021

* Ajouter des nouvelles données en attendant la BDD à utiliser: les coordonnées par défaut sont sur Paris, pas utile
* Config des clusters : zoom pour afficher la data qui est très proche
* Init partie filtres
* Connexion database pour jouer avec plus de data. Pour cela dans le shell avoir ssh d'installé `sudo apt install openssh-server` `sudo apt install openssh-client` `sudo service ssh status`, dans vs code aller dans zs_api>0001_initial.py, commenter ligne 16-31 et dans le shell lancer `make resetdb dump=/home/tamara/db-prod-20211021` il va reset la db et la remplacer par db-prod-20211021, une fois ceci fait (20min) on décommente le code et on peut utiliser la nouvelle db

### Jour 21. Mardi 2 novembre 2021

* Initialisation Filtres : query.graphql, map_query.py, index.ts, template.html (faite pour les éditeurs de logiciel)
* Exploration de Config clusters : faire en sorte que le niveau de zoom soit plus précis, car sinon il y a des points qui restent groupés car niveau de zoom pas suffisant + Habiliter zoom avec souris lors du hover sur la carte

### Jour 22. Mercredi 3 novembre 2021

* Config clusters : faire en sorte que le niveau de zoom soit plus précis, car sinon il y a des points qui restent groupés car niveau de zoom pas suffisant  => test fait mais pas trouvé encore
* Habiliter zoom avec souris lors du hover sur la carte => test fait mais pas trouvé encore
* Fond de carte avec les rues : explorer OSM, GoogleMaps, Mapbox : [possible piste](https://stackoverflow.com/questions/35267560/highcharts-on-top-of-google-map)
* Continuation filtres : réalisation partie html avec les multiselect + index.ts afin que cela fonctionne => integration, salesrep, buying

### Jour 23. Jeudi 4 novembre 2021

* Filtres : ataquer industry + liaison quand à la data à afficher entre displayMapFilter & Map Component + Map Component & DisplayMap

### Jour 24. Vendredi 5 novembre 2021

* Rédaction soutenance de stage

### Jour 25. Lundi 8 novembre 2021

* DisplayMap : boucle + condition IF pour remplir data avec les filtres et passer ça à Highmaps afin d'afficher la data filtrée
* Rédaction soutenance de stage

### Jour 26. Mardi 9 novembre 2021

* Je suis arrivée à filtrer et afficher la data dans la carte


### Jour 27. Mercredi 10 novembre 2021

* Voir de faire la boucle + if avec le reduce afin de régler quelques bugs et pour simplifier la boucle aussi, itérer sur chaque store et dès qu'un des filtres il ne l'a pas, un fait un break et on passe au suivant store, s'il a tous les filtres, on l'accumule dans un tableau vide

### Jour 28. Vendredi 12 novembre 2021

* Boucle + if remplacé par reduce + includes pour faire le code plus simple

### Jour 29. Lundi 15 novembre 2021

* Solution à changer les filtres et que la data s'affiche correctement : enlever le this.dataCopyCoordinates = data dans displayMap, et modifier le data: data dans la config de Highcharts, de cette façon il ne remplacera pas la data avec la dernière requête
* Faire fonctionner le bouton annuler = déselection des filtres

### Jour 30. Mardi 16 novembre 2021

* Solution à afficher tous les établissements, avant c'était limité à 100. 
`# Resolver pour récupérer les coordonées en 2 éléments : lat & long
    coordinates_for_maps = graphene.List(graphene.Float)  # une liste de float
    def resolve_coordinates_for_maps(self, infos, **kwargs):
        coordinates_data = []  # on déclare une variable avec une liste vide
        if self.coordinates and **self.coordinates.count(",") == 1:**  # si coordinates existe
            y, x = self.coordinates.split(',')  # on fait un split et on stocke les 2 valeurs dans y & x
            lat = float(y)  # on converti à float
            long = float(x)
            coordinates_data = [lat, long]  # on stocke ces 2 éléments dans notre liste vide
        return coordinates_data  # on retourne notre variable`
* Solution à [limite points par highcharts ](https://assets.highcharts.com/errors/12/)
* Solution au bouton Annuler, il fallait juste mettre  les models comme une table vide et réutiliser le même emit que le bouton Valider
* Mettre à propre le code niveau commentaires et etc.
* Fini design barre nav :  bouttons à gauche, même couleur que business