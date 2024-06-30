# Create Instance
Only import all HTML+ packages:
```java
import Creadores.Program.HTMLP.*;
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
Run HTML+ code, but you must catch the exception in case of ExceptionHTMLP.
```java
try{
  eng.eval("<htmlp><head><title>Test Code</title></head><body><!--code...--></body></htmlp>");
}catch(ExceptionHTMLP e){
  e.printStackTrace();
}
```
Code Function:
```java
public Object eval(String code);

public Object eval(Reader code);

public Object eval(File code);
```
Files type .htmlp

String it is a url or code.