This page documents the use of the module `bgee-webapp`.

## Deploy webapp on server

### Maven 

* Build the webapp and all the modules it depends on, to generate the Bgee webapp WAR file in `BGEE_APPS_HOME/bgee-webapp/target/`. To create the WAR file skipping integration tests and javadoc generation: 

```
mvn clean install -DskipTests -Dmaven.javadoc.skip=true --projects bgee-dao-api,bgee-dao-sql,bgee-core,bgee-webapp
```

* You can then deploy the WAR file through a tomcat manager, or directly in a tomcat `webapp` directory.

### Eclipse

* The Eclipse version for Java EE Developers is shipped with an embedded tomcat server. To run the webapp on this server, right click on the module `bgee-webapp`, then `Run As` > `Run on Server`. 
* This will open the webapp home page in an embedded browser, but you can access the webapp using any browser at `http:localhost:8080/`. 
* You can open a `Servers view` which will allow you to avoid the `Run on server` procedure:    
  * In the menu `Window` > `Show View` > `Servers`. In this new view you can stop and relaunch the server, without having a new browser window opening each time.
  * Often, when modifying static files, such as javascript or css files, Eclipse does not rebuild the module, and the modifications are not seen after relaunching the server. In that case, right click on the module `bgee-webapp`, `Refresh`, then launch the server.

## Module layout

controller
view
- in eclipse, js and css files will be displayed under "Deployed Resources", in the "webapp" directory.

## Bgee javascript "framework"

### requestparameters.js

### bgeeproperties.js