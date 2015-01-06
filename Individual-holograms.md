This tutorial will teach you how to make individual holograms, and show/hide them to players dynamically.

## Warning
* [**Protocol Lib**](http://dev.bukkit.org/bukkit-plugins/protocollib/) is strictly **required** for individual holograms to work.
* **Glitch**: showing a hologram to a player immediately after it has been hidden causes the player not see the hologram. This only happens in 1.8. [(How to avoid the glitch)](https://github.com/filoghost/HolographicDisplays/wiki/Individual-holograms#how-to-avoid-the-hidden-holograms-glitch)
Using showTo(player) before setVisibleByDefault(false) is preferable to avoid that glitch, and you should avoid hideTo(player) and showTo(player).


***


The primary tool is the [VisibilityManager](http://filoghost.me/HolographicDisplays/com/gmail/filoghost/holographicdisplays/api/VisibilityManager.html) of a hologram. You can retrieve it with this code:

```java
// Suppose to have a player obtained before
Hologram hologram = HologramsAPI.createHologram(player.getLocation());
VisibilityManager visiblityManager = hologram.getVisibilityManager();
```

With the VisibilityManager you can choose if all the players should see or not a hologram by default, and also set rules for individual players. By default a hologram will be visible by default to everyone. To hide a hologram to everyone except a player:
```java
visibilityManager.setVisibleByDefault(false);
visibilityManager.showTo(player);
```

Note that setting the default visibility doesn't clear all the player specific settings, this code would be valid too:
```java
visibilityManager.showTo(player);
visibilityManager.setVisibleByDefault(false);
```

Now, let's bring everything back to the default values:
```java
visibilityManager.setVisibleByDefault(true);
visibilityManager.resetVisibilityAll();
```

The second line clears all the player specific settings.


***


## How to avoid the hidden holograms glitch
