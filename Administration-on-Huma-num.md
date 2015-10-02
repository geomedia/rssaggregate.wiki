## Tomcat server restarting

### Production (prod)

You have to access to the [tomcat administration space](http://geomedia.huma-num.fr/manager/) in order to use the restarter application provided by Huma-num.

Restarting the application manually is complicated, since the scripts present in the directory `/sites/geomedia/resource/tomcat/prod/bin` do not enable to deploy the application on the cluster and launch an instance on the ssh machine which will not be accessible from the outside.

If you cannot access to the tomcat manager, contact Humanum and ask to manually restart the application.

### Development (dev)

The scripts that enable to start and stop the server are located in `/sites/geomedia/resource/init`

## Logs

In order to print and follow in real-time a log file `file.log`, type the following command:
    ```$ tail -f file.log```

### Production

Geomedia application logs are managed by *log4j*. You can configure it in the file `/sites/geomedia/resource/prod/webapps/RSSAgregate/WEB-INF/classes/log4j.xml`.
To modify its behavior, please refer to [*log4j* documentation](http://logging.apache.org/log4j/2.x/).

Important logs (infos and error) are stored inside `/sites/geomedia/adonis/RSSAgregate/log/`; *log4j* compresses them everyday.

Fhe file `/sites/geomedia/wwww/log/wrapper.log` enables to follow in real-time the activity.
Huma-num purges this files automatically, and only important events are kept.

### Development

It uses the same principle. The main log is the file `/sites/geomedia/www/tomcatlogs/wrapper.log`.

##POSTGRES

### Dumping the database

Huma-num dumps regularly the databases into the directory `/sites/geomedia/resource/dump/`. You should download regularly these files to store them on RIATE's hard drives (?). Dumps are produced every night, and are kept for 21 days.