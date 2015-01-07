This tutorial will teach you how to make individual holograms, and show/hide them to players dynamically.

## Warning
* [**Protocol Lib**](http://dev.bukkit.org/bukkit-plugins/protocollib/) is strictly **required** for individual holograms to work.
* **Glitch**: showing a non-empty hologram to a player immediately after it has been hidden causes the player not see the hologram. This only happens in 1.8. [(How to avoid the glitch)](#how-to-avoid-the-hidden-holograms-glitch)

## The VisibilityManager
The primary tool for individual holograms is the [VisibilityManager](http://filoghost.me/HolographicDisplays/com/gmail/filoghost/holographicdisplays/api/VisibilityManager.html) of a hologram. You can retrieve it with this code:

```java
// Suppose to have a player obtained before
Hologram hologram = HologramsAPI.createHologram(player.getLocation());
// [...] Adding lines to the hologram, but you should do that after modifying the visibility
VisibilityManager visiblityManager = hologram.getVisibilityManager();
```

With the VisibilityManager you can choose if all the players should see or not a hologram by default, and also set rules for individual players. By default a hologram will be visible by default to everyone. 
Let's try to completely hide a hologram, for everyone:

```java
// Hide the hologram to everyone
visibilityManager.setVisibleByDefault(false);
```

Let's show it back:

```java
// Show the hologram to everyone
visibilityManager.setVisibleByDefault(true);
```

To hide a hologram to everyone except a player:

```java
visibilityManager.showTo(player);
visibilityManager.setVisibleByDefault(false);
```

Now, let's bring everything back to the default values:
```java
visibilityManager.setVisibleByDefault(true);
visibilityManager.resetVisibilityAll();
// The second line clears all the player specific settings
```

## How to avoid the hidden holograms glitch

To face this glitch that affects 1.8, you should for example:
* Use ```showTo(player)``` before ```setVisibleByDefault(false)```
* **NOT** use ```hideTo(player)``` and ```showTo(player)``` in the same moment (in the same ticks)
* Use the visibility manager **BEFORE** adding lines
* In general, do not do things that hide and then show a hologram in the same moment
