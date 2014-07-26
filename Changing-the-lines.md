_"hologram" is a Hologram object we've already created._

The following methods can be used to dynamically change the lines. **Always call update() after the edit**.
> * `hologram.addLine(String text)`
> * `hologram.removeLine(int index)`
> * `hologram.setLine(int index, String text)`
> * `hologram.insertLine(int beforeIndex, String text);`
> * `hologram.clearLines();`

**Notes:**
* Remember to call `hologram.update()` after changing the lines.
* Indexes start from 0, as in normal arrays.
* if you specify an invalid index, the exception ArrayOutOfBoundsException will be raised.
* "null" is a valid argument, but it's turned into an empty string ("").

 

> `String[] hologram.getLines()`
* Returns a copy of the lines of the hologram. Editing this array will have no effect on the lines of the hologram.

 

> `int hologram.getLinesLength()`
* Returns the amount of lines in the hologram.
