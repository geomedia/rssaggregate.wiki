`/sites/geomedia`: geomedia project root directory (=`~`)

- `~/adonis`: 
    - `~/adonis/RSSAgregate`: **to check: prod version of RSSAgregate? This directory need to be moved but there is still some dependencies in config files**

- `~/analysis`: contains files that are results of some analyses.

- `~/resource`: 
    - `~/resource/cron`: scripts to restart automatically the tomcat server (dev and prod) as well as to monitor the application
    - `~/resource/dump`: dumped databases (mysql and postgresql, dev and prod)
    - `~/resource/init`: scripts to manually start/stop/kill the tomcat server. Only works for dev (to manage the prod server, use the GUI manager).
    - `~/resource/log`: contains logs of http connections
    - `~/resource/order`: **unknown**
    - `~/resource/RSSAgregate`: **to check: probably the dev version of RSSAgregate**
    - `~/resource/RSSAgregatOLD`: **another double of RSSAgregate**
    - `~/resource/tomcat`: tomcat servers
    - `~/resource/tomcat/prod`: symbolic link to the current prod server
    - `~/resource/tomcat/dev`: symbolic link to the current dev server
    - `~/resource/tomcat/apache-tomcat-7.0.42`: server running the prod version of RSSAgregate
        - `~/resource/tomcat/apache-tomcat-7.0.42/webapps`: contains web applications (.war) executed by the server, in particular RSSAgregate. **How to configure the server to launch these applications? Is this automatic?**
        - `~/resource/tomcat/apache-tomcat-7.0.42/webapps/RSSAggregate`: equivalent to `rssaggregate/web` directory **need to diff**
    - `~/resource/tomcat/apache-tomcat-7.0.50`: server running the dev version of RSSAgregate
        - `~/resource/tomcat/apache-tomcat-7.0.50/webapps`: contains web applications (.war) executed by the server, in particular RSSAgregate.
        - `~/resource/tomcat/apache-tomcat-7.0.50/webapps/RSSAggregate`: equivalent to `rssaggregate/web` directory **need to diff**