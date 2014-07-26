_"hologram" is a Hologram object we've already created._

**Always call `hologram.update()` after changing the lines**. List of methods (you can guess what they do):
``` java
hologram.addLine(String text)
```
``` java
hologram.removeLine(int index)
```
``` java
hologram.setLine(int index, String text)
```
``` java
hologram.insertLine(int beforeIndex, String text);
```
``` java
hologram.clearLines();
```

**Notes:**
* Remember to call `hologram.update()` after changing the lines.
* Indexes start from 0, as in normal arrays.
* if you specify an invalid index, the exception ArrayOutOfBoundsException will be raised.
* "null" is a valid argument, but it's turned into an empty string ("").

 

``` java
String[] lines = hologram.getLines()
```

* Returns a copy of the lines of the hologram. Editing this array will have no effect on the lines of the hologram.

 

``` java
int amount = hologram.getLinesLength()
```
Returns the amount of lines in the hologram.