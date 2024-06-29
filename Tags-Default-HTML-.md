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
<server func json="getLogger().info">hey!</server><endline/>
</div>
</tag>

<!--Independent-->
<div id="testdiv1">
<server func json="getLogger().info">hey test!</server><endline/>
</div>

<!--With arguments works on tag and standalone-->
<div args="arg1, arg2">
<server func json="getLogger().info"><arg id="arg1"/></server><endline/>
</div>
```
