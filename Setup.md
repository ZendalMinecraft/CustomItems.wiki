At this page there will be a speech about intergate `CustomItems` into your plugin.

# Plugin side 

## Dependency

Add dependecy into your project, `CustomItems` storage at CodeMC nexus, for using that you need:

### Gradle

```groovy
repositories {
    maven {
        name = 'CodeMC'
        url = 'https://repo.codemc.org/repository/maven-public/'
    }
}

dependencies {
    compileOnly 'org.zendal.customitems:CustomItems:${version}'
}
```

### Maven

```xml
<dependency>
  <groupId>org.zendal.customitems</groupId>
  <artifactId>CustomItems</artifactId>
  <version>${version}</version>
</dependency>
```
Replace `version` placeholders with actual release, you can be found that at [Release page](https://github.com/ZendalMinecraft/CustomItems/releases)

## Plugin integration (Bukkit)

First at you need update your plugin dependency at `plugin.yaml`
```yaml
name: Example
version: 1.0
main: com.example.Example
api-version: 1.18
depend:
  - CustomItems # Here
```
After that you can using `CustomItemsApi` in your Classes via simple snippet: 
```java
@Override
public void onEnable() {
    final var api = CustomItems.getApi();
    //Using...
}
```

# Server side

Download plugin from [Release page](https://github.com/ZendalMinecraft/CustomItems/releases) or [Spigot](https://www.spigotmc.org/resources/customitems.93926/) and put plugin into your `plugins` folder server.
