#1-9 Octobre

## Prise en main du framework

### Versions

- La première version de l'application a laquelle j'ai eu accès m'a été fournie par Hugues. Elle n'était pas versionnée. J'ai mis en ligne cette version sur le dépot git suivant:
https://github.com/geomedia/rssaggregate
- J'ai eu accès à une seconde version, un peu tardivement, qui a été mise en ligne par le développeur de l'application:
https://github.com/clem87/RSSAgregat
- J'ai effectué un fork à partir de cette seconde version, afin de pouvoir apporter des modifications si nécessaires.
https://github.com/geomedia/rssaggregate_old
- Après analyse, il semblerait que le HEAD du master de https://github.com/clem87/RSSAgregat et de la version fournie par Hugues soient les mêmes. Dans ce cas, j'utiliserai préférentiellement la version https://github.com/geomedia/rssaggregate .
- **Problème**: il est impossible de savoir si cette version est bien celle qui est actuellement utilisée par le serveur. Les sources ne sont pas stockées sur le serveur geomedia. De surcroît, cette version semblant comporter des erreurs, je me pose des questions quant à sa stabilité.

### Compilation

Les versions qui m'ont été fournies sont des projets NetBeans. Néanmoins, après import, ces dernières ne compilaient pas: 

- Toutes les bibliothèques (.jar) nécessaires à la compilation du projet étaient manquantes. J'ai pu corriger ce problème en téléchargeant ces bibliothèques qui étaient présentes serveur geomedia, en les réimportant et en les intégrant au dépôt git.
- Il subsiste des erreurs dans les classes de test. Elles ne sont pas critiques et j'ai donc commenté les sections en question afin de permettre la compilation. Décommenter les sections et corriger ces erreurs avant de lancer les tests.

### Exécution

L'exécution de l'application a été un échec sur le serveur de dev.

- Dans le cas où l'on remplace le fichier RSSAgregate.war ainsi que le dossier RSSAgregate situés dans le dossier webapps du serveur tomcat de développement, à partir de la version https://github.com/geomedia/rssaggregate, et après avoir mis à jour les fichiers de configuration avec le script installTGE.sh, l'erreur obtenue est la suivante:
- Dans le cas où l'on remplace le fichier RSSAgregate.war uniquement, et après avoir mis à jour les fichiers de configuration avec le script installTGE.sh, l'erreur obtenue est la suivante:


