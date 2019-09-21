# This page describes content that only exists in an untested pull request, not in FactionsUUID code. 
  
  
# Again, this page does not describe an active FactionsUUID feature.
  
  
  
  
  
  
  
  

Faction Upgrades are upgrades that a Faction can purchase or level up by paying certain amount, these upgrades are for example:
* Spawner Rate
* Exp Rate
* Crop Rate

It has been designed with extensibility in mind and has an easy to use API to hook into.

***

All of these upgrades extend [`FUpgrade`]() this is a structure class that handles all the heavy lifting; gets attributes from our configuration section, disable if need be, construct a cost map of what level costs what. This also implements _Bukkit's_ `Listener` so you can listen to information directly on that class simplifying the process by using `@EventHandler`.

> This ID will be used in storage, make it unique, don't change it
```java
public String id() { return "MY_UPGRADE" }
```
> This will be used by our commands and UI, connect it to your translation system
```java
public String translation() { return "My Upgrade" }
```
> This will be called once the defaults are built, here you should link up your custom attributes from the config, `rates`, `amplifier`, `speed`, etc...
```java
public void register() {
  for (Map.Entry<Integer, ConfigurationSection> entry : levels.entrySet()) {
    rates.put(entry.getKey(), entry.getValue().getDouble("rate", 1));
  }
}
```