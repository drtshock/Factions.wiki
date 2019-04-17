Faction Upgrades are upgrades that a Faction can purchase or level up by paying certain amount, these upgrades are for example:
* Spawner Rate
* Exp Rate
* Crop Rate

It has been designed with extensibility in mind and has an easy to use API to hook into.

All of these upgrades extend [`FUpgrade`]() this is a structure class that handles all the heavy lifting; gets from our configuration section, disable if need be, construct a pay map of what level costs what. This also implements _Bukkit's_ `Listener` so you can listen to information directly on that class simplifying the process.

```java
public class MyUpgrade {

  private HashMap<Integer, Double> rateMap = new HashMap<>();

  // This is how we track your upgrade, make it unique or it might class :d
  public String id() { return "MY_UPGRADE" }
  
  // This is our user friendly way of showing your upgrade to our users
  public String translation() { return "My Upgrade" }

  // Here you should register what you want from our config, for example: How much damage I should inflict in my territory
  @Override
  protected void registerAttributes() {
    for (Map.Entry<Integer, ConfigurationSection> entry : levelConfigs.entrySet()) {
      rateMap.put(entry.getKey(), entry.getValue().getDouble("rate", 1));
    }
  }

}
```