# Dependencies
## Ubuntu 16.04
* Install the dependencies.<br>
`sudo apt-get update` <br>
`sudo apt-get install git maven openjdk-8-jdk openjfx libxext6:i386`

* Set the Java version.<br>
  * OpenJDK
    * `export JAVA_HOME="/usr/lib/jvm/java-8-openjdk-amd64"`
  * Oracle JDK
    * `export JAVA_HOME="/usr/lib/jvm/java-8-oracle"`

## Arch Linux
* Install the dependencies. Set the JAVA_HOME after installing `jdk8-openjdk`, but before installing `openjfx`.
  * git
  * jdk8-openjdk
  * java-openjfx
  * maven
  * gradle-1.8 (AUR)

* Set the Java version.
  * OpenJDK
    * `export JAVA_HOME="/usr/lib/jvm/java-8-openjdk"` <br>
  * Oracle JDK
    * `export JAVA_HOME="/usr/lib/jvm/java-8-oracle"`

## Fedora >= 26

* Install the dependencies.<br>
`sudo dnf install git java-1.8.0-openjdk java-1.8.0-openjdk-openjfx maven openjfx`

# Build


* Clone the repository from GitHub.<br>
`git clone https://github.com/PhoenicisOrg/POL-POM-5.git`

* Build Phoenicis.<br>
`cd POL-POM-5`<br>
`mvn clean package`

* Run Phoenicis.<br>
`unzip phoenicis-dist/target/phoenicis-dist.zip -d built`<br>
`./built/phoenicis-dist/phoenicis.sh`

# Troubleshooting
* `Exception in thread "main" java.lang.UnsupportedClassVersionError: org/phoenicis/javafx/JavaFXApplication : Unsupported major.minor version 52.0`: your Java version is too old, see these [instructions](https://wiki.archlinux.org/index.php/java#Switching_between_JVM) to switch to at least Java 8