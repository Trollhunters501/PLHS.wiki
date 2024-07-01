# Create Tags (tag, tagupdat)
Create custom labels Example

```html
<!--
You can store divs without id, textarea, java functions, Java classes, map, json, etc.
Types: global, local, const
-->
<tag type="global" name="testtag"><textarea>hello</textarea></tag>
<textarea><include><testtag/></include></textarea>

<!--or-->
<tag type="global" name="testjson"><json>
<add name="hey"/><textarea>hey</textarea>
<add name="hey3"/><textarea>hey2</textarea>
</json></tag>
<p><include><testjson json="hey"></include></p>

<!--or-->
<tag type="global" name="testmap"><map>
<textarea>hey</textarea><add/><textarea>hey2</textarea>
</map></tag>
<textarea><include><testmap/><map>0</map></include></textarea>
<!--or more-->
```

# Return (return)
This returns the divs or java functions, for example:

```html
<!--in div-->
<return/>
<!--or-->
<return divId="testdivreturned"/>
<!--or-->
<return divId="testdivreturnedarg" args="'arg1', 'arg2'"/>
<!--or-->
<return tag="nametag"/>
```

# Load HTML+ code on a web server (iframe)
Example:

```html
<iframe src="https://example.com/code.htmlp"></iframe>
```
This tag does not need an endline!

# New Class (new)
Create a Java class  Instance with an example tag:
```html
<new><TestTagJavaClass/></new>
```
See Java Tag and tag Tag

# Functions (div, calldiv, arg)
The functions and event registration is the div tag and to call functions is the calldiv examples:
```html
<!--in create Tags-->
<tag type="global" name="testdiv"><div>
...
</div>
</tag>

<!--Independent-->
<div id="testdiv1">
...
</div>

<!--With arguments works on tag and standalone-->
<div args="arg1, arg2">
<!--code...-->
<textarea><include><arg id="arg1"/></include></textarea>
</div>
```

# Strings (textarea, include)
This tag is for strings in PLHS and if you want to add text from tag use the include tag.

# Call Java in PLHS(java)
Export Java classes in a tag that you define example:
```html
<java>java.lang.System</java>
<!--or-->
<java packages>lib.by.pom.maven</java>
<!--or-->
<java src="https://example.com/test.jar">test.Java.Class</java>
```
# For(for)
This tag is the same as JavaScript's for!

Condition equals JavaScript, To establish the condition, the cond attr is necessary.

Example:
```html
<tag type="global" name="testf"><map><add><textarea>Hello!</textarea></add><add>Hello2!</add></map></tag>
<tag type="global" name="text"><textarea/></tag>
<for cond="var i in testf">
  <tagupdat name="text" logic="+="><testf/><map>i</map></tagupdat>
</for>
<!--text Returned "Hello!Hello2!"-->
```

# While(while)
In this tag you need an attr called cond and it is equal to the JS conditions and you can also use tags that you created when comparing

Example:
```html
<while cond="true">
  <!--code..-->
</while>
```

# If(if, else, elseIf)
## if
In this tag you need an attr called cond and it is equal to the JS conditions and you can also use tags that you created when comparing

Example:
```html
<tag type="global" name="test"><textarea>Hey</textarea></tag>
<if cond="test == 'Hey'">
  <textarea>Hello!</textarea>
</if>
```

## else
This tag only works within an if and the tags placed after it will be executed if it is not equal to the if or elseIf condition.

Example:
```html
<tag type="global" name="test"><textarea>Hey</textarea></tag>
<if cond="test == 'Hey'">
  <textarea>Hello!</textarea>
  <else/>
  <textarea>No hello!</textarea>
</if>
```

## elseIf
This label is in case the main if does not match, but if you want to add another if of the same variable and this label can also be placed as many times as you want, unlike else, which can only be placed Can once that if the else goes to the end if it exists.

Example:
```html
<tag type="global" name="test"><textarea>Hey</textarea></tag>
<if cond="test == 'Hey'">
  <textarea>Hello!</textarea>
  <elseIf cond="test == 'no'"/>
  <textarea>No hello!</textarea>
</if>
```

## Example all together
```html
<tag type="global" name="test"><textarea>Hey</textarea></tag>
<if cond="test == 'Hey'">
  <!--code..-->
  <elseIf cond="test == 'no'"/>
  <!--code...-->
  <else/>
  <!--code..-->
</if>
```

# Endline (endline)
This tag is used at the end of some tags (if they are the last on the line) except in (tag, tagupdat, div, for, if, switch case, trycatch, return, And everything head) Example:
```html
<server func json="getLogger().info"><textarea>hello</textarea></server><endline/>
```

# SwitchCase (switch, case, default)
How he explains it is a SwitchCase in PLHS not exists break tag, an example:
```html
<!--tag = arg-->
<switch arg="server.getName()">
  <case match="Nukkit">
    <server func json"getLogger().info"><textarea>hey</textarea></server><endline/>
  </case>
  <default>
  <server func json"getLogger().info"><textarea>no</textarea></server><endline/>
  </default>
</switch>
```

# Try catch finally (try catch, finally)
This does the same thing as a try catch or try catch finally in JS example:
```html
<try>
  <p>hey!</>
  <catch type="error"/>
  <p>error! <include><error/></include></p>
  <finally/>
  <!--code...-->
</try>
```

# Line break(br)
Just put it in a string(textarea) without putting the include tag.