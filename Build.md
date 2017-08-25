# Ubuntu 16.04
* dependencies <br>
`sudo apt-get update` <br>
`sudo apt-get install git maven openjdk-8-jdk openjfx libxext6:i386`

* clone repository <br>
`git clone https://github.com/PhoenicisOrg/POL-POM-5`
    - or without username/password <br>
    `git clone git://github.com/PhoenicisOrg/POL-POM-5.git`

* set Java version <br>
`export JAVA_HOME="/usr/lib/jvm/java-8-openjdk-amd64"` <br>
(If you are using Oracle JDK, the home path will be /usr/lib/jvm/java-8-oracle)

* build <br>
`cd POL-POM-5` <br>
`mvn clean package`

* run <br>
You'll find the packaged version as a zip in phoenicis-dist/target. You can launch it by unzipping phoenicis-dist.zip and running `phoenicis.sh`.

# Arch (64bit)
* dependencies (set JAVA_HOME to "/usr/lib/jvm/java-8-openjdk" after installing jdk8-openjdk, but before installing openjfx) <br>
     git <br>
     maven <br>
     jdk8-openjdk <br>
     java-openjfx <br>
     gradle-1.8 (AUR)
* clone repository <br>
`git clone https://github.com/PhoenicisOrg/POL-POM-5`
    - or without username/password <br>
    `git clone git://github.com/PhoenicisOrg/POL-POM-5.git`

* set Java version <br>
`export JAVA_HOME="/usr/lib/jvm/java-8-openjdk"` <br>
(If you are using Oracle JDK, the home path will be /usr/lib/jvm/java-8-oracle)

* build <br>
`cd POL-POM-5` <br>
`mvn clean package`

* run <br>
     You'll find the packaged version as a zip in phoenicis-dist/target. You can launch it by unzipping phoenicis-dist.zip and running `phoenicis.sh`.

### Troubleshooting
* `Exception in thread "main" java.lang.UnsupportedClassVersionError: org/phoenicis/javafx/JavaFXApplication : Unsupported major.minor version 52.0`: your Java version is too old, see these [instructions](https://wiki.archlinux.org/index.php/java#Switching_between_JVM) to switch to at least Java 8