# Eclipse Setup

Version 2.0.1 is different from previous versions as it uses maven modules instead of having to take care of building each of the modules.

This section explains how to install and configure Eclipse IDE to run the Shopizer web application. Make sure you meet **[Software requirements][setup]**

- Download “*Eclipse IDE for Java EE Developers*” (We have tested the installation with Eclipse Juno distribution) <br/><br/>
Configure Eclipse IDE to run with Apache Maven <br/><br/>
- Download and install Maven plug-in
- Choose Help > Eclipse Marketplace…
- Search “Maven” in “Find” box.
- Find “Maven Integration for Eclipse WTP”.
<br/>
Compile and Build the Project
<br/>

Import shopizer project as a maven module project

For this, from eclipse Import – Maven – Existing maven project

Select shopizer and click OK

```xml

Build the project

Right-click shopizer > Run As > Maven clean
Right-click shopizer > Run As > Maven gerate-sources
Right-click shopizer > Run As > Maven install

```

