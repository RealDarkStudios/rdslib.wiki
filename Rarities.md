# Rarities
A custom rarity allows for the customization of an Item/Tab/Block name.

To register a new Rarity, use Rarities.Builder():
```java
public class ExampleRarities {
    public static final Rarity EXAMPLE = new Rarities.Builder()
            .name("example")
            .color(TextColor.fromRgb(RDSUtils.rgbToInt(255, 0, 0)))
            // Using .bold() as an example, there are others like .italic(), .obfuscate(), etc
            .bold()
            .build();
}
```

Assuming a ``DeferredRegister`` ITEMS, we can now register an item (or BlockItem) with that Rarity:
```java
public static final RegistryObject<Item> EXAMPLE = ITEMS.register("example",
        () -> new Item(new Item.Properties().rarity(ExampleRarities.EXAMPLE)));
```

In-game we now see this:

![image](https://github.com/RealDarkStudios/rdslib/assets/94769968/6f6f5414-c68c-4fa5-a6b1-972a3be35bac)

To apply the rarity to a tab, update your .title() call:
```java
.title(Component.literal("Example Tab").setStyle(Rarities.getStyle(ExampleRarities.EXAMPLE)))
```

In-game we now see this in the creative menu:

![image](https://github.com/RealDarkStudios/rdslib/assets/94769968/cc00ac7e-119b-400c-b20c-2aecf3b03989)

Please note this does not affect item descriptions, only in the Creative Mode Menu.

