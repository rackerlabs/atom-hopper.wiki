# Installing Atom Hopper

You can install Atom Hopper by several methods:

* [WAR file](#WAR) (recommended)
* [Embedded version](#EMBED) (for development purposes only)
* Source Code (JAR)
* [Resource Package Manager](#RPM) (RPM)
* [Debian Package](#DEB) (DEB)

## Supported Environments ##

Atom Hopper has been tested on Apple Mac OS X, Linux Centos 6 and Ubuntu 10, 11 and 12.  

Atom Hopper does not support Microsoft Windows and there are no current plans for it to do so.

## Deployment Methods ##

<a name="WAR" />
###WAR Installation Method (Recommended)###

You may take the Atom Hopper WAR file and deploy it to an HTTP server/servlet container such as Apache Tomcat, Eclipse Jetty, Glassfish, etc.  Atom Hopper has been tested on Apache Tomcat and Eclipse Jetty.  Follow the instructions for the HTTP server/servlet container and deploy the Atom Hopper WAR file just as you would any other application.

You can get the Atom Hopper binary WAR file from this location:
[http://maven.research.rackspacecloud.com/content/repositories/releases/org/atomhopper/atomhopper/](http://maven.research.rackspacecloud.com/content/repositories/releases/org/atomhopper/atomhopper/)

The following three paths (and files) must exist with permissions to read with the account you are using to run Apache Tomcat:

1. Config file for setting up namespaces and feeds: **/etc/atomhopper/atom-server.cfg.xml**.
There's a [sample in the Atomhopper source tree](https://raw.github.com/rackerlabs/atom-hopper/master/atomhopper/src/main/resources/META-INF/atom-server.cfg.xml).
1. Config file for setting up the Hibernate data adapter: **/etc/atomhopper/application-context.xml**.
There's a [sample in the source tree](https://raw.github.com/rackerlabs/atom-hopper/master/atomhopper/src/main/webapp/META-INF/application-context.xml).
The sample uses the H2 database engine so ensure that the **/opt/atomhopper** path exists with permissions to read and write with the account you are using to run Apache Tomcat.
1. Config file for setting up the Logback properties: **/etc/atomhopper/logback.xml**.
There's a [sample in the source tree](https://raw.github.com/rackerlabs/atom-hopper/master/atomhopper/src/main/webapp/META-INF/template-logback.xml).  It configures logback to log to **/var/log/atomhopper/atomhopper-logback.log** so you'll need to ensure that that path exists with permissions to read and write with the account you are using to run Apache Tomcat.

**Note:** You can make changes to the **application-context.xml** and point to a different database (by default the Hibernate data adapter points to the H2 database.  If Atom Hopper is already running, you will need to re-start Tomcat for the changes to take effect.

<a name="EMBED" />
###Embedded Installation Method###

The embedded version of Atom Hopper is completely self-contained and requires nothing more than Oracle's JRE or the Open JDK version 1.6. Please keep in mind though that the embedded version is meant to be used to quickly get Atom Hopper up and running for development purposes.  For production environments you should use the WAR or RPM version of Atom Hopper.

If you are using a development environment like [NetBeans](http://netbeans.org) you can easily run the embedded version of Atom Hopper for debugging from within the IDE.

The AtomHopperServer.jar (this is the Jetty embedded version) currently takes the following arguments:

The first two arguments are not optional and must be set to either: **start** | **stop**

<pre><code>Example: java -jar AtomHopperServer.jar start</code></pre>

**Arguments**

<pre><code>-p (alias --port)</code></pre>
This specifies the port number that Atom Hopper will listen to for incoming requests. If the port is not set, Atom Hopper will use a default port of 8080.

<pre><code>Example: -p 8088</code></pre>
This would specify that Atom Hopper listen to port 8088 for incoming requests.

<pre><code>-s (alias --shutdown-port)</code></pre>
This is the port used to communicate a shutdown request to the Atom Hopper server. If the port is not set, Atom Hopper will use a default port of 8818.

<pre><code>Example: -s 8090</code></pre>
This would specify that Atom Hopper should listen to port 8090 for the shutdown command.

<a name="RPM" />
###RPM Installation Method###

**Note:** To build the actual RPM file you must be on a Fedora or CentOS system.  The current configuration is currently set to a custom Tomcat 7 RPM - modify the settings in the POM file as needed to suit your needs.

With this method, a single yum command installs Atom Hopper.

Required operating environment:

* A supported operating system:
        CentOS 6.0 or higher
        Fedora 15 or higher
* Java OpenJDK 1.6 (or Oracle's JRE) must be installed before running the RPM file
* Apache Tomcat 6 must be installed before running the RPM file
* If you are not using the H2 database then you need to ensure the appropriate JDBC driver is in Tomcat's **lib** folder

**Note:** Make sure to first examine the Maven POM file in the **ah-war** project. In the section where the RPM is built there are several comments you will want to read over and settings you will most likely want to change to suit your dependencies, etc.

We recommend that you stop the application server (Apache Tomcat) before installing the RPM.

Run from the command prompt:
<pre><code>$ yum localinstall ah-war-VERSION-INFO-HERE.noarch.rpm --nogpgcheck</code></pre>

After successfully completing the yum installation process you will have these files in the following locations:

Atom Hopper WAR: **/var/lib/tomcat6/webapps**

Atom Hopper H2 database: **/opt/atomhopper**

Config file for setting up namespaces and feeds: **/etc/atomhopper/atom-server.cfg.xml**

Config file for setting up the Hibernate data adapter: **/etc/atomhopper/application-context.xml**

Config file for setting up the Logback properties: **/etc/atomhopper/logback.xml**

Config file for setting up the Logback properties: **/etc/atomhopper/logback.xml** and the resulting log file will be located here: **/var/log/atomhopper/atomhopper-logback.log**

**Note:** The Atom Hopper RPM is not signed so you might need to override the warning that yum issues when attempting to install the RPM file.  Also, we rename the actual file as **ROOT.war** to simplify our deployment; you should probably change this in the Maven POM file to a name that suits you better.

<a name="DEB" />
###Debian Installation Method###

With this method, a single dpkg command installs Atom Hopper.

Required operating environment:

* A supported operating system:
        Debian 6.0
* Oracle's 1.6 JRE must be installed before running the DEB file
* Apache Tomcat 6 must be installed before running the DEB file
* If you are not using the H2 database then you need to ensure the appropriate JDBC driver is in Tomcat's **lib** folder

Run from the command prompt:
<code><pre>$ dpkg -i install ah-war-VERSION-INFO-HERE.deb</code></pre>

After successfully completing the Debian package installation process you will have these files in the following locations:

Atom Hopper WAR: **/var/lib/tomcat6/webapps**

Atom Hopper H2 database: **/opt/atomhopper**

Config file for setting up namespaces and feeds: **/etc/atomhopper/atom-server.cfg.xml**

## Web.xml Configuration ##

This section pertains to you only if Atom Hopper will NOT be the only WAR managed by Apache Tomcat. If Atom Hopper is the only WAR then you do not need to do anything.

Assuming Atom Hopper needs to have its own url-pattern mapping you will also need to set the atomhopper-url-pattern value to ensure your ATOM entry self links are correct. Below is an example of using "atom" as a url-pattern and corresponding setting for atomhopper-url-pattern.

```xml
<?xml version="1.0" encoding="UTF-8"?>

<web-app version="2.5" xmlns="http://java.sun.com/xml/ns/javaee"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xsi:schemaLocation="http://java.sun.com/xml/ns/javaee http://java.sun.com/xml/ns/javaee/web-app_2_5.xsd">
    <display-name>Atom Hopper Server</display-name>
    <description>Atom</description>

<!-- stuff omitted for brevity -->

        <!--
            Use the atomhopper-url-pattern to match the url-pattern so Atom entries
            use valid self URLs.

            Ex: <url-pattern>/atom/*</url-pattern>

            Map the above as:
            <param-name>atomhopper-url-pattern</param-name>
            <param-value></atom/param-value>

            Note: There is not need for the asterisk on the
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
</pre>
```

## Namespace and Feed Configuration

You will need to define one or more paths for your incoming and outgoing Atom based data.  As an example let's say I wanted to create an Atom feed about new product announcements at [Rackspace](http://www.rackspace.com).  I would like my URL to look like the following:

```
http://mydomain.com/whatsnew/products/
```

The **whatsnew** is the namespace and the **products** is the feed.  The corresponding atom-server.cfg.xml would look like this:

```xml
    <?xml version="1.0" encoding="UTF-8"?>
    <atom-hopper-config xmlns="http://atomhopper.org/atom/hopper-config/v1.0" xmlns:xsi="http://w$
        <defaults>
            <author name="Atom Hopper" />
        </defaults>

        <host domain="mydomain.com" scheme="http" />

        <workspace title="Whats New" resource="/whatsnew/">
            <categories-descriptor reference="workspace-categories-descriptor" />

            <feed title="New Products" resource="/products">
                <feed-source reference="hibernate-feed-source" />
                <publisher reference="hibernate-feed-publisher" />
            </feed>
        </workspace>
    </atom-hopper-config>
```

**NOTE:** The above file by default lives in the following location: **/etc/atomhopper/atom-server.cfg.xml**

Now, lets assume I also wanted to add not just new products but also a feed with the latest **news** inside Rackspace.  My configuration could look like the following:

```
http://mydomain.com/whatsnew/news/
```

```xml
    <?xml version="1.0" encoding="UTF-8"?>
    <atom-hopper-config xmlns="http://atomhopper.org/atom/hopper-config/v1.0" xmlns:xsi="http://w$
        <defaults>
            <author name="Atom Hopper" />
        </defaults>

        <host domain="mydomain.com" scheme="http" />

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
```

Perhaps though you would like a URL that looks like this:

```
http://mydomain.com/members/active/status/events/
```

The corresponding atom-server.cfg.xml would look like this:

```xml
    <?xml version="1.0" encoding="UTF-8"?>
    <atom-hopper-config xmlns="http://atomhopper.org/atom/hopper-config/v1.0" xmlns:xsi="http://w$
        <defaults>
            <author name="Atom Hopper" />
        </defaults>

        <host domain="mydomain.com" scheme="http" />

        <workspace title="Members" resource="/members/active/status/">
            <categories-descriptor reference="workspace-categories-descriptor" />

            <feed title="Events" resource="/events">
                <feed-source reference="hibernate-feed-source" />
                <publisher reference="hibernate-feed-publisher" />
            </feed>
        </workspace>
    </atom-hopper-config>
```

### Defining an archive feed

Atom Hopper can also support archive feeds according to the [RFC 5005, Feed Paging and Archiving ](http://tools.ietf.org/html/rfc5005#section-4) specification.

An archive feed requires the following configurations within ``atom-server.cfg.xml``:

* ``archived="true"`` - Declares feed as an archive feed. 
* ``<current-feed href="[URL]" />`` - Declares the "current" link URL for the corresponding feed for this archive feed.  (The corresponding feed which has the most recent events & is continually upddated).  This can either be a complete URL (E.g., http://feed.com/archive) or just the path if the feed is hosted on the same server.

Corresponding configuration file:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<atom-hopper-config xmlns="http://atomhopper.org/atom/hopper-config/v1.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://atomhopper.org/atom/hopper-config/v1.0 ./../../config/atom-hopper-config.xsd">
    <defaults>
        <author name="Atom Hopper" />
    </defaults>

    <host domain="domain.com" scheme="http" />
    <workspace title="Testing Namespce" resource="/test/">
        <defaults>
            <author name="Atom Hopper in Workspace" />
        </defaults>

        <categories-descriptor reference="workspace-categories-descriptor" />

        <feed title="Testing Feed" resource="/feed" archived="false">
            <feed-source reference="feed-source-adapter" />

            <publisher reference="net.jps.atom.adapter.InMemoryPublisher">
                <parameter name="net.jps.atom.adapter.db.show_sql" value="true" />
            </publisher>
            <archive-feed href="/archive" />
        </feed>

        <feed title="Testing Feed Archive" resource="/archive/" archived="true">
            <feed-source reference="feed-archive-adapter" />
            <current-feed href="/feed" />
        </feed>
    </workspace>
</atom-hopper-config>
```

### Referencing an archived feed from a feed

To reference an archive feed from a feed, the URL to the archive feed is declared within ``atom-server.cfg.xml``

* ``<archive-feed href="/archive" />`` - Declares the "next-archive" link URL which will exist in the last page of the feed.  This can either be a complete URL (E.g., http://feed.com/archive) or just the path if the feed is hosted on the same server.

Corresponding configuration file:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<atom-hopper-config xmlns="http://atomhopper.org/atom/hopper-config/v1.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://atomhopper.org/atom/hopper-config/v1.0 ./../../config/atom-hopper-config.xsd">
    <defaults>
        <author name="Atom Hopper" />
    </defaults>

    <host domain="domain.com" scheme="http" />
    <workspace title="Testing Namespce" resource="/test/">
        <defaults>
            <author name="Atom Hopper in Workspace" />
        </defaults>

        <categories-descriptor reference="workspace-categories-descriptor" />

        <feed title="Testing Feed" resource="/feed" archived="false">
            <feed-source reference="feed-source-adapter" />

            <publisher reference="net.jps.atom.adapter.InMemoryPublisher">
                <parameter name="net.jps.atom.adapter.db.show_sql" value="true" />
            </publisher>
            <archive-feed href="/archive" />
        </feed>

        <feed title="Testing Feed Archive" resource="/archive/" archived="true">
            <feed-source reference="feed-archive-adapter" />
            <current-feed href="/feed" />
        </feed>
    </workspace>
</atom-hopper-config>
```



## Domain and Scheme configuration

Make sure to set the domain information with the domain or IP address as well as port number where your Atom Hopper server lives.  For example, if my domain is atomhopper.org and the port is 8080 then I would need to set the following:

```
<host domain="atomhopper.org:8080" scheme="http" />
```

The **scheme** value is either: **http** or **https**.  This is how your ATOM entries self referencing links and feed links will be generated.  The reasoning for this is if you are using a load balancer and it terminates SSL and then passes on the HTTP request you might want your feed and entry links to still point to HTTPS rather than the incoming HTTP.

With HTTP:

```
<host domain="atomhopper.org:8080" scheme="http" />
```

With HTTPS:

```
<host domain="atomhopper.org:8080" scheme="https" />
```

## Database Configuration ##

The **/etc/atomhopper/application-context.xml** file also has the settings for connection pooling as well as some defaults to connect to other databases.  By default Atom Hopper is configured to connect to a local [H2 Database](http://www.h2database.com/); the database will be created if it doesn't exist.  You can easily modify the **application-context.xml** file to support other databases and in fact MySQL and Postgresql databases are already in the file. Simply comment out the H2 section and uncomment either the MySQL or Postgresql section.  Once that is done ensure you have copied the latest MySQL or Postgresql JDBC driver into Apache Tomcat's **lib** folder.

**Note:** By default we enable C3P0 for connection pooling with Hibernate.  You can disable this easily by commenting out the C3P0 section in the **application-context.xml** file.

Here are the default settings in the **/etc/atomhopper/application-context.xml** file with H2 enabled:

```xml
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
```

To enable MySQL instead, simply modify the **/etc/atomhopper/application-context.xml** file to look like the following:

```xml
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
```

**Note:** If you plan to use Postgres make sure to create an **atomhopper** database first.  Atom Hopper will create the tables for Postgres automatically once when **atomhopper** database exists.

## Logging ##

Atom Hopper uses Logback and by default looks for the **logback.xml** file in this location:

```
/etc/atomhopper/logback.xml
```

Make sure this file exists and is readable by the user running the Atom Hopper instance.  You can copy the [template-logback.xml sample template](https://raw.github.com/rackerlabs/atom-hopper/master/atomhopper/src/main/webapp/META-INF/template-logback.xml) and just change its name to: **logback.xml**

The log file will be located here: **/var/log/atomhopper/atomhopper-logback.log**

_Head on over to the [Using Atom Hopper](https://github.com/rackerlabs/atom-hopper/wiki/Using-Atom-Hopper) page now._