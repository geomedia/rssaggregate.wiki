#1-9 Octobre

## Prise en main du framework

### Versions

- La première version de l'application a laquelle j'ai eu accès m'a été fournie par Hugues. Elle n'était pas versionnée. J'ai mis en ligne cette version sur le dépot git suivant:
https://github.com/geomedia/rssaggregate
- J'ai eu accès à une seconde version, un peu tardivement, qui a été mise en ligne par le développeur de l'application:
https://github.com/clem87/RSSAgregat
- J'ai effectué un fork à partir de cette seconde version, afin de pouvoir apporter des modifications si nécessaire.
https://github.com/geomedia/rssaggregate_old
- Après analyse, il semblerait que le HEAD du master de https://github.com/clem87/RSSAgregat et de la version fournie par Hugues soient les mêmes. Dans ce cas, j'utiliserai préférentiellement la version https://github.com/geomedia/rssaggregate .
- Le projet geomediamapper (scm.gforge.inria.fr//gitroot/geomediamapper/geomediamapper.git) sur la gforge inria **ne contient pas** les sources de RSSAgregate.
- **Problème**: il est impossible de savoir à quelle version correspond celle qui est actuellement utilisée par le serveur (la dernière où une itération précédente). Les sources ne sont pas stockées sur le serveur geomedia. De surcroît, la version que l'on m'a fournie comportant des erreurs, je me pose des questions quant à sa stabilité.

### Compilation

Les versions qui m'ont été fournies sont des projets NetBeans. Néanmoins, après import, ces dernières ne compilaient pas: 

- Toutes les bibliothèques (.jar) nécessaires à la compilation du projet étaient manquantes (https://github.com/geomedia/rssaggregate/wiki/Missing-Libraries). J'ai pu corriger ce problème en téléchargeant ces bibliothèques qui étaient présentes serveur geomedia, en les réimportant et en les intégrant au dépôt git.
- Il subsiste des erreurs dans les classes de test. Elles ne sont pas critiques et j'ai donc commenté les sections en question afin de permettre la compilation. Décommenter les sections et corriger ces erreurs avant de lancer les tests.

### Exécution

L'exécution de l'application a été un échec sur le serveur de dev.

- Dans le cas où l'on remplace le fichier RSSAgregate.war ainsi que le dossier RSSAgregate situés dans le dossier webapps du serveur tomcat de développement, à partir de la version https://github.com/geomedia/rssaggregate, et après avoir mis à jour les fichiers de configuration avec le script installTGE.sh, l'erreur obtenue est la suivante:
- Dans le cas où l'on remplace le fichier RSSAgregate.war uniquement, et après avoir mis à jour les fichiers de configuration avec le script installTGE.sh, l'erreur obtenue est la suivante:

### Exécution sur pawnee

J'ai discuté avec Angelika qui m'a expliqué avoir réussi à faire tourner RSSAgregate sur sa machine pawnee, moyennant quelques ajustements des fichiers de configuration. Il est intéressant de noter que l'application n'a pas été recompilée mais que le binaire a été récupéré à partir du serveur geomedia.

Voici les informations pour se connecter à la base de données sur pawnee:

####Changer d'utilisateur :
    
    $ sudo -i -u postgres

####Lancer postgresql :
    
    $ psql

####Se connecter à la base :

    \c "TGBase"

####Lister les bases disponibles :

    \dt

####Effectuer une requête sql (exemple):

    select * from flux

####Quitter

    \q

##Investigation sur la rupture de collecte

### Relation entre les ruptures et les erreurs générées par l'application
L'interface Geomedia permet de retrouver facilement les ruptures, caractérisées par une grande proportion d'incidents de collecte. Néanmoins, ces dernières ne sont pas concomitantes avec des erreurs générées par l'application (exceptions). L'application ne semble pas, à priori, être dans un état d'erreur.

### Comparaison entre deux exécutions
L'exécution de RSSAgregate sur deux serveurs différents a montré qu'un flux pouvait être interrompu sur l'une des versions mais pas sur l'autre:

Exemple avec ces deux flux, interrompus le 28 Mars 2015 sur geomedia, mais pas sur pawnee
> Thanh Nien (news - english version) (VNM) - International

> Thanh Nien (news - english version) (VNM) - General

Après vérification, l'url était toujours valide.

### Rupture totale?
Une hypothèse était que l'application plante, et que c'est le redémarrage journalier du serveur qui permet de relancer l'application. Néanmoins, selon Angelika,
- dans les périodes de grosses ruptures, certains items sont encore collectés
- certaines ruptures durent plus de 24 h.

Cela infirme cette hypothèse.

### Influence du serveur
Selon Angelika, l'impact des ruptures est bien moindre sur pawnee que sur geomedia.

### Script de détection des ruptures
Huma-num a développé un script envoyant un mail à chaque incident de collecte. Cela permet de vérifier que les ruptures ne sont pas des problèmes d'assignation de dates.

## Autres problèmes rencontrés

### Dates de publication

Il semble que pour certains flux, aucune date n'est récupérée alors qu'une date est bien disponible dans le flux rss lors d'un accès direct via le site html.

### Dédoublonnage

Le mécanisme de dédoublonnage semble bugué: il reste apparemment des items doubles dans la base de données. Cependant, cela peut être dû à de légères différences dans les champs.