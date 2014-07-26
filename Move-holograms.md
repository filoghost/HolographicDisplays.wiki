Moving holograms it's really simple. Just use the `teleport(Location loc)` method, as fast as you want. Previously using the `setLocation(Location loc)` and `update()` methods was creating new entities every time, generating possible lag if used frequently.








**Example**: a hologram that follows a player above his head for 5 seconds.
```java
// Suppose that we have already a Player object called "player"
final Hologram hologram = HolographicDisplaysAPI.createHologram(plugin, player.getLocation().add(0.0, 2.0, 0.0), "Chat > Message");

new BukkitRunnable() {

	// We don't want the task to run indefinitely
	int ticksRun;

	@Override
	public void run() {
		ticksRun++;
		hologram.teleport(player.getLocation().add(0.0, 2.0, 0.0));

		if (ticksRun > 100) { // 100 ticks = 5 seconds
			hologram.delete();
			cancel();
		}
	}
}.runTaskTimer(plugin, 1, 1);
```