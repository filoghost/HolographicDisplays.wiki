# API Tutorial
This tutorial explains how to use the HolographicDisplays API to dynamically create Holograms, as you would do with normal entities. You don't have to use any NMS code.

## 1. Use the latest version
When using the API, please tell your users to use the **latest version** of HolographicDisplays, because there is no API in the older versions.

## 2. Check if the plugin is enabled
To use the API, you have to check if the plugin is enabled. You can use the following code in your onEnable() to check that the plugin is installed and is **enabled**.

```java
@Override
public void onEnable() {
	if (!Bukkit.getPluginManager().isPluginEnabled("HolographicDisplays")) {
		getLogger().severe("*** Could not find HolographicDisplays! This plugin will be disabled. ***");
		this.setEnabled(false);
	}
}
```

//TODO continue the tutorial