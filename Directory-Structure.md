`/sites/geomedia`: geomedia project root directory (=`~`)

- `~/adonis`: 
    - `~/adonis/RSSAgregate`: **to check: prod version of RSSAgregate? This directory need to be moved but there is still some dependencies in config files**

- `~/resource`: 
    - `~/resource/cron`: scripts to restart automatically the tomcat server (dev and prod) as well as to monitor the application
    - `~/resource/dump`: dumped databases (mysql and postgresql, dev and prod)
    - `~/resource/init`: scripts to manually start/stop/kill the tomcat server. Only works for dev (to manage the prod server, use the GUI manager).
    - `~/resource/log`: contains logs of http connections
    - `~/resource/order`: **unknown**
    - `~/resource/RSSAgregate`: **to check: probably the dev version of RSSAgregate**
    - `~/resource/RSSAgregatOLD`: **another double of RSSAgregate**
    - `~/resource/tomcat`: tomcat servers
    - `~/resource/apache-tomcat-7.0.42`: serveur running the prod version of RSSAgregate
        - `~/resource/apache-tomcat-7.0.42/webapps`: contains web applications (.war) executed by the server, in particular RSSAgregate. **How to configure the server to launch these applications? Is this automatic?**
        - `~/resource/apache-tomcat-7.0.42/webapps/RSSAggregate`: equivalent to `rssaggregate/web` directory **need to diff**