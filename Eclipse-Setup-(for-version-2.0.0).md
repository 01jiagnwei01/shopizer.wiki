# Eclipse Setup

This section explains how to install and configure Eclipse IDE to run the Shopizer web application. Make sure you meet **[Software requirements][setup]**

- Download “*Eclipse IDE for Java EE Developers*” (We have tested the installation with Eclipse Juno distribution) <br/><br/>
Configure Eclipse IDE to run with Apache Maven <br/><br/>
- Download and install Maven plug-in
- Choose Help > Eclipse Marketplace…
- Search “Maven” in “Find” box.
- Find “Maven Integration for Eclipse WTP (Juno)”.
<br/>
Compile and Build the Project
<br/>

```xml

Right-click sm-core > Configure > Convert to Maven Project
Right-click sm-shop > Configure > Convert to Maven Project
Right-click sm-core > Run As > Maven clean
Right-click sm-core > Run As > Maven gerate-sources
Right-click sm-core > Run As > Maven install
Right-click sm-shop > Run As > Maven clean
Right-click sm-shop > Run As > Maven install 

```

