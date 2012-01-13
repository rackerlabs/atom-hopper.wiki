# Installing Atom Hopper

You can install Atom Hopper by several methods:

* [embedded|#EMBEDDED] (for demo and evaluation purposes)
* via [WAR file|#WAR]
* via [source code (JAR)|#JAR]
* via [Resource Package Manager (RPM)|#RPM]
* via [Debian Package (DEB)|#DEB]

All ATOM Hopper sources can be found [here|https://github.com/rackspace/atom-hopper|github] .

For background information, see:[https://wiki.mosso.com/display/CT/Deployment+Options]

----
{anchor:EMBEDDED}
## Embedded Installation Method


The embedded version of Atom Hopper is completely self-contained and requires nothing more than Oracle's JRE or the Open JDK version 1.6. Please keep in mind though that the embedded version is meant to be used to quickly get Atom Hopper up and running for testing and evaluation purposes, for production environments you should use the WAR or RPM version of Atom Hopper.


### Starting and Stopping Embedded Atom Hopper


The AtomHopperServer.jar accepts two arguments:

* {{start}}
* {{stop}}

Specify one or the other to start or stop Atom Hopper.

_Example:_ {{java \-jar AtomHopperServer.jar start}}
* Atom Hopper starts.


### Setting the Incoming Request Port for Embedded Atom Hopper

{{\-p (alias \--port)}}

This specifies the port number that Atom Hopper will listen to for incoming requests. If not set, it will use the default port of 8080.



_Example:_ {{\-p 8088}}

* Atom Hopper listens to port 8088 for incoming requests.


### Setting the Shutdown Request Port for Embedded Atom Hopper

{{\-s (alias \--shutdown-port)}}

This is the port used to communicate a shutdown request to the Atom Hopper Server. If not set, it will use the default port of 8818.

_Example:_ {{\-s 8090}}

* Atom Hopper listens to port 8090 for the shutdown command.


### Setting the Configuration File Location for Embedded Atom Hopper

{{\-c (alias \--config-file)}}

This specifies the location and name of the Atom Hopper configuration file. If not set, it will use default settings.


_Example:_ {{\-c [file:///Users/joeatom/atomhopper/atomhopper.cfg.xml]}}

* Atom Hopper reads its configuration from: {{/Users/joeatom/atomhopper/atomhopper.cfg.xml}}

----
{anchor:WAR}
## WAR Installation Method

You may take the Atom Hopper WAR file and deploy it to an HTTP server/servlet container such as Apache Tomcat, Eclipse Jetty, Glassfish, etc.&nbsp; Atom Hopper has been tested on Apache Tomcat and Eclipse Jetty.&nbsp; Follow the instructions of the HTTP server/servlet container and deploy the Atom Hopper WAR file just as you would any other application.

----
{anchor:RPM}
## RPM Installation Method

To build the actual RPM file you need to be on a Fedora or CentOS system.

_With this method, a single_ _[yum|http://yum.baseurl.org/]_{_}command installs Atom Hopper._

### Required operating environment

* a supported operating system:
** CentOS 6.0 or higher
** Fedora 15 or higher
* [Java OpenJDK|http://openjdk.java.net/] _1.6_ (or the [Oracle JRE/JDK|http://www.oracle.com/technetwork/java/javase/downloads/index.html] ) _must be installed before running the RPM file_
* [Apache Tomcat|http://tomcat.apache.org/] 6{_}must be installed before running the RPM file_

### Run from the command prompt

{{$ yum install ah-war-VERSION-INFO-HERE.noarch.rpm}}

### File locations

_After successfully completing the yum installation process you will have these files in the following locations:_
<table>
<tr><th>file purpose</th><th>file location</th></tr>
<tr><td>Atom Hopper WAR</td><td>{{/var/lib/tomcat6/webapps}} </td></tr>
<tr><td>Atom Hopper [H2 database|http://www.h2database.com/html/main.html] </td><td> {{/opt/atomhopper}} </td></tr>
<tr><td>config file for setting up namespaces and feeds </td><td> {{/etc/atomhopper}} </td></tr>
</table>

### Notes

* The Atom Hopper RPM is not signed, so you might need to override the warning that yum issues when attempting to install the RPM file.

----
{anchor:DEB}
## DEB Installation Method

_With this method, a single_ *{_}dpkg{_}* _command installs Atom Hopper._

### Required operating environment

* a supported operating system:
** Debian 6.0 or higher
* [Oracle JRE/JDK|http://www.oracle.com/technetwork/java/javase/downloads/index.html] _must be installed before running the DEB file_
* [Apache Tomcat|http://tomcat.apache.org/] 6{_}must be installed before running the DEB file_

### Run from the command prompt

{{$ dpkg \-i ah-war-VERSION-INFO-HERE.deb}}

### File locations

_After successfully completing the dpkg installation process you will have these files in the following locations:_
<table>
<tr><th>file purpose</th><th>file location</th></tr>
<tr><td>Atom Hopper WAR</td><td>{{/var/lib/tomcat6/webapps}}</td></tr>
<tr><td>Atom Hopper [H2 database|http://www.h2database.com/html/main.html] </td><td>{{/opt/atomhopper}}</td></tr>
<tr><td>config file for setting up namespaces and feeds </td><td>{{/etc/atomhopper}}</td></tr>
</table>

----
## Web.xml Configuration

This section pertains to you only if Atom Hopper will *NOT* be the only WAR managed by Apache Tomcat 6 or 7. If Atom Hopper is the only WAR then you do not need to do anything.

Assuming Atom Hopper needs to have it's own *url-pattern* mapping you will also need to set the *atomhopper-url-pattern* value to ensure your ATOM entry self links are correct. Below is an example of using *atom* as a *url-pattern* and corresponding setting for *atomhopper-url-pattern*.

    <?xml version="1.0" encoding="UTF-8"?>

    <web-app version="2.5" xmlns="http://java.sun.com/xml/ns/javaee"
        xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
        xsi:schemaLocation="http://java.sun.com/xml/ns/javaee http://java.sun.com/xml/ns/javaee/web-app_2_5.xsd">
        <display-name>Atom Hopper Server</display-name>
        <description>ATOM</description>

        ... stuff omitted for brevity ...

            <!--
                Use the atomhopper-url-pattern to match the url-pattern so ATOM entries
                use valid self URLs.

                Ex: <url-pattern>/atom/*</url-pattern>

                Map the above as:
                <param-name>atomhopper-url-pattern</param-name>
                <param-value></atom/param-value>

                Note: There is not need for the asterix on the
                atomhopper-url-pattern param-value

            -->

            <init-param>
                <param-name>atomhopper-url-pattern</param-name>
                <param-value>/atom/</param-value>
            </init-param>
        </servlet>

        <servlet-mapping id="atom-hopper-mapping">
            <servlet-name>Atom-Hopper</servlet-name>
            <url-pattern>/atom/*</url-pattern>
        </servlet-mapping>
    </web-app>

----
## Namespace and Feed Configuration

You will need to define one or more paths for your incoming and outgoing ATOM based data.  As an example let's say I wanted to create an ATOM feed about new product announcements here at Rackspace.  I would like my URL to look like the following:

{code}http://mydomain.com/whatsnew/products/
{code}
The *whatsnew* is the namespace and the *products* is the feed.  The corresponding atom-server.cfg.xml would look like this:

    <?xml version="1.0" encoding="UTF-8"?>
    <atom-hopper-config xmlns="http://atomhopper.org/atom/hopper-config/v1.0" xmlns:xsi="http://w$
        <defaults>
            <author name="Atom Hopper" />
        </defaults>

        <host domain="mydomain.com" />

        <workspace title="Whats New" resource="/whatsnew/">
            <categories-descriptor reference="workspace-categories-descriptor" />

            <feed title="New Products" resource="/products">
                <feed-source reference="hibernate-feed-source" />
                <publisher reference="hibernate-feed-publisher" />
            </feed>
        </workspace>
    </atom-hopper-config>

**NOTE:** This file by default lives in the following folder: /etc/atomhopper/atom-server.cfg.xml

Now, lets assume I also wanted to add not just new products but also a feed with the latest **news** inside Rackspace.  My configuration could look like the following:

`http://mydomain.com/whatsnew/news/`

    <?xml version="1.0" encoding="UTF-8"?>
    <atom-hopper-config xmlns="http://atomhopper.org/atom/hopper-config/v1.0" xmlns:xsi="http://w$
        <defaults>
            <author name="Atom Hopper" />
        </defaults>

        <host domain="mydomain.com" />

        <workspace title="Whats New" resource="/whatsnew/">
            <categories-descriptor reference="workspace-categories-descriptor" />

            <feed title="New Products" resource="/products">
                <feed-source reference="hibernate-feed-source" />
                <publisher reference="hibernate-feed-publisher" />
            </feed>
            <feed title="Inside News" resource="/news">
                <feed-source reference="hibernate-feed-source" />
                <publisher reference="hibernate-feed-publisher" />
            </feed>
        </workspace>
    </atom-hopper-config>

----
## Database Configuration

The \*application-context.xml\* file also has the settings for connection pooling as well as some defaults to connect to other databases.
By default Atom Hopper is configured by default to connect to a local \[H2 Database\|http://www.h2database.com\] (the database will be created if it doesn't exist).  You can easily modify the \*application-context.xml\* file to support other databases and in fact MySQL and Postgresql databases are already in the file.&nbsp; Simply comment out the H2 section and uncomment either the MySQL or Postgresql section.  Once that is done ensure you have copied the MySQL or Postgresql JDBC driver into Apache Tomcat's *lib* folder.


Here is the default settings in the \*application-context.xml\* file with H2 enabled:

    <!-- Start H2 Config -->
    <entry key="hibernate.connection.url" value="jdbc:h2:/opt/atomhopper/atom-hopper-db" />
    <entry key="hibernate.connection.driver_class" value="org.h2.Driver" />
    <entry key="hibernate.dialect" value="org.hibernate.dialect.H2Dialect" />
    <entry key="hibernate.connection.username" value="sa" />
    <entry key="hibernate.connection.password" value="" />
    <!-- End H2 Config -->

    <!-- Start MySQL Config -->
    <!--
    <entry key="hibernate.connection.driver_class" value="com.mysql.jdbc.Driver" />
    <entry key="hibernate.dialect" value="org.hibernate.dialect.MySQL5InnoDBDialect" />
    <entry key="hibernate.connection.url" value="jdbc:mysql://localhost:8889/atomhopper?createDatabaseIfNotExist=true" />
    <entry key="hibernate.connection.username" value="root" />
    <entry key="hibernate.connection.password" value="root" />
    -->
    <!-- End MySQL Config -->

    <!-- Start PostgreSQL Config -->
    <!--
    <entry key="hibernate.connection.driver_class" value="org.postgresql.Driver" />
    <entry key="hibernate.dialect" value="org.hibernate.dialect.PostgreSQLDialect" />
    <entry key="hibernate.connection.url" value="jdbc:postgresql://localhost:5432/atomhopper" />
    <entry key="hibernate.connection.username" value="postgres" />
    <entry key="hibernate.connection.password" value="password" />
    -->
    <!-- End PostgreSQL Config -->

To enable MySQL instead, simply modify the \*application-context.xml\* file to look like the following:

    <!-- Start H2 Config -->
    <!--
    <entry key="hibernate.connection.url" value="jdbc:h2:/opt/atomhopper/atom-hopper-db" />
    <entry key="hibernate.connection.driver_class" value="org.h2.Driver" />
    <entry key="hibernate.dialect" value="org.hibernate.dialect.H2Dialect" />
    <entry key="hibernate.connection.username" value="sa" />
    <entry key="hibernate.connection.password" value="" />
    -->
    <!-- End H2 Config -->
    
    <!-- Start MySQL Config -->
    <entry key="hibernate.connection.driver_class" value="com.mysql.jdbc.Driver" />
    <entry key="hibernate.dialect" value="org.hibernate.dialect.MySQL5InnoDBDialect" />
    <entry key="hibernate.connection.url" value="jdbc:mysql://localhost:8889/atomhopper?createDatabaseIfNotExist=true" />
    <entry key="hibernate.connection.username" value="root" />
    <entry key="hibernate.connection.password" value="root" />
    <!-- End MySQL Config -->
    
    <!-- Start PostgreSQL Config -->
    <!--
    <entry key="hibernate.connection.driver_class" value="org.postgresql.Driver" />
    <entry key="hibernate.dialect" value="org.hibernate.dialect.PostgreSQLDialect" />
    <entry key="hibernate.connection.url" value="jdbc:postgresql://localhost:5432/atomhopper" />
    <entry key="hibernate.connection.username" value="postgres" />
    <entry key="hibernate.connection.password" value="password" />
    -->
    <!-- End PostgreSQL Config -->