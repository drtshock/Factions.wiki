## Getting Started
### Setting up Maven
```        
<repository>
  <id>factions-repo</id>
  <url>http://ci.ender.zone/plugin/repository/everything/</url>
</repository>
```


```        
<dependency>
  <groupId>com.massivecraft</groupId>
  <artifactId>PlayerVaultsX</artifactId>
  <version>4.1.0</version>
  <scope>provided</scope>
</dependency>
```
### Hooking
Your **plugin.yml** should either depend or softdepend on `PlayerVaults` to make sure it always loads AFTER PlayerVaults does.
```
softdepend: [PlayerVaults]
```

```java
Plugin playervaults = getServer().getPluginManager().getPlugin("PlayerVaults");
if (playervaults != null && playervaults.isEnabled()) {
    // PlayerVaultsX was found, you can hook into it later.
}
```