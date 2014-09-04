# Shopizer Setup and Installation

Shopizer comes in **2 different distributions**:

1. A **[pre-packaged war][download-binary-file]** file ready to be deployed to any JEE servlet container or application server. This approach is perfect for a quick evaluation of the software.
2. From **[source files][source-file]** which requires a build of the application before being deployed to any JEE servlet container or application server. This is the appropriate approach for deploying to a production environment.


## Pre-packaged installation
This option let you download a pre-packaged war file (web archive) that you can deploy directly on any servlet container or JEE application server. This option will let you evaluate a full pre-built version of the software quickly. This approach should not be considered to run in a production environment.

- Make sure you meet [software requirements](#Software Requirements)
- Download shopizer [war][download-binary] file from Github
- Copy the war file to your java application server (see the instructions for [Apache Tomcat](#Apache Tomcat)) <br/><br/>
[![i1][download-binary]][download-binary-file]

## Installation from source files
This option let you download source files, configure, build and deploy the application to any servlet container or JEE application server. This option let you configure the software to the target database and other required sub systems. This approach should be used to run in a production environment. 

- Make sure you meet [software requirements](#Software Requirements)
- Download shopizer [source files from GitHub][source-file]
- [Configure](#Configure) your database (mandatory)
- Configure other sub systems (mandatory)
- [Build][#Build] the application
- Copy the war file to your Java application server 


## Software Requirements
- Java version 6 or 7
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
-  Apache Tomcat
- Jetty
- Oracle Weblogic
- IBM Websphere

## Apache Tomcat
Shopizer was tested with Tomcat 6 and Tomcat 7.To run Shopizer on tomcat, please follow these instructions
- [Download Apache Tomcat][tomcat]
- Follow tomcat installation instructions.
- Copy `sm-shop.war` to tomcat webapps folder.
- Start tomcat with following command

###### Mac or Linux: `/bin/startup.sh`
###### Window : `/bin/startup.bat `

Check application logs in `/logs/catalina.out`

## Build the application
With a shell or dos command cd to you unzip source directory.Run the following command (requires [Apache Maven](#Apache Maven installation) installed)

`cd sm-core` <br/>
`mvn clean`<br/>
`mvn generate-sources //only the first build to generate proxy classes` <br/>
`mvn install` <br/>
`cd sm-shop`<br/>
`mvn clean install`

 - Rename the generated war file in /target from sm-shop-SNAPSHOT-*.war to sm-shop.war.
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
[eclipse-setup]:https://github.com/shopizer-ecommerce/shopizer/wiki/Eclipse-Setup
