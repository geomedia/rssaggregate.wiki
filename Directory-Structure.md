`/sites/geomedia`: geomedia project root directory (=`~`)

- `~/adonis`: 
    - `~/adonis/RSSAgregate`: **to check: prod version of RSSAgregate? This directory need to be moved but there is still some dependencies in config files**

- `~/resource`: 
    - `~/resource/cron`: scripts to restart automatically the tomcat server (dev and prod) as well as to monitor the application
    - `~/resource/dump`: dumped databases (mysql and postgresql, dev and prod)
    - `~/resource/init`: scripts to manually start/stop/kill the tomcat server. Only works for dev (to manage the prod server, use the GUI manager).
    - `~/resource/log`: contains logs of http connections
    - `~/resource/order`: **unknown**
    - `~/resource/RSSAgregate`: **to check: probably the dev version of RSSAgregate***