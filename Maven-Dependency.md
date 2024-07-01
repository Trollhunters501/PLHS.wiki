To use it you can put PLHS the .jar in the resources directory(Remember to use the PLHS Version determined for your Java version)

## Example Maven pom.xml:

```xml
<dependency>
  <groupId>org.creadoresprogram</groupId>
  <artifactId>PLHS</artifactId>
  <version>0.1.0</version>
  <scope>system</scope>
  <systemPath>${project.basedir}/src/main/resources/PLHS-0.1.0java8-11.jar</systemPath>
</dependency>
```