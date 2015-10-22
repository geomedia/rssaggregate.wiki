This guide is mainly destined to the future developers working on Geomedia's applications.

#Sources

##Git repositories

The geomedia applications and documents are located on several git repositories. You must install git and clone the following repositories.

###rssaggregate

< Note: The name of the application has changed from RSSAgregate to rssaggregate (october 2015).

This is the main Geomedia's application. We distinguish the Java application itself, which collects the RSS news and stores them into a database, and the web site, which provides the users and the administrators with an interface to access to the retrieved flows and configure them.

The current state of this application is accessible from the the following repository:

https://github.com/geomedia/rssaggregate

**You should use this version**.

A former version is hosted by the original developer, Clement Rillon:

https://github.com/clem87/RSSAgregat

This version should not be used anymore.

###Geomedia

The rest of the documents and programs associated with the Geomedia project are accessible on the [Inria GForge](https://gforge.inria.fr/). You should ask for an access to the geomediamapper project to its administrators. Once this access provided, you will be able to clone the following repository (replace [user] by your user name):

    $git clone git+ssh://[user]scm.gforge.inria.fr//gitroot/geomediamapper/geomediamapper.git

##Work on rssaggregate

rssaggregate repository contains a NetBeans project, which can be easily imported in NetBeans, to start to take in hand the application rapidly. I don't provide help for other IDE (like Eclipse), but feel free to experiment and add information in this wiki :wink:

The process described here is valid for NetBeans 8.0.2, on Linux (Fedora 20)

1. Download NetBeans: https://netbeans.org/downloads/ . You must select at least the Java EE version (or all).

2. Install NetBeans. Take care of installing the Tomcat Server, since the application has some dependencies to it.

3. Open NetBeans. Open rssaggregate: *File > Open Project*.

4. Compile: Select the *Source Packages* by clicking with your mouse. *Run > Clean and Build Project (rssaggregate)*.

5. Modify the configuration files. Replace [version] by prod (for the product version of your application) or dev (for the development version) in the following commands.
    - `config/[version]/configuration`. Specify the following fields:
        - `SERVER`: address of the ssh server hosting the tomcat server and the application
        - `USER`: user name to access to `SERVER`
        - `WEBAPPS`: location of the web applications on the ssh server
        - `REMOTE_DIST`: path where to install rssaggregate.war
        - `REMOTE_WEB`: path where to install the web site
    - `config/[version]/context.xml`. Fill the field `value` with the path where are located the configuration files used by the application. An example of this repository is located in `config/[version]/example`, and it can be uploaded manually on the server if it is not present anymore.

       `<Environment name="confpath" type="java.lang.String" value="[value]" description="Define where to find the configuration files"/>`

    - `config/[version]/persistence.xml`. Fill the fields by replacing [value] with the information required to access to the database.

     `<property name="javax.persistence.jdbc.driver" value="org.postgresql.Driver"/>
       <property name="javax.persistence.jdbc.url" value="jdbc:postgresql://[value]"/>
       <property name="javax.persistence.jdbc.user" value="[value]"/>
       <property name="javax.persistence.jdbc.password" value="[value]"/>`

    - `config/[version]/log4j.xml`. Fill the fields by replacing [value] with the path where error log files have to be generated.

     `<appender name="file" class="org.apache.log4j.rolling.RollingFileAppender" >
       <!--<param name="threshold" value="info"/>-->  
       <rollingPolicy class="org.apache.log4j.rolling.TimeBasedRollingPolicy">
       <param name="FileNamePattern" value="[value]/error.log.%d{yyyy-MM-dd}.gz"/>
       <param name="ActiveFileName" value="[value]/error.log"/>` 

    - `config/[version]/log4j.properties`. Fill the fields by replacing [value] with the path where general and error log files have to be generated (can be different).

     `log4j.appender.ERRFILEAPPENDER.file=/sites/geomedia/resource/log/dev/err.log
       ...
       log4j.appender.GENLOGAPPENDER.file=/sites/geomedia/resource/log/dev/general.log`