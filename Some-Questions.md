In french...

# Procédure de redéploiement de l'application

Est-il possible de vérifier que la procédure est complète et correcte?

## Stopper le serveur
### Dev

    `$/sites/geomedia/resource/init/tomcat_dev.sh stop`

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

                    `$/sites/geomedia/resource/init/tomcat_dev.sh stop`

                    ### Prod 

                        Passer par l'interface de gestion pour redémarrer l'application.


                        # Divers

                        - Rôle de `/sites/geomedia/adonis/RSSAgregate` (resp. /sites/geomedia/adonis/RSSAgregate/installTGE.sh)?
                        Le script intallTGE.sh ne manipule que trois fichiers, qu'il copie dans le répertoire de la web application. Quel est le rôle des autres fichiers présents dans le répertoire RSSAgregate? Y-a-t-il des fichiers qui sont générés par l'application? Est-ce essentiel de garder l'ensemble du contenu de ces répertoires?

                        - adonis
                        Il semble qu'il soit prévu de déplacer le contenu d'`adonis` vers `resource`. Quelles sont les raisons (dépendances suspectées, etc.) qui empêchent cela (recoupe la question précédente)?

                        - `/sites/geomedia/resource/RSSAgregatOLD`
                        Doit-on garder ce répertoire?

                        ## Point d'accès interface web

                        ### Dev

                        dev.geomedia.huma-num.fr pointe vers `/sites/geomedia/www/web_dev/index.html`

                        geomedia.huma-num.fr ne pointe pas vers `/sites/geomedia/www/web_main/index.html`. Pourquoi?
                        Au lieu de ça, geomedia.huma-num.fr redirige vers http://geomedia.huma-num.fr/admin/users/login, qui est introuvable (404). Ne vaudrait-il mieux pas rediriger vers http://geomedia.huma-num.fr/RSSAgregate/index, ou, au pire vers `/sites/geomedia/www/web_main/index.html`, que je redirigerais vers http://geomedia.huma-num.fr/RSSAgregate/index le cas échéant?

                        ## Gestionnaire d'applications WEB Tomcat

                        Plusieurs applications sont actuellement exécutées : 
                        - **HelloWorldDeployTest**
                        - RSSAgregate
                        - docs
                        - **examples**
                        - **geotest**
                        - **hellotest**
                        - hostmanager
                        - manager
                        - restarter

                        En **gras**, les applications qui ne semblent pas nécessaire (au vu de leurs noms, il s'agit d'applications de tests uniquement). Ne devrions-nous pas les arrêter voire les supprimer (ont-elles une utilité)?
