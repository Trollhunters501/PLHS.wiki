To use it you can put HTML+ the .jar in the resources directory(Remember to use the HTML+ Version determined for your Java version)

## Example Maven pom.xml:

```xml
<dependency>
  <groupId>org.creadoresprogram</groupId>
  <artifactId>HTMLP</artifactId>
  <version>0.1.0</version>
  <scope>system</scope>
  <systemPath>${project.basedir}/src/main/resources/HTML+0.1.0 For Java8-11.jar</systemPath>
</dependency>
```