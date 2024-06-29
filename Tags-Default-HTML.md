# Create Tags (tag, tagupdat)
Create custom labels Example

```html
<!--
You can store divs without id, textarea, java functions, Java classes, map, json, etc.
Types: global, local, const
-->
<tag type="global" name="testtag"><textarea>hello</textarea></tag>
<p><include><testtag/></include></p>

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