In french...

# Procédure de déploiement de l'application

## Stopper le serveur
### Dev

    `$/sites/geomedia/resource/tomcat_dev.sh stop`

### Prod 

    Passer par l'interface de gestion

## Remplacer l'application

### Dev
- Mettre à jour `/sites/geomedia/resource/tomcat/dev/webapps/RSSAgregate.war`
- Mettre à jour `/sites/geomedia/resource/tomcat/dev/webapps/RSSAgregate`

### Prod
- Mettre à jour `/sites/geomedia/resource/tomcat/prod/webapps/RSSAgregate.war`
- Mettre à jour `/sites/geomedia/resource/tomcat/prod/webapps/RSSAgregate`

## Exécuter le script

### Dev
    `/sites/geomedia/resource/RSSAgregate/installTGE.sh`

### Prod
    `/sites/geomedia/adonis/RSSAgregate/installTGE.sh`

## Relancer le serveur

    `$/sites/geomedia/resource/tomcat_dev.sh stop`

### Prod 

    Passer par l'interface de gestion


# Structure des répertoires


