WORK IN PROGRESS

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