**You need to be *root* superuser to install/update bgee war application !**   


Bgee webapps are located in this directory: **/var/lib/tomcat8/** (or /var/lib/tomcat7/ depending of Ubuntu version)

This directory is called TOMCAT_WEBAPPS hereafter!   


Better to look first on prod server and/or former servers to check how things are organized!


## 1) How things are organized

Usual tomcat war are (auto-)deployed in the *TOMCAT_WEBAPPS/webapps/* folder

This is a bit different for bgee (of course) !

Bgee webapps are deployed (unzipped) in the *TOMCAT_WEBAPPS/bgee_webapps/* folder, under the name **bgee-webapp-X**!

A symlink links bgee webapps in the *TOMCAT_WEBAPPS/webapps/* folder to help clarify things in the tomcat webapps manager (explained later):
```
cd TOMCAT_WEBAPPS/webapps/
ls -l
    lrwxrwxrwx  1 root    root          30 Jun 26 14:48 bgee13 -> ../bgee_webapps/bgee-webapp-13/
    lrwxrwxrwx  1 root    root          31 Jun 26 14:48 bgee14 -> ../bgee_webapps/bgee-webapp-14/
```

In *TOMCAT_WEBAPPS/bgee_webapps/*  