Per Project - Defined in the POM itself (`pom.xml`).

#### [Maven Central Repository](https://maven.apache.org/repository/index.html)

<img src="https://maven.apache.org/repository/maven-repositories.png" width="764" height="450" alt="">

> [Maven CLI Options Reference]()

| Options | Description |
| :-- | :-- |
| `-D,--define <arg>` | Define a system property |
| `-emp,--encrypt-master-password <arg>` | Encrypt master security password |
| `-ep,--encrypt-password <arg>` | Encrypt server password |
| `-f,--file <arg>` | Force the use of an alternate POM file (or directory with pom.xml). |
| `-gs,--global-settings <arg>` | Alternate path for the global settings file |
| `-s,--settings <arg>` | Alternate path for the user settings file |
| `-v,--version` | Display version information |

```
C:\>mvn -version
Apache Maven 3.6.3 (cecedd343002696d0abb50b32b541b8a6ba2883f)
```

`install`:

```
mvn install -s "${user.home}/.m2/settings.xml" -g "${maven.home}/conf/settings.xml"
mvn install --settings "${user.home}/.m2/settings.xml" --global-settings "${maven.home}/conf/settings.xml"
```

`dependency:get`: Single file download From Central Repo to local repo:
```
C:\>mvn dependency:get -Dartifact=org.json:json:20180130

Refer to local settings file
C:\>mvn -s ${user.home}/.m2/settings.xml dependency:get -Dartifact=org.json:json:20180130

Refer to global settings file
C:\>mvn -g ${maven.home}/conf/settings.xml dependency:get -Dartifact=org.json:json:20180130
```

`install:install-file`: Manual Downloaded file, adding to local repo `${userhome}/.m2/repository` `be.elia.nxpro.NXPROB2BClient`
```
mvn install:install-file -Dfile=<path-to-file> -DgroupId=<group-id> -DartifactId=<artifact-id> -Dversion=<version> -Dpackaging=<packaging>

C:\>mvn install:install-file "-Dfile=D:/Yash/jars/ojdbc5.jar" "-DgroupId=org.json" 
    "-DartifactId=json" "-Dversion=20180130" "-Dpackaging=jar" 
```

#### [Settings Reference](https://maven.apache.org/settings.html)

The settings element in the `settings.xml` file contains elements used to define values which configure Maven execution in various ways, like the pom.xml, but should not be bundled to any specific project, or distributed to an audience. These include values such as the local repository location, alternate remote repository servers, and authentication information.

There are two locations where a settings.xml file may live: [`Maven Settings Model`](https://maven.apache.org/ref/3.8.4/maven-settings/settings.html) 

1. Global: The Maven install (global settings): `${maven.home}/conf/settings.xml`
2. Per User: A user's install (user settings): `${user.home}/.m2/settings.xml`

If both files exists, their contents gets merged, with the user-specific settings.xml being dominant.

> NOTE Eclipse: Project `Run Configuration - Preferences - User Settings - Global/User settings`.

```xml
<settings xmlns="http://maven.apache.org/SETTINGS/1.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
  xsi:schemaLocation="http://maven.apache.org/SETTINGS/1.0.0 https://maven.apache.org/xsd/settings-1.0.0.xsd">
  
  <!-- Configuring your Local Repository: /path/to/local/repo/ -->
  <localRepository>${user.home}/.m2/repository</localRepository>
  <interactiveMode>true</interactiveMode>
  <offline>false</offline>
  
  <!-- Plugin Groups -->
  <pluginGroups>
  <!-- <pluginGroup>org.mortbay.jetty</pluginGroup> -->
  <1-- <pluginGroup>org.eclipse.jetty</pluginGroup> -->
  </pluginGroups>
  
  <!-- Security and Deployment Settings: Specifies the authentication information to use when connecting to a particular server
  https://maven.apache.org/guides/mini/guide-deployment-security-settings.html -->
  <servers>
  <server>
    <id>repo1</id>
    <username>repouser</username>
    <!-- other optional elements:
    <password>my_login_password</password>
    <privateKey>/path/to/identity</privateKey> (default is ~/.ssh/id_dsa)
    <passphrase>my_key_passphrase</passphrase>
    <filePermissions>664</filePermissions>
    <directoryPermissions>775</directoryPermissions>
    <configuration></configuration>
    -->
  </server>

  <server>
    <id>deploymentRepo</id>
    <username>repouser</username>
    <password>repopwd</password>
    <filePermissions>664</filePermissions>
    <directoryPermissions>775</directoryPermissions>
  </server>
  </servers>
  
  <!-- Using Mirrors for Repositories: https://maven.apache.org/guides/mini/guide-mirror-settings.html
  * = everything
  external:* = everything not on the localhost and not file based.
  repo,repo1 = repo or repo1
  *,!repo1 = everything except repo1
  -->
  <mirrors>
    <mirror>
    <id>internal-repository</id>
    <name>Maven Repository Manager running on repo.mycompany.com</name>
    <url>http://repo.mycompany.com/proxy</url>
    <mirrorOf>external:*,!foo</mirrorOf>
    </mirror>
    
    <mirror>
      <id>mirrorId</id>
      <name>Human Readable Name for this Mirror.</name>
      <url>http://my.repository.com/repo/path</url>

      <mirrorOf>repositoryId which you want to avoid</mirrorOf>
    </mirror>

    <mirror>
    <id>planetmirror.com</id>
    <name>PlanetMirror Australia</name>
    <url>http://downloads.planetmirror.com/pub/maven2</url>
    <mirrorOf>central</mirrorOf>
    </mirror>
  </mirrors>
  
  <!-- Configuring a proxy: List of proxies which can be used on this machine to connect to the network. 
    https://maven.apache.org/guides/mini/guide-proxies.html  -->
  <proxies>
    <proxy>
    <id>myproxy</id>
    <active>true</active>
    <protocol>http</protocol>
    <host>proxy.somewhere.com</host>
    <port>8080</port>
    <username>proxyuser</username>
    <password>somepassword</password>
    <nonProxyHosts>*.google.com|*.example.com</nonProxyHosts>
    </proxy>
    <proxy>
    <active>false</active>
    <protocol>http</protocol>
    <host>127.0.0.1</host> <!-- proxy.host.net -->
    <port>8080</port>
    <username>proxyuser</username>
    <password>proxypass</password>
    <nonProxyHosts>local.net|some.host.com</nonProxyHosts>
    </proxy>
  </proxies>
  
  <profiles>
  
  <profile>
    <id>profile-1</id>
    <activation>
    <jdk>1.6</jdk>
    <activeByDefault>false</activeByDefault>
    </activation>
  
    <!-- Override the repository, pluginRepository "Central" from Maven Super POM -->
    <repositories>
    <repository>
      <id>codehausSnapshots</id>
      <name>Codehaus Snapshots</name>
      <releases>
        <enabled>false</enabled>
        <updatePolicy>always</updatePolicy>
        <checksumPolicy>warn</checksumPolicy>
      </releases>
      <snapshots>
        <enabled>true</enabled>
        <updatePolicy>never</updatePolicy>
        <checksumPolicy>fail</checksumPolicy>
      </snapshots>
      <url>http://snapshots.maven.codehaus.org/maven2/codehausSnapshots/</url>
      <layout>default</layout>
    </repository>
    </repositories>
  
    <pluginRepositories>
    <pluginRepository>
      <id>myPluginRepo</id>
      <name>My Plugins repo</name>
      <releases>
        <enabled>true</enabled>
      </releases>
      <snapshots>
        <enabled>false</enabled>
      </snapshots>
      <url>https://maven-central-eu....com/maven2/myPluginRepo/</url>
    </pluginRepository>
    </pluginRepositories>
  
  </profile>
  
  <profile>
    <id>alwaysActiveProfile</id>
    <repositories>
      <repository>
        <id>deploymentRepo</id>
        <url>http://my.repository.com/repo/path</url>
        <releases><enabled>true</enabled></releases>
      </repository>
    </repositories>

    <pluginRepositories>
      <pluginRepository>
        <id>deploymentRepo</id>
        <url>http://my.repository.com/repo/path</url>
        <releases><enabled>true</enabled></releases>
      </pluginRepository>
    </pluginRepositories>
  </profile>
  
  </profiles>

  <!-- Profiles can be activated in the Maven settings, via the <activeProfiles> section. -->
  <activeProfiles>
    <activeProfile>profile-1</activeProfile>
    <activeProfile>deploymentRepo</activeProfile>
    <activeProfile>alwaysActiveProfile</activeProfile>
    <activeProfile>anotherAlwaysActiveProfile</activeProfile>
  </activeProfiles>
</settings>

```


#### [Installing 3rd party JARs to Local Repository](https://maven.apache.org/guides/mini/guide-3rd-party-jars-local.html) `install:install-file`

To install a JAR in the local repository use the following command:
```cmd
mvn install:install-file 
  -Dfile=<path-to-file> 
  -DgroupId=<group-id> -DartifactId=<artifact-id> -Dversion=<version> -Dpackaging=<packaging>
mvn install:install-file 
  -Dfile=myApp.jar 
  -DgroupId=com.github -DartifactId=myApp -Dversion=1.0.1 -Dpackaging=jar
```


`pom.xml` point dependency to system path.

```xml
<dependency>
  <groupId>com.sample</groupId>  
  <artifactId>samplifact</artifactId>  
  <version>1.0</version> 
  <scope>system</scope>
  <systemPath>C:\DEV\myfunnylib\yourJar.jar</systemPath>
</dependency>
```