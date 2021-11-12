# Prerequisites

You need:
* JDK 11
* Git
* Maven

# Instructions

```
$ git clone https://github.com/netfishers-onl/Netshot.git
$ cd netshot
$ mvn clean
$ mvn package
```

The resulting JAR, `netshot.jar` should be found under `target` folder.

# Check CVE alerts

```
$ mvn verify
```

