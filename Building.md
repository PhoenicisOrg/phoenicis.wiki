# Ubuntu 16.04
* dependencies <br>
`sudo apt-get update` <br>
`sudo apt-get install maven openjdk-8-jdk openjfx`

* clone repository <br>
`git clone https://github.com/PlayOnLinux/POL-POM-5`

* set Java version <br>
`export JAVA_HOME="/usr/lib/jvm/java-8-openjdk-amd64"` <br>
(If you are using Oracle JDK, the home path will be /usr/lib/jvm/java-8-oracle)

* build <br>
`cd POL-POM-5` <br>
`mvn clean package`

* run <br>
You'll find the packaged version as a zip in phoenicis-dist/target. You can launch it by unzipping phoenicis-dist.zip and running PlayOnLinux.sh.

# Arch (64bit)
* dependencies (set JAVA_HOME to "/usr/lib/jvm/java-8-openjdk" after installing jdk8-openjdk, but before installing openjfx) <br>
     maven <br>
     jdk8-openjdk <br>
     java-openjfx <br>
     gradle-1.8 (AUR)
* clone repository <br>
`git clone https://github.com/PlayOnLinux/POL-POM-5`

* set Java version <br>
`export JAVA_HOME="/usr/lib/jvm/java-8-openjdk"` <br>
(If you are using Oracle JDK, the home path will be /usr/lib/jvm/java-8-oracle)

* build <br>
`cd POL-POM-5` <br>
`mvn clean package`

* run <br>
     You'll find the packaged version as a zip in phoenicis-dist/target. You can launch it by unzipping phoenicis-dist.zip and running PlayOnLinux.sh.