# Shopizer Setup and Installation

You can install and run Shopizer from **[source files][source-file]** which requires a build of the application before being deployed to any JEE servlet container or application server. This is the appropriate approach for deploying to a production environment.

## Installation from source files
This option let you download source files, configure, build and deploy the application to any servlet container or JEE application server. This option let you configure the software to the target database and other required sub systems. This approach should be used to run in a production environment. 

- Make sure you meet [software requirements](#Software Requirements)
- Download shopizer [source files from GitHub][source-file]
- [Configure](#Configure) your database (mandatory)
- Configure other sub systems (mandatory)
- [Build][#Build] the application
- Copy the war file to your Java application server 


## Software Requirements
- Java version 6 or 7. Not yet fully tested with Java 8 but it should work !
- A [JEE servlet container](#Application server / servlet container) or any JEE application server (see the instructions for [Apache Tomcat](#Apache Tomcat))
- [Maven](#Apache Maven installation) for building source files.

## Java version
Check if java is installed, for this open a shell or batch window.
To check if you have java installed by typing type following command <br/>
`java -version`.
<br/><br/>
To check if you can compile java code by typing <br/>
`javac`
<br/><br/>
JDK can be downloaded from following location
- **[Java 7][java7]**
- **[Java 6][java6]**


## Apache Maven installation
Download Maven from **[Maven website][maven]**.Follow the installation instructions on the Apache Maven download page 

## Application server / servlet container
 Shopizer was tested on these servlet containers and application servers
- Apache Tomcat
- Jetty
- Oracle Weblogic
- IBM Websphere

## Apache Tomcat
Shopizer was tested with Tomcat 6 and Tomcat 7 (It should run with Tomcat 8). To run Shopizer on tomcat, please follow these instructions
- [Download Apache Tomcat][tomcat]
- Follow Tomcat installation instructions.
- Increase the heap space for Windows users edit catalina.bat add `set JAVA_OPTS=-Xms1024m -Xmx1024m -XX:MaxPermSize=256m`
- Increase the heap space for Linux users edit catalina.sh add `export JAVA_OPTS="-Xms1024m -Xmx1024m -XX:MaxPermSize=256m"`
- Copy `sm-shop.war` to tomcat webapps folder.
- Start tomcat with following command

###### Mac or Linux: `/bin/startup.sh`
###### Window : `/bin/startup.bat `

Check application logs in `/logs/catalina.out`

## Build the application
With a shell or dos command cd to you unzip source directory.Run the following command (requires [Apache Maven](#Apache Maven installation) installed)

`cd shopizer` <br/>
`mvn clean`<br/>
`mvn generate-sources //only the first build to generate proxy classes` <br/>
`mvn install` <br/>

 - Rename the generated war file in /sm-shop/target from sm-shop-SNAPSHOT-*.war to sm-shop.war.
 - Copy the generated war file to your application server. (See how that can be done with [Apache Tomcat](#Apache Tomcat)) 
 
## Eclipse Setup
 Please follow **[Eclipse-Setup][eclipse-setup]** section to know how to install and configure Eclipse IDE to run the Shopizer web application


[download-binary-file]: https://github.com/shopizer-ecommerce/shopizer-binaries
[source-file]: https://github.com/shopizer-ecommerce/shopizer
[java7]:http://www.oracle.com/technetwork/java/javase/downloads/index.html 
[java6]:http://www.oracle.com/technetwork/java/javase/downloads/java-archive-downloads-javase6-419409.html
[maven]:http://maven.apache.org/download.cgi
[download-binary]: http://umeshawasthi.github.io/shopizer-documentation/images/download.png
[tomcat]:http://tomcat.apache.org
[eclipse-setup]:https://github.com/shopizer-ecommerce/shopizer/wiki/Eclipse-Setup-(for-version-2.0.1)
