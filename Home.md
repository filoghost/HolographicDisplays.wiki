Bukkit page: [http://dev.bukkit.org/bukkit-plugins/holographic-displays]

## API Tutorial
This tutorial explains how to use the HolographicDisplays API to dynamically create Holograms, as you would do with normal entities. You don't have to use any NMS code.


### Use the latest version
When using the API, please tell your users to use the **latest version** of HolographicDisplays, because there is no API in the older versions.


### Check if the plugin is enabled
To use the API, you have to check if the plugin is enabled. You can use the following code in your onEnable() to check that the plugin is installed and is **enabled**.


**Add a soft-dependency to your plugin.yml:**
`softdepend: [HolographicDisplays]`
_If you use `depend` in place of `softdepend` your users will see an exception at server startup if HolographicDisplays is not enabled, and your `onEnable()` will not be called._

**If HolographicDisplays is strictly required**, you can use the following code:
```java
@Override
public void onEnable() {
	
	if (!Bukkit.getPluginManager().isPluginEnabled("HolographicDisplays")) {
		getLogger().severe("*** Could not find HolographicDisplays! ***");
		getLogger().severe("*** This plugin will be disabled. ***");
		this.setEnabled(false);
		return;
	}
	
	// Rest of the code
}
```

If it's not strictly required, you can just check if the plugin is enabled, and use a field in your plugin to see if you should make calls to the API:
```java
private boolean useHolographicDisplays;

@Override
public void onEnable() {
	useHolographicDisplays = Bukkit.getPluginManager().isPluginEnabled("HolographicDisplays");
	
	// Rest of the code
}
```
