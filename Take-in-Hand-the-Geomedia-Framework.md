This guide is mainly destined to the future developers working on Geomedia's applications.

#Sources

##Git repositories

The geomedia applications and documents are located on several git repositories. You must install git and clone the following repositories.

###RSSAgregate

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

##Work on RSSAgregate

RSSAgregate repository contains a NetBeans project, which can be easily imported in NetBeans, to start to take in hand the application rapidly. I don't provide help for other IDE (like Eclipse), but feel free to experiment and add information in this wiki :wink:
