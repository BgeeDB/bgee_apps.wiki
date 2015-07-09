WORK IN PROGRESS

This page documents the use of the module `bgee-webapp`.

## Deploy webapp on server

### Configuration 

* You might want to edit the Bgee properties in `BGEE_APPS_HOME/bgee-webapp/src/main/resources/bgee-webapp.properties`. This would usually be done only by the Bgee team, or only if you want to deploy your own Bgee server.

* You might want to edit the Maven configuration file `BGEE_APPS_HOME/bgee-webapp/pom.xml`, notably to edit the properties `css.version` and `js.version`. This allows to automatically append a suffix to javascript and/or css files, to force update of files in client cache (this allows to change this suffix at each Bgee release). This is usually done only for official releases.

### Maven WAR file build

* Build the webapp and all the modules it depends on, to generate the Bgee webapp WAR file in `BGEE_APPS_HOME/bgee-webapp/target/`. To create the WAR file, skipping integration tests and javadoc generation: 

```
mvn clean install -DskipITs -Dmaven.javadoc.skip=true --projects bgee-dao-api,bgee-dao-sql,bgee-core,bgee-webapp
```

(If the other modules were not modified, you can only build the `bgee-webapp` module if you want)

* You can then deploy the WAR file through a tomcat manager, or directly in a tomcat `webapp` directory.

### Eclipse embedded deployment 

* The Eclipse version for Java EE Developers is shipped with an embedded tomcat server. To run the webapp on this server, right click on the module `bgee-webapp`, then `Run As` > `Run on Server`. 
* This will open the webapp home page in an embedded browser, but you can access the webapp using any browser at `http:localhost:8080/`. 
* You can open a `Servers view` which will allow you to avoid the `Run on server` procedure:    
  * In the menu `Window` > `Show View` > `Servers`. In this new view you can stop and relaunch the server, without having a new browser window opening each time.
  * Often, when modifying static files, such as javascript or css files, Eclipse does not rebuild the module, and the modifications are not seen after relaunching the server. In that case, right click on the module `bgee-webapp`, `Refresh`, then launch the server.

## Module layout

### Java layout

The Bgee applications follow a MVC pattern. The module `bgee-webapp` contains the `controller` and `view` layers, while the `model` layer is developed as a distinct API in the module `bgee-core`.

#### Controller

Frontcontroller.
A Page Controller is chosen depending on a 'page' parameter. The 'action' parameter then allows to specify the action to be performed by this controller. The 'display_type' parameter then allows to specify the view to render the data. 

#### View

The view is responsible for generating the response from server. The Bgee webapp can generate responses of several types: html, xml, json, csv/tsv. Each of these types correspond to a specific package, with a specific factory, and specific view implementations.

#### Request parameters

The class used to communicate between the `controller` and `view` layers is `org.bgee.controller.RequestParameters`. This class is responsible for extracting parameters from URLs (used in the `controller` layer), or for generating URLs based on provided parameters (mostly used in the `view` layer). 

The class `org.bgee.controller.URLParameters` defines the allowed parameters, the order in which they should be stored in URLs, their type, accepted format, max length, etc. These parameters are then used by `RequestParameters` objects to read/write parameters in URLs. 

Without demonstrating all the features of these classes, there notably exist helper getter/setter methods in the `RequestParameters` class, used to access the most common parameters. Notably: 

* `getPage`/`setPage`: get/set the 'page' parameter, allowing to specify which `Page Controller` should handle the query.
* `isTheHomePage`, `isADownloadPageCategory`, `isATopAnatPageCategory`, ...
* `getAction`/`setAction`: get/set the 'action' parameter, allowing to specify the action to be performed by the `Page Controller` handling the query.
* `isAnAjaxRequest`: allows to determine whether the request received by the server comes from an AJAX query.
* `setDisplayType`: set the 'display type' parameter, allowing to specify which view should generate the response from server. 
* `isXmlDisplayType`, `isJsonDisplayType`, `isCsvDisplayType`, `isTsvDisplayType` allows to test which 'display type' was requested, defining which view should generate the response from server. 

### Javascript layout

The javascript files are stored in `BGEE_APPS_HOME/bgee-webapp/src/main/webapp/js/`. This directory contains the Bgee javascript files, while the sub-directory `lib/` contains libraries, such as jQuery or AngularJS. In Eclipse, these files appear under `Deployed Resources` > `webapp`. 

Some files are always included in all pages, others are specific to a given type of pages (e.g., download files pages, documentation pages, topAnat pages). These javascript files to be included are defined in the HTML view layer of the Java application, by the `includeJs` method of each class implementing a HTML view.

Files always included: 

#### `common.js`

This file is responsible for loading the features needed on all pages (e.g., mouseover on header menu), and loading some prototype extensions.

It also loads two global vars: 

* `GLOBAL_PROPS`, which is a `bgeeProperties` object, allowing to retrieve Bgee specific properties (see below). This `GLOBAL_PROPS` object is notably used by `requestParameters` objects to generate URLs (see below), and allows to easily make changes impacting the whole application (e.g., cross-domain AJAX queries to a test server). 
* `CURRENT_REQUEST`, which is a `requestParameters` object, allowing to retrieve all valid parameters present in the URL at page loading (see below). This allows to retrieve the original parameters, even if the URL is modified after page loading. 

#### `requestparameters.js`

This file defines the class `requestParameters`, allowing to generate URLs, or to read parameters from URLs. This class mirrors the Java `RequestParamenters` class, and they are kept in sync for the most part. 

Notable methods: 

##### `getRequestURL`

##### `getRequestHash`

#### `bgeeproperties.js`

This file defines the class `bgeeProperties`, allowing to retrieve properties specific to the Bgee webapp. This notably defines the `host` and `path` parameters to generate URLs and perform AJAX queries. By default, they are the `host` and `path` of the webapp that generated the page, but they could be easily changed to perform queries to a different server.

#### `urlparameters.js`

This file define a var `urlParameters`, defining the allowed parameters, the order in which they should be stored in URLs, their type, accepted format, max length, etc. These parameters are then used by `requestParameters` objects to read/write parameters in URL. 

### CSS layout

- in eclipse, js and css files will be displayed under "Deployed Resources", in the "webapp" directory.

