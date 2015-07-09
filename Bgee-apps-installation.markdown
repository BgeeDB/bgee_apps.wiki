WORK IN PROGRESS

## Environment

### Git

The Bgee application is versioned using [Git](https://git-scm.com/). Version >= 1.7.0 is recommended. 

### Java

You need to install a JDK version 7, see [JDK download page](http://www.oracle.com/technetwork/java/javase/downloads/index.html), the JDK 7 is down the page. 

The project is currently configured to be compiled in Java 7, because we have not yet installed Java 8 on all our servers. So you absolutely need a JDK 7. See Maven configuration below for more information.

### Maven

Install [Maven](http://maven.apache.org/) (any non-prehistoric version should be fine)

#### Minimal configuration

(Note: remove this step after moving to Java 8)

* Bgee is currently built using Java 7 (see Java section), so you need to define properties to indicate where your Java 7 home is on your computer (these properties are then used in the Bgee Maven configuration file, `bgee-apps-root/pom.xml`). 

* To do so, you need to edit a `settings.xml` configuration file, either in your `~/.m2` directory, or in the `MAVEN_HOME/conf` directory (e.g., `/usr/share/maven/conf`). Such a file should already exist in these directories.

* You need to edit the `<profiles>` and `<activeProfiles>` sections: 

```xml
<settings>
  ...
  <profiles>
    ...
    <profile>
      <id>bgee-compiler</id>
      <properties>
        <JAVA_1_7_HOME>/path/to/java/7/home (e.g., /Library/Java/JavaVirtualMachines/jdk1.7.0_71.jdk/Contents/Home)</JAVA_1_7_HOME>
        <JAVA_1_7_BOOTCLASSPATH>/path/to/java/7/bootclasspath (e.g., /Library/Java/JavaVirtualMachines/jdk1.7.0_71.jdk/Contents/Home/lib/*.jar)</JAVA_1_7_BOOTCLASSPATH>
      </properties>
    </profile>
  ...
  </profiles>
  ...
  <activeProfiles>
    <activeProfile>bgee-compiler</activeProfile>
    ...
  </activeProfiles>
  ...
</settings>

```

#### Advanced configuration

* You can build and use the Bgee Maven project with no further configuration, but, if you'd like to run integration tests, you need an additional configuration (note: you will still be able to run unit tests in any case; but integration tests depend on the machine environment, this is why you need to add a configuration in your `settings.xml` file).

* For these integration tests, you will need a local MySQL database running, and you need to provide the root username and password in your `settings.xml`: 

```xml
<settings>
  ...
  <profiles>
    ...
    <profile>
      <id>bgee-database-root</id>
      <properties>
        <bgee.database.root.username>rootUsername</bgee.database.root.username>
        <bgee.database.root.password>rootPassword</bgee.database.root.password>
      </properties>
    </profile>
  ...
  </profiles>
  ...
  <activeProfiles>
    <activeProfile>bgee-database-root</activeProfile>
    ...
  </activeProfiles>
  ...
</settings>

```