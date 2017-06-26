**You need to be *root* superuser to install/update bgee war application !**   


Bgee webapps are located in this directory: **/var/lib/tomcat8/** (or /var/lib/tomcat7/ depending of Ubuntu version)

This directory is called TOMCAT_WEBAPPS hereafter!   


Better to look first on prod server and/or former servers to check how things are organized!


## 1) How things are organized

Usual tomcat war are (auto-)deployed in the *TOMCAT_WEBAPPS/webapps/* folder

This is a bit different for bgee (of course) !

### Default tomcat webapps

Bgee webapps are deployed (**unzipped**) in the *TOMCAT_WEBAPPS/bgee_webapps/* folder, under the name **bgee-webapp-X**!

A symlink links bgee webapps in the *TOMCAT_WEBAPPS/webapps/* folder to help clarify things in the tomcat webapps manager (explained later):
```
cd TOMCAT_WEBAPPS/webapps/
ls -l
    lrwxrwxrwx  1 root    root          30 Jun 26 14:48 bgee13 -> ../bgee_webapps/bgee-webapp-13/
    lrwxrwxrwx  1 root    root          31 Jun 26 14:48 bgee14 -> ../bgee_webapps/bgee-webapp-14/
```

### Bgee tomcat webapps

In *TOMCAT_WEBAPPS/bgee_webapps/* a **bgee-webapp-latest** symlink points to the latest bgee version!

This **bgee-webapp-latest** is used to replaced the tomcat **ROOT** webapps called by default.
```
cd TOMCAT_WEBAPPS/bgee_webapps/
ls -l
    drwxr-xr-x 8 tomcat7 tomcat7     4096 Jun 26 14:48 bgee-webapp-13/
    -rw-r--r-- 1 root    root    18421771 Feb 20  2016 bgee-webapp-13.war
    lrwxrwxrwx 1 root    root          14 Jun 26 14:53 bgee-webapp-latest -> bgee-webapp-13/
```

The file *TOMCAT_WEBAPPS/conf/Catalina/localhost/ROOT.xml* defined this replacement:
```
<?xml version="1.0" encoding="ISO-8859-1"?>
<Context docBase="**TOMCAT_WEBAPPS**/bgee_webapps/bgee-webapp-latest" reloadable="false" />
```

## 2') Update a bgee webapps

- Rename the previous *bgee-webapp-14* folder to keep track of configuration files!!!

## 2) Update or Install a new bgee webapps

- Create a *bgee-webapp-14* folder
```
mkdir TOMCAT_WEBAPPS/bgee_webapps/bgee-webapp-14
```

- If you install a new version of bgee, think to update the **bgee-webapp-latest** symlink in *TOMCAT_WEBAPPS/bgee_webapps/*
```
cd TOMCAT_WEBAPPS/bgee_webapps/
rm bgee-webapp-latest
ln -s bgee-webapp-14  bgee-webapp-latest
```

- and add a symlink in *TOMCAT_WEBAPPS/webapps/*
```
cd TOMCAT_WEBAPPS/webapps/
ln -s ../bgee_webapps/bgee-webapp-14  bgee14
```

- Go into the *TOMCAT_WEBAPPS/bgee_webapps/* folder, and copy the **bgee-webapp-14.war** file there.
- Check the **bgee-webapp-14.war** file
```
cd TOMCAT_WEBAPPS/bgee_webapps/bgee-webapp-14/
unzip -Z bgee-webapp-14.war
```
- You need now to unzip the war and to check the configuration of some files as described in part **3)**
```
cd TOMCAT_WEBAPPS/bgee_webapps/bgee-webapp-14/
unzip  bgee-webapp-14.war
```


## 3) Bgee webapps configuration

- Change owner of the **bgee-webapp-14/** folder, should be the tomcat user (tomcat8 or tomcat7) and the root group
```
cd TOMCAT_WEBAPPS/bgee_webapps/
chown -R tomcat8:root bgee-webapp-14/                        OR                    chown -R tomcat7:root bgee-webapp-14/
ls -l
               drwxr-xr-x 8 tomcat8 root        4096 May 16 15:46 bgee-webapp-14/
```
- For readability in the tomcat webapps manager, better to add bgee version, if not already done, in the **bgee-webapp-14/WEB-INF/web.xml** file:
```
<display-name>BGee: a dataBase for Gene Expression Evolution</display-name>
    should be
<display-name>BGee (v14): a dataBase for Gene Expression Evolution</display-name>
```

- Check database connection parameters in the **bgee-webapp-14/WEB-INF/classes/bgee.dao.properties** file
- Check other main parameters in the **bgee-webapp-14/WEB-INF/classes/bgee.properties** file

1.  bgee version MUST be in the __org.bgee.webapp.bgeeRootDirectory parameter__ = http://bgee.org/bgee14/
2.  bgee version MUST be in the topanat path parameters: **org.bgee.webapp.requestParametersStorageDirectory**, **org.bgee.core.topAnatRWorkingDirectory** and **org.bgee.core.topAnatResultsWritingDirectory**
3. bgee version MUST be in the FTP/download parameters. **current** must NOT be used here to simplify future updates!


## 4) Active new webapps

To active or (re-)load the webapps, it is simpler to use the tomcat webapps manager available at
- http://bioinfo.unil.ch/manager/html  for the production server
- http://altbioinfo.unil.ch/manager/html  for altbioinfo

Login/password are stored in the **TOMCAT_WEBAPPS/conf/tomcat-users.xml** file

From the interface choose the webapps you want to Reload/Recharger, usually the last one that point to **/** Path/Chemin through the bgee-webapp-latest link.

Check your changes in the application!