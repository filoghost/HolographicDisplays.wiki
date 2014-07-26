[Holograms](https://github.com/filoghost/HolographicDisplays/blob/master/HolographicDisplays/src/com/gmail/filoghost/holograms/api/Hologram.java) and [Floating Items](https://github.com/filoghost/HolographicDisplays/blob/master/HolographicDisplays/src/com/gmail/filoghost/holograms/api/FloatingItem.java) have a method `getCreationTimestamp()` that returns the timestamp in milliseconds, obtained with the system method [System.currentTimeMillis()](http://docs.oracle.com/javase/7/docs/api/java/lang/System.html#currentTimeMillis()) when the object was created.

You can easily calculate the difference from the current time in milliseconds, and for example remove a hologram if it was created more than 10 minutes ago:
```java
long diff = System.currentTimeMillis() - hologram.getCreationTimestamp();

// Ten minutes in milliseconds
long tenMinutes = 1000 * 60 * 10;

if (diff > tenMinutes) {
	hologram.delete();
}
```