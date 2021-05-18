When you registration your CustomItemStack, for default Library used default factory. Sometimes your need Custom Factory, soo

For example take your CustomItemStack (`MyItemStack`):

```java
@CustomItem(type = Material.BARRIER, customModelData = 10)
public class MyItemStack extends AbstractCustomItemStack {
    public MyItemStack(@NotNull ItemStack stack) throws IllegalArgumentException {
        super(stack);
    }
}
```

And for example you need inject Localization into constructor 


TODO