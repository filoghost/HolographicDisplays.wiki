[Holograms](https://github.com/filoghost/HolographicDisplays/blob/master/HolographicDisplays/src/com/gmail/filoghost/holograms/api/Hologram.java) and [Floating Items](https://github.com/filoghost/HolographicDisplays/blob/master/HolographicDisplays/src/com/gmail/filoghost/holograms/api/FloatingItem.java) have a method `getCreationTimestamp()` that returns the timestamp in milliseconds, obtained with the system method [System.currentTimeMillis()](http://docs.oracle.com/javase/7/docs/api/java/lang/System.html#currentTimeMillis()) when the object was created.

You can easily calculate the difference from the current date in milliseconds, by using `System.currentTimeMillis() - hologram.getCreationTimestamp()`.

 

**Example**: you want to remove holograms created (by your plugin) more than 10 minutes ago. We create a method to delete old holograms:
```java
public void deleteIfOld(Hologram hologram) {
	long diff = System.currentTimeMillis() - hologram.getCreationTimestamp();

	// Ten minutes in milliseconds
	long tenMinutes = 10 * 60 * 1000;

	if (diff > tenMinutes) {
		hologram.delete();
	}
}
```

 

Now use this method in a repeating task, that examines all the holograms created by your plugin:
```java
new BukkitRunnable() {
	@Override
	public void run() {
		// Find the holograms created by your plugin
		for (Hologram hologram : HolographicDisplaysAPI.getHolograms(plugin)) {
			deleteIfOld(hologram);
		}
	}
			
}.runTaskTimer(plugin, 60 * 20L, 60 * 20L); // Runs every 1 minute = 60 seconds = 60 * 20 ticks
```