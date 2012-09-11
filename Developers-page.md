## Environment

* Language: Java 6 (development version requires Java 7 (≥7u10 on Mac)).
* IDE: whatever you like but UI is done with [NetBeans](http://netbeans.org/) (≥6.8), build is done using [maven 2](http://maven.apache.org/) (maven 3 seems to work as well).
* SCM: git (no kidding! ;-)).
* Continuous integration: [jenkins](http://jenkins-ci.org/).

## Compiling, etc.

Since google library's are not on maven repository, you need to had them by hand (they are provided in the lib directory):
```console
$ mvn install:install-file -DgroupId=com.google.gdata -DartifactId=gdata-core -Dversion=1.0 -Dpackaging=jar -DgeneratePom=true -Dfile=lib/gdata-core-1.0.jar
$ mvn install:install-file -DgroupId=com.google.gdata -DartifactId=gdata-media -Dversion=1.0 -Dpackaging=jar -DgeneratePom=true -Dfile=lib/gdata-media-1.0.jar
$ mvn install:install-file -DgroupId=com.google.gdata -DartifactId=gdata-photos -Dversion=2.0 -Dpackaging=jar -DgeneratePom=true -Dfile=lib/gdata-photos-2.0.jar
```

Otherwise regular maven commands work:
```console
$ mvn compile
$ mvn test
$ mvn install
```

Here is the maven command executed by the continuous integration server ([have a look at it](https://ci.desgrange.net/job/pwad/)):
```console
$ mvn clean install cobertura:cobertura pmd:pmd pmd:cpd findbugs:findbugs
```

The C.I. server is checking for changes every hour.

## Links

* [Embedding Jetty](http://docs.codehaus.org/display/JETTY/Embedding+Jetty)
* [GData API Proxy configuration](http://code.google.com/apis/gdata/articles/proxy_setup.html)
* [Getting started with GData Java client](http://code.google.com/apis/gdata/articles/java_client_lib.html)