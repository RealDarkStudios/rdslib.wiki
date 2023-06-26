Armor Effects are a way to apply effects to a player depending on what armor they are wearing. 
Note that you currently can't add effects based off base game armor.

Armor Effects are **ONLY** applied when the player is wearing a full set of armor with that type.

<details open><summary><h3>v0.2.2 and below</h3></summary>

Assuming you already have a ``ArmorMaterials`` enum, you need to implement ``IArmorEffectMaterial`` instead of ``ArmorMaterial``.
Your enum will still be compatible with the ``ArmorItem`` constructor!

You will need to override ``getEffects()`` which returns a ``List<MobEffectInstance>``.

You can add a ``@Nullable List<MobEffectInstance>`` argument to your constructor.
Make sure it is nullable in case you have armor you dont want effects for!

<details><summary><h4>Example Enum</h4></summary>

```java
public enum ExampleArmorMaterials implements IArmorEffectMaterial {
    EXAMPLE("example", 30, new int[]{4, 6, 8, 4}, 17, SoundEvents.ARMOR_EQUIP_NETHERITE,
            4.0F, 0.2F, () -> Ingredient.of(ExampleItems.EXAMPLE.get()), List.of(
            new MobEffectInstance(MobEffects.FIRE_RESISTANCE, 1, 0)
    ));

    private static final int[] HEALTH_PER_SLOT = new int[]{13, 15, 16, 11};
    private final String name;
    private final int durabilityMultiplier;
    private final int[] slotProtections;
    private final int enchantmentValue;
    private final SoundEvent sound;
    private final float toughness;
    private final float knockbackResistance;
    private final LazyLoadedValue<Ingredient> repairIngredient;
    private final List<MobEffectInstance> effects;

    ExampleArmorMaterials(String pName, int pDurabilityMultiplier, int[] pSlotProtections, int pEnchantmentValue, SoundEvent pSound, float pToughness,
                          float pKnockbackResistance, Supplier<Ingredient> pRepairIngredient, @Nullable List<MobEffectInstance> pEffects) {
        this.name = pName;
        this.durabilityMultiplier = pDurabilityMultiplier;
        this.slotProtections = pSlotProtections;
        this.enchantmentValue = pEnchantmentValue;
        this.sound = pSound;
        this.toughness = pToughness;
        this.knockbackResistance = pKnockbackResistance;
        this.repairIngredient = new LazyLoadedValue<>(pRepairIngredient);
        this.effects = pEffects;
    }


    public int getDurabilityForType(ArmorItem.Type pType) {
        return HEALTH_PER_SLOT[pType.getSlot().getIndex()] * this.durabilityMultiplier;
    }

    public int getDefenseForType(ArmorItem.Type pType) {
        return this.slotProtections[pType.getSlot().getIndex()];
    }

    public int getEnchantmentValue() {
        return this.enchantmentValue;
    }

    public SoundEvent getEquipSound() {
        return this.sound;
    }

    public Ingredient getRepairIngredient() {
        return this.repairIngredient.get();
    }

    public String getName() {
        return ExampleMod.MODID + ":" + this.name;
    }

    public float getToughness() {
        return this.toughness;
    }

    public float getKnockbackResistance() {
        return this.knockbackResistance;
    }

    @Override
    public List<MobEffectInstance> getEffects() {
        return this.effects;
    }
}
```
</details>

To now use your custom effects, RDSLib adds the ``ArmorEffectItem`` class.

Assuming you have a ``DeferredRegister`` ITEMS,
```java
// IMPORTANT: Make sure only ONE of the armor pieces is an ArmorEffectItem
public static final RegistryObject<Item> EXAMPLE_HELMET = ITEMS.register("example_helmet",
        () -> new ArmorEffectItem(ExampleArmorMaterials.EXAMPLE, ArmorItem.Type.HELMET, new Item.Properties()));

public static final RegistryObject<Item> EXAMPLE_CHESTPLATE = ITEMS.register("example_chestplate",
        () -> new ArmorItem(ExampleArmorMaterials.EXAMPLE, ArmorItem.Type.CHESTPLATE, new Item.Properties()));

public static final RegistryObject<Item> EXAMPLE_LEGGINGS = ITEMS.register("example_leggings",
        () -> new ArmorItem(ExampleArmorMaterials.EXAMPLE, ArmorItem.Type.LEGGINGS, new Item.Properties()));

public static final RegistryObject<Item> EXAMPLE_BOOTS = ITEMS.register("example_boots",
        () -> new ArmorItem(ExampleArmorMaterials.EXAMPLE, ArmorItem.Type.BOOTS, new Item.Properties()));
```

We see our effect get applied in game!

![image](https://github.com/RealDarkStudios/rdslib/assets/94769968/a745b8f8-d445-4bf5-bef6-dc93f85bb511)


</details>
