_"hologram" is a Hologram object we've already created._


Let's start by adding ten lines to the hologram:
``` java
for (int i = 0; i < 10; i++) {
	hologram.appendTextLine(Integer.toString(i));
}
```

Let's insert an item before the first line:
``` java
	hologram.insertItemLine(0, new ItemStack(Material.GRASS));
```

// To continue

**Notes:**
* Indexes start from 0, as in normal arrays.
* if you specify an invalid index, the exception ArrayOutOfBoundsException will be raised.