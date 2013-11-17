[Eclipse](http://www.eclipse.org) is an open source, platform independent [IDE](http://en.wikipedia.org/wiki/Integrated_development_environment).

## Installing eclipse
[Download eclipse](http://www.eclipse.org/downloads/) (Any version with Java, such as the standard or IDE for Java developers will do)
Extract the zip file to a location of your choice
Run eclipse from the extracted location

## Eclipse plugins
Eclipse supports many plugins, which can be easily downloaded and installed in the eclipse.
In order to download plugins, in the eclipse, go to help->Install new software
Press the add button and write a name of your choice, and the website from where to download the plugin, and press OK
A list with given plugins will appear in the search menu, pick the plugins you want.
(A nice plugin for eclipse, that makes the installation of other plugins easier, is the marketplace, which can be installed by copying the link http://download.eclipse.org/mpc/kepler/ to the eclipse).

## Installing and using the google plugin
The google plugin can be found at http://dl.google.com/eclipse/plugin/4.3 (see instructions above)
After the installation, you will see a google login icon on the bottom-right corner of the eclipse. Use the icon to login with your google account.

### Downloading the appropriate Java SDK
Using GAE requires the [Java SE Development Kit 7](http://www.oracle.com/technetwork/java/javase/downloads/jdk7-downloads-1880260.html).
Download the appropriate version and install it, before starting the eclipse.
### Downloading the google SDK for Java
Download the google sdk for Java [here](https://developers.google.com/appengine/downloads#Google_App_Engine_SDK_for_Java).

### Creating a new google website
Use the google icon in the upper Eclipse toolbar to create a New Web Application Project.
After the project was created (if you haven't done so at the new project dialog), go to the project properties (by right clicking the project and choosing properties)->Google->Google App Engine and add the same id as the one in your [GAE console](https://appengine.google.com/)

### Debugging the google website
In order to debug your project, click the project, and then click debug->Debug as->Web application (with the google icon beside it)
The console will display an address, for example:
INFO: Module instance default is running at http://localhost:8888/
run http://localhost:8888/ in any browser to see your website

### Deploying the project
In order to deploy the project, right click the project->Google->Deploy to app engine
Access the project at "Your project id".appspot.com

### Common issues
Common issues will be added here during the course. 
Note that it is recommended to first do a google search in order to fix and error

#### Deployment problems
* Problem : When trying to deploy the project, Getting the error "Cannot get the System Java Compiler. Please use a JDK, not a JRE"
* Solution : In the eclipse directory, open the file eclipse.ini (in notepad). Insert before -vmargs the two lines
    + -vm
    + &lt; your jdk location &gt;/bin/javaw.exe

#### Debugging problems
* Problem : The project won't run and complain that it is missing the google SDK
* Solution : right click the project->properties->google->appengine. In the SDK combobox select the SDK. If you can't select anything, click Configure SDKs->add and choose the directory where you've got the google SDK.
Note that once you added the SDK, all your projects will automatically change to the default SDK, if needed.