[Holograms](https://github.com/filoghost/HolographicDisplays/blob/master/HolographicDisplays/src/com/gmail/filoghost/holograms/api/Hologram.java) and [Floating Items](https://github.com/filoghost/HolographicDisplays/blob/master/HolographicDisplays/src/com/gmail/filoghost/holograms/api/FloatingItem.java) have a method `getCreationTimestamp()` that returns the timestamp in milliseconds, obtained with the system method [System.currentTimeMillis()](http://docs.oracle.com/javase/7/docs/api/java/lang/System.html#currentTimeMillis()) when the object was created.

You can easily calculate the difference from the current date in milliseconds, and delete a hologram (it's just an example) if it was created more than 10 minutes ago:
```java
public void deleteIfOld(Hologram hologram) {
	long diff = System.currentTimeMillis() - hologram.getCreationTimestamp();

	// Ten minutes in milliseconds
	long tenMinutes = 1000 * 60 * 10;

	if (diff > tenMinutes) {
		hologram.delete();
	}
}
```

You may want to use this method in a repeating task, that examines all the holograms created by your plugin:
```java
new BukkitRunnable() {
	@Override
	public void run() {	
		for (Hologram hologram : HolographicDisplaysAPI.getHolograms(plugin)) {
			deleteIfOld(hologram);
		}
	}
			
}.runTaskTimer(plugin, 60 * 20, 60 * 20); // Runs every 60 * 20 ticks = 1 minute
```