# Create Instance
Only import all PLHS packages:
```java
import Creadores.Program.PLHS.*;
```
And create Instance by Engine class:
```java
Engine eng = new Engine();
```
# put
## How use?

With the function you can set a custom label with Java Objects
```java
public void put(String tagname, Object objectJava);
```
Example Usage:
```java
eng.put("testTag", System.class);
```

# eval
## How use?
Run PLHS code, but you must catch the exception in case of PLHS.
```java
try{
  eng.eval("<plhs><head><title>Test Code</title></head><body><!--code...--></body></plhs>");
}catch(ExceptionPLHS e){
  e.printStackTrace();
}
```
Code Function:
```java
public Object eval(String code);

public Object eval(Reader code);

public Object eval(File code);
```
Files type .plhs

String it is a url or code.