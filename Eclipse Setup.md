# Eclipse Setup

This section explains how to install and configure Eclipse IDE to run the Shopizer web application. Make sure you meet **[Software requirements][setup]**

- Download “*Eclipse IDE for Java EE Developers*” (We have tested the installation with Eclipse Juno distribution) <br/><br/>
Configure Eclipse IDE to run with Apache Maven <br/><br/>
- Download and install Maven plug-in
- Choose Help > Eclipse Marketplace…
- Search “Maven” in “Find” box.
- Find “Maven Integration for Eclipse WTP (Juno)”.
<br/><br/>
Compile and Build the Project
<br/><br/>
`Right-click sm-core > Configure > Convert to Maven Project`<br/>
`Right-click sm-shop > Configure > Convert to Maven Project`<br/>
`Right-click sm-core > Run As > Maven clean`<br/>
`Right-click sm-core > Run As > Maven gerate-sources`<br/>
`Right-click sm-core > Run As > Maven install`<br/>
`Right-click sm-shop > Run As > Maven clean`<br/>
`Right-click sm-shop > Run As > Maven install`<br/>

## Shopizer Configuration
Shopizer is configured out of the box with default configurations in order to be ran without having to configure anything. It is recommended to revise the default configurations for production environments.<br/>
The following section describes the configurations:

- [Database configuration](#Database configuration)
- [Email server configuration](#Search configuration)
- [Search component configuration] (#Email server configuration)
- [Content management (CMS) configuration](#CMS configuration)
- [Application configuration](#Application configurations)

## Database configuration
Shopizer currently supports and has been tested with H2 and MySQL databases.

Shopizer comes pre-configured with H2 database. H2 is an **[embedded database][h2]** configured by default to save data on files. This pre-configuration should only be used for testing and never be used in a production environment.

######Configure with H2 database:
By default H2 files are saved into your application server runtime directory. 
To change the location where the files have to be saved.
Edit `sm-shop/src/main/resources/database.properties` and edit the line <br/>
` db.jdbcUrl=jdbc\:h2\:file\:c:/SALESMANAGER;AUTOCOMMIT\=OFF;INIT\=CREATE SCHEMA IF NOT EXISTS SALESMANAGER` <br/>
Make sure the file path is a valid existing directory. In this case the configuration file will be saved in `c:\`.

######Configure with MySQL database:
Log to your MySQL as root and create schema `SALESMANAGER` <br/>
 ```xml
 mysql>CREATE DATABASE SALESMANAGER;
 mysql>GRANT USAGE, SELECT ON *.* TO @localhost IDENTIFIED BY '' with grant option;
 mysql>GRANT ALL ON SALESMANAGER.* TO @localhost;
 mysql>GRANT FILE ON *.* TO @localhost;
 mysql>FLUSH PRIVILEGES;```
 
######Note:
Database and table names are not case sensitive in Windows, and case sensitive in most varieties of Unix-Linux. Consequently MySQL which uses lower case schema and table names will not be able to see the schema and tables which are created upper case in Shopizer. If you get an exception of a table not being found and being displayed in lower case in the error message, you will have to specify this property in `My.cnf`.To resolve the issue set the `lower_case_table_names` to `1` in `My.cnf` configuration file <br/>
`lower_case_table_names=1`.

##Search configuration
Search functionality has been implemented on top of Elasticsearch (www.elasticsearch.com).
Search functionality supports 2 modes; local and remote.
Local mode is configured by default so that search server runs in the same JVM than the application server running the deployed application. This configuration is only recommended when evaluating the software or when setting up a quick deployment.
Remote mode is the recommended approach which requires running a seperate server or cluster of Elasticsearch and let the application connect to that cluster.

######- Running search in local mode:
By default Shopizer is configured to run in local mode, meaning that an embedded Elastic search server is created inside the main process which will create search indexes in the working directory of the JVM. <br/>
Edit `sm-core/src/main/resources/spring/shopizer-search.xml` and make sure the mode is local <br/>
`<property name="mode" value="local"/>`
######Running search on a seperate Elasticsearch cluster:
edit `sm-core/src/main/resources/spring/shopizer-search.xml` and make sure the mode is remote. Also specify the ip address and port of the Elasticsearch cluster <br/>

 ```xml
 <property name="mode" value="remote"/>
 <property name="clusterHost" value="127.0.0.1"/>
 <property name="clusterPort" value="9300"/>```

## Email server configuration
The email settings can be configured from the admin tool for each specific store. This section allows to create a global email server configuration that can be shared accross multiple store or can be used if individual email servers are not configured from the admin tool.<br/> 
Edit `sm-core/resources/email.properties`.
```xml
server=
port=
user=
password=```

##CMS configuration
Shopizer stores images, files and content in the underlying CMS mplementation which is built on top of JBoss Infinispan. Infinispan is a distributed persistent caching system that can store files on disk or in a database. The content is also distributed across multiple nodes when configured in a cluster.Edit `sm-core/src/main/resources/cms/infinispan_configuration.xml`. <br/>
Change the file location to the desired path. By default files will be stored in the working directory.
```xml
<property name="location" value="./infinispan/store"/>```

##Application configurations
  ######Recaptcha configuration:
  Shopizer uses Recaptcha https://www.google.com/recaptcha/intro/index.html (free) in various online forms such as customer registration form. That component requires a public and private key to be configured. Edit `sm-shop/src/main/webapp/WEB-INF/spring/appServlet/shopizer-properties.xml`.
  ```xml
 <prop key="shopizer.recapatcha_public_key">6Lc1Pe0SAAAAADQDlWbv3MYYj7lGEeCEanwC42bv</prop>
<prop key="shopizer.recapatcha_private_key">6Lc1Pe0SAAAAAFMolDugwnZN9Xe3CnapokqoQjhg</prop>```

######Populate test data:
It is possible to load test data in the initial startup, that will give an overview on how to configure an online store.Edit `sm-shop/src/main/webapp/WEB-INF/spring/appServlet/shopizer-properties.xml`.
   ```xml
   <prop key="POPULATE_TEST_DATA">false</prop>```



[setup]: https://github.com/shopizer-ecommerce/shopizer/wiki/Setup
[h2]:http://www.h2database.com