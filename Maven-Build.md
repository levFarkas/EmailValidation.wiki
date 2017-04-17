## Maven build tool beépítése

* https://maven.apache.org/download.cgi oldalról letöltjük a mavent, így már használhatjuk az mvn parancsot a parancssoron keresztül
* Beállítjuk a szükséges Maven környezeti változókat
* Létrehozunk egy egyszerű pom.xml-t
`<project xmlns="http://maven.apache.org/POM/4.0.0"`
  `xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"`
  `xsi:schemaLocation="http://maven.apache.org/POM/4.0.0`
                      `http://maven.apache.org/xsd/maven-4.0.0.xsd">`
  `<modelVersion>4.0.0</modelVersion>`
 
  `<groupId>org.codehaus.mojo</groupId>`
  `<artifactId>my-project</artifactId>`
  `<version>1.0</version>`
`</project>`

* Ezek után már futtathatóvá válik a Maven Build