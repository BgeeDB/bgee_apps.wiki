WORK IN PROGRESS

## topAnat development

### Layout

On the Java side: 
* The `Page Controller` handling the requests related to topAnat is `org.bgee.controller.CommandTopAnat`.
* The views responsible for generating topAnat responses are: `org.bgee.view.html.HtmlTopAnatDisplay` and `org.bgee.view.json.JsonTopAnatDisplay`. 

On the javascript side: 
* the javascript code for topAnat is in `BGEE_APPS_HOME/bgee-webapp/src/main/webapp/js/topanat.js`. In Eclipse, the `js` directory appears under `Deployed Resources`.

On the css side: 
* the css code for topAnat is in `BGEE_APPS_HOME/bgee-webapp/src/main/webapp/css/topanat.css`. In Eclipse, the `css` directory appears under `Deployed Resources`.

### Development strategy

The directory `BGEE_APPS_HOME/frontend-dev/` has been created to host static HTML, javascript, and css files, before their content is integrated into the Java webapp. See for instance `BGEE_APPS_HOME/frontend-dev/index.html` for an example of a static HTML page using the actual javascript and css files of the webapp.

The HTML code should be integrated back into the Java class `org.bgee.view.html.HtmlTopAnatDisplay` when ready. The javascript code can be more easily directly integrated into `BGEE_APPS_HOME/bgee-webapp/src/main/webapp/js/topanat.js`, as well as the CSS code into `BGEE_APPS_HOME/bgee-webapp/src/main/webapp/css/topanat.css`.

This directory could also store static JSON files used to mock the responses from server to AJAX requests. 

CONTINUE, SHOW topAnat_test_AJAX_server.html

## Test server

### Access the test webapp on test server

* A test webapp has been deployed at http://altbgee.unil.ch/topanat-dev/. You need to be behind the university firewall to access it.
* The topAnat test page can be accessed at: http://altbgee.unil.ch/topanat-dev/?page=top_anat

### Deploy the test webapp on test server

You can deploy the WAR file of the webapp on the test server through its Tomcat manager: http://altbioinfo.unil.ch/manager/html/ (login/password provided elsewhere). 

* In the `Applications` table, look for a webapp with the path `/topanat-dev`. If there is one, you need to unload it (`Retirer` button in French), otherwise your new deployment will fail. **Warning: don't mess with the undeployment of a resource. This is our back-up server for Bgee ;)**
* Go to the 'upload WAR file' section (`Fichier WAR à déployer` in French). Select your WAR file, and upload it. **Warning: your WAR file must be named exactly `topanat-dev.war`**.
* Check for the presence of any error message at the top of the page (it's written small). Otherwise, that's it.



Note: on the `topAnat` branch, the project has been modified so that: i) the resources built in `BGEE_APPS_HOME/bgee-webapp/target/` (and notably, the WAR file to be deployed on the test server) are named with the prefix `topanat-dev` (instead of `bgee-webapp-${project.version}`); ii) the root directory of the website is `topanat-dev/` (instead of `/`); and iii) Eclipse deploy the webapp to the context-root `/topanat-dev` (instead of an empty context-root).

**Important**: after merging the `topAnat` branch, don't forget to restore the following values: 

* in `BGEE_APPS_HOME/bgee-webapp/.settings/org.eclipse.wst.common.component`, modify 

```xml
<property name="context-root" value="/topanat-dev"/>
```

into 

```xml
<property name="context-root" value=""/>
```

* in `BGEE_APPS_HOME/bgee-webapp/pom.xml`, modify 

```xml
<finalName>topanat-dev</finalName>
```

into 

```xml
<finalName>bgee-webapp-${project.version}</finalName>
```

* in `BGEE_APPS_HOME/bgee-webapp/src/main/resources/bgee-webapp.properties` remove the line 

```
org.bgee.webapp.bgeeRootDirectory=/topanat-dev/
```