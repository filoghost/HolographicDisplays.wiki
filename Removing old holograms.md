Holograms have a method `getCreationTimestamp()` that returns the timestamp in milliseconds, obtained with the system method [System.currentTimeMillis()](http://docs.oracle.com/javase/7/docs/api/java/lang/System.html#currentTimeMillis()) when the object was created.

You can easily calculate the difference from the current date in milliseconds, by using `System.currentTimeMillis() - hologram.getCreationTimestamp()`.

## Example
You want to remove holograms created (by your plugin) more than 10 minutes ago. This is a method to remove a hologram if it was created more than 10 minutes before:
```java
public void deleteIfOld(Hologram hologram) {

	long tenMinutesMillis = 10 * 60 * 1000; // Ten minutes in milliseconds
	long elapsedMillis = System.currentTimeMillis() - hologram.getCreationTimestamp(); // Milliseconds elapsed from the creation of the hologram

	if (elapsedMillis > tenMinutesMillis) {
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
		for (Hologram hologram : HologramsAPI.getHolograms(plugin)) {
			deleteIfOld(hologram);
		}
	}
			
}.runTaskTimer(plugin, 60 * 20L, 60 * 20L); // Runs every 1 minute = 60 seconds = 60 * 20 ticks
```