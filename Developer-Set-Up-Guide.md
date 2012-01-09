# Developer Set-Up Guide

To get started developing on the Atom Hopper project you will need to have installed:
# Java SE JDK ([http://www.oracle.com/technetwork/java/javase/overview/index.html] \- 1.6 and up).
# Apache Maven ([http://maven.apache.org/] \- 3.0.3 in current use).
# Apache Tomcat ([http://tomcat.apache.org/] \- 7.0.21 in current use).
# Git ([http://help.github.com/]).
# IDE of your choice (Intellij, Netbeans, Eclipse, MS Word '97, etc).

*Note:* If your using Netbeans 7\+ then you don't need to install Maven or Apache Tomcat as the typical Netbeans 7 installation already comes with those.

Then make sure you have read-write access to:

# The Atom Hopper github account ([https://github.com/rackspace/atom-hopper]).
# The Version One Atom Hopper project ([https://www15.v1host.com/RACKSPCE]).
# The Atom Hopper wiki section ([https://wiki.mosso.com/display/CT/Atom+Hopper]).

Once this is all done:
# Clone the Atom Hopper project from github to a local working directory of your choice.
## For Mac users you can use the Mac Github tool ([http://mac.github.com/]).
# Open the project in your IDE, using the pom file as an external model.
# Copy the /ah-war/src/main/resources/META-INF/atom-server.cfg.xml file from the code base to /etc/atomhopper/atom-server.cfg.xml locally.
# Allow tomcat to create files specific to the project by either:
## Creating the directory /opt/atomhopper/atom-hopper-db and changing permissions to allow tomcat to write to it.
## Or changing the /ah-war/src/main/webapp/META-INF/application-context.xml file to point to a location with sufficient permissions already.&nbsp; To do this change <entry key="hibernate.connection.url" value="jdbc:h2:/opt/atomhopper/atom-hopper-db" /> to <entry key="hibernate.connection.url" value="jdbc:h2:~/atom-hopper-db" />. (TODO: Windows equivalent for this.)
# Build the project in maven, either through your IDE or CLI.
# Start tomcat with the generated war, also either through your IDE or CLI.
# Navigate to [http://localhost:8080/namespace/feed] to verify all is set up correctly.&nbsp; You should see something like:&nbsp;

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; !2011-09-20_1514.png|thumbnail!

At this point you should be ready to go\!