_"hologram" is a Hologram object we've already created._


Let's start by adding ten lines to the hologram:
``` java
for (int i = 1; i <= 5; i++) {
	hologram.appendTextLine(Integer.toString(i));
}
```

Let's insert an item before the first line:
``` java
hologram.insertItemLine(0, new ItemStack(Material.GRASS));
```

This is how our hologram looks like now:

![Our hologram](http://i.imgur.com/l3QesRi.jpg)

// To continue

**Notes:**
* Indexes start from 0, as in normal arrays.
* if you specify an invalid index, an **ArrayOutOfBoundsException** will be raised.