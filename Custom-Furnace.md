The custom furnace system is a collection of boilerplate classes for making, well, custom furnaces.
Currently no boilerplate classes exist for the Menu or Screen, but those are planned for v0.3.0

<details open><summary><h2>v0.2.2 and below</h2></summary>

I'm going to split this into 2 different parts because they are *mostly* seperate except for some stuff in the BlockEntity class.

<details><summary><h3>Block Impl</h3></summary>

To add the block side of things, we need 6 main classes, I will use ``ExampleFurnaceBlock``, ``ExampleFurnaceBlockEntity``, ``ExampleFurnaceMenu``, ``ExampleFurnaceScreen``, ``ExampleBlockEntities``, and ``ExampleMenuTypes``.

In v0.2.2 we don't have custom classes to make ``ExampleFurnaceMenu`` and ``ExampleFurnaceScreen``, so instead I will use an implementation based off [Masterful Mines](https://github.com/RealDarkStudios/masterful-mines/tree/v0.2.3-forge)

***

First, we'll create the Block.
Create a class called ``ExampleFurnaceBlock`` and extend ``AbstractFurnaceLikeBlock``.
You need to implement ``newBlockEntity()`` and ``getTicker()``

&nbsp;

For ``newBlockEntity()``, you can return a new instance of your BlockEntity (we will create this class in a moment):
```java
@Nullable
@Override
public BlockEntity newBlockEntity(BlockPos pPos, BlockState pState) {
    return new ExampleFurnaceBlockEntity(pPos, pState);
}
```
&nbsp;

For ``getTicker()``, you can return ``createTickerHelper()`` and pass in the required arguments:
```java
@Nullable
@Override
public <T extends BlockEntity> BlockEntityTicker<T> getTicker(Level pLevel, BlockState pState, BlockEntityType<T> pBlockEntityType) {
    return createTickerHelper(pBlockEntityType, ExampleBlockEntities.EXAMPLE_FURNACE.get(), ExampleFurnaceBlockEntity::tick);
}
```

<details><summary><h4>ExampleFurnaceBlock.java</h4></summary>

```java
public class ExampleFurnaceBlock extends AbstractFurnaceLikeBlock {
    public ExampleFurnaceBlock(BlockBehaviour.Properties pProperties) {
        super(pProperties);
    }

    @Nullable
    @Override
    public BlockEntity newBlockEntity(BlockPos pPos, BlockState pState) {
        return new ExampleFurnaceBlockEntity(pPos, pState);
    }

    @Nullable
    @Override
    public <T extends BlockEntity> BlockEntityTicker<T> getTicker(Level pLevel, BlockState pState, BlockEntityType<T> pBlockEntityType) {
        return createTickerHelper(pBlockEntityType, ExampleBlockEntities.EXAMPLE_FURNACE.get(), ExampleFurnaceBlockEntity::tick);
    }
}
```
</details>

***

Next, we will register this in our ``ExampleBlocks`` class.
```java
public static final RegistryObject<Block> EXAMPLE_FURNACE = registerBlock("example_furnace",
        () -> new ExampleFurnaceBlock(BlockBehaviour.Properties.copy(Blocks.FURNACE)),
        new Item.Properties());
```

<details><summary><h4>ExampleBlocks.java</h4></summary>

```java
public class ExampleBlocks {
    public static final DeferredRegister<Block> BLOCKS = DeferredRegister.create(ForgeRegistries.BLOCKS, ExampleMod.MODID);

    public static final RegistryObject<Block> EXAMPLE_FURNACE = registerBlock("example_furnace",
            () -> new ExampleFurnaceBlock(BlockBehaviour.Properties.copy(Blocks.FURNACE)),
            new Item.Properties());

    private static <T extends Block> RegistryObject<T> registerBlock(String pName, Supplier<T> pBlock, Item.Properties pProperties) {
        RegistryObject<T> toReturn = BLOCKS.register(pName, pBlock);
        registerBlockItem(pName, toReturn, pProperties);
        return toReturn;
    }

    private static <T extends Block> RegistryObject<Item> registerBlockItem(String pName, RegistryObject<T> pBlock, Item.Properties pProperties) {
        return ExampleItems.ITEMS.register(pName, () -> new BlockItem(pBlock.get(), pProperties));
    }

    public static void register(IEventBus eventBus) {
        BLOCKS.register(eventBus);
    }
}
```
</details>

***

Next, we will create the BlockEntity. 
Create a class called ``ExampleFurnaceBlockEntity`` and extend ``AbstractFurnaceLikeBlockEntity``.
You need to implement ``getDisplayName()`` and ``createMenu()``

Make sure you import this class in ``ExampleFurnaceBlock``

&nbsp;

For ``getDisplayName()``, you need to return a component with the name of your furnace (this would also work with [Rarities](rarities)).
```java
@Override
public Component getDisplayName() {
    return Component.translatable("container.example_furnace");
}
```
&nbsp;

For ``createMenu()``, you should return a new instance of your Menu.
```java
@Nullable
@Override
public AbstractContainerMenu createMenu(int id, Inventory inventory, Player player) {
    return new ExampleFurnaceMenu(id, inventory, this, this.data);
}
```
&nbsp;

**The constructor needs to be changed too**. You only should be passing in a ``BlockPos`` and ``BlockState``.
You should be passing the extra arguments only in the super.
```java
public ExampleFurnaceBlockEntity(BlockPos pos, BlockState state) {
    super(ExampleBlockEntities.EXAMPLE_FURNACE.get(), pos, state, recipeType);
}
```

<details><summary><h4>ExampleFurnaceBlockEntity.java</h4></summary>

```java
public class ExampleFurnaceBlockEntity extends AbstractFurnaceLikeBlockEntity {
    public static final RecipeType<ExampleFurnaceRecipe> recipeType = ExampleFurnaceRecipe.Type.INSTANCE;

    public ExampleFurnaceBlockEntity(BlockPos pos, BlockState state) {
        super(ExampleBlockEntities.EXAMPLE_FURNACE.get(), pos, state, recipeType);
    }

    @Override
    public Component getDisplayName() {
        return Component.translatable("container.example_furnace");
    }

    @Nullable
    @Override
    public AbstractContainerMenu createMenu(int id, Inventory inventory, Player player) {
        return new ExampleFurnaceMenu(id, inventory, this, this.data);
    }
}
```
</details>

***

Next, we will create the ``ExampleBlockEntities`` class.
This class needs a ``DeferredRegister<BlockEntityType<?>>`` called something like ``BLOCK_ENTITIES``

Don't forget to register this in your main mod class and import it in ``ExampleFurnaceBlock`` and ``ExampleFurnaceBlockEntity``!

&nbsp;

Registration:
```java
public static final RegistryObject<BlockEntityType<ExampleFurnaceBlockEntity>> EXAMPLE_FURNACE = BLOCK_ENTITIES.register("example_furnace",
        () -> BlockEntityType.Builder.of(ExampleFurnaceBlockEntity::new, ExampleBlocks.EXAMPLE_FURNACE.get()).build(null));
```

<details><summary><h4>ExampleBlockEntities.java</h4></summary>

```java
public class ExampleBlockEntities {
    public static final DeferredRegister<BlockEntityType<?>> BLOCK_ENTITIES = DeferredRegister.create(ForgeRegistries.BLOCK_ENTITY_TYPES, ExampleMod.MODID);

    public static final RegistryObject<BlockEntityType<ExampleFurnaceBlockEntity>> EXAMPLE_FURNACE = BLOCK_ENTITIES.register("example_furnace",
            () -> BlockEntityType.Builder.of(ExampleFurnaceBlockEntity::new, ExampleBlocks.EXAMPLE_FURNACE.get()).build(null));

    public static void register(IEventBus eventBus) {
        BLOCK_ENTITIES.register(eventBus);
    }
}
```
</details>

***

We will now be getting to the stuff which has no boilerplate code (as I kind of forgot to make the classes).
Create a new class called ``ExampleFurnaceMenu`` under a new ``screen`` package and extend ``AbstractContainerMenu``.

&nbsp;

First, create three new fields, ``blockEntity``, ``level``, and ``data``.
```java
public final ExampleFurnaceBlockEntity blockEntity;
private final Level level;
private final ContainerData data;
```
&nbsp;

Next, we need two different constructors. One which takes in an ``int``, ``Inventory``, and a ``FriendlyByteBuf``
```java
public ExampleFurnaceMenu(int id, Inventory inv, FriendlyByteBuf extraData) {
    this(id, inv, inv.player.level().getBlockEntity(extraData.readBlockPos()), new SimpleContainerData(4));
}
```
&nbsp;

And the other one should take in an ``int``, ``Inventory``, ``BlockEntity`` and ``ContainerData``
```java
public ExampleFurnaceMenu(int id, Inventory inv, BlockEntity entity, ContainerData data) {
    super(ExampleMenuTypes.EXAMPLE_FURNACE_MENU.get(), id);
    checkContainerSize(inv, 3);
    this.blockEntity = (ExampleFurnaceBlockEntity) entity;
    this.level = inv.player.level();
    this.data = data;
    addPlayerInventory(inv);
    addPlayerHotbar(inv);
    this.blockEntity.getCapability(ForgeCapabilities.ITEM_HANDLER).ifPresent(handler -> {
        this.addSlot(new SlotItemHandler(handler, 0, 56, 17));
        this.addSlot(new FuelSlot(handler, 1, 56, 53));
        this.addSlot(new FurnaceOutputSlot(handler, inv.player, this, 2, 116, 35));
    });
    addDataSlots(data);
}
```
&nbsp;

Let's break down the constructor.

``checkContainerSize(inv, 3)`` makes sure that the ``inv`` size is 3 (the number of slots we have)

```java
this.blockEntity = (ExampleFurnaceBlockEntity) entity;
this.level = inv.player.level();
this.data = data;
```
This sets the variables we use later.

``addPlayerInventory()`` and ``addPlayerHotbar()`` are self-explanatory.

```java
this.blockEntity.getCapability(ForgeCapabilities.ITEM_HANDLER).ifPresent(handler -> {
    this.addSlot(new SlotItemHandler(handler, 0, 56, 17));
    this.addSlot(new FuelSlot(handler, 1, 56, 53));
    this.addSlot(new FurnaceOutputSlot(handler, inv.player, this, 2, 116, 35));
});
```
This adds the actual slots we can put stuff into, however you may find you dont have the ``FuelSlot`` or ``FurnaceOutputSlot``.
In that case, make a new package under ``screen`` called ``slot`` and create those classes.

<details><summary><h4>FuelSlot.java</h4></summary>

```java
public class FuelSlot extends SlotItemHandler {

    public FuelSlot(IItemHandler itemHandler, int index, int xPosition, int yPosition) {
        super(itemHandler, index, xPosition, yPosition);
    }

    @Override
    public boolean mayPlace(ItemStack pStack) {
        return isFuel(pStack) || isBucket(pStack);
    }

    public int getMaxStackSize(ItemStack pStack) {
        return isBucket(pStack) ? 1 : super.getMaxStackSize(pStack);
    }

    public static boolean isBucket(ItemStack pStack) {
        return pStack.is(Items.BUCKET);
    }

    public boolean isFuel(ItemStack pStack) {
        return ForgeHooks.getBurnTime(pStack, ExampleFurnaceRecipe.Type.INSTANCE) > 0;
    }
}
```
</details>
<details><summary><h4>FurnaceOutputSlot.java</h4></summary>

```java
public class FurnaceOutputSlot extends SlotItemHandler {
    private final Player player;
    private int removeCount;
    private final ExampleFurnaceMenu menu;

    public FurnaceOutputSlot(IItemHandler itemHandler, Player pPlayer, ExampleFurnaceMenu pMenu, int index, int xPosition, int yPosition) {
        super(itemHandler, index, xPosition, yPosition);
        this.player = pPlayer;
        this.menu = pMenu;
    }

    @Override
    public ItemStack remove(int pAmount) {
        if (this.hasItem()) {
            this.removeCount += Math.min(pAmount, this.getItem().getCount());
        }

        return super.remove(pAmount);
    }

    @Override
    public void onTake(Player pPlayer, ItemStack pStack) {
        this.checkTakeAchievements(pStack);
        super.onTake(pPlayer, pStack);
    }

    @Override
    protected void onQuickCraft(ItemStack pStack, int pAmount) {
        this.removeCount += pAmount;
        this.checkTakeAchievements(pStack);
    }

    @Override
    public boolean mayPlace(@NotNull ItemStack stack) {
        return false;
    }

    // Handles giving player experience when they take out items
    
    @Override
    protected void checkTakeAchievements(ItemStack pStack) {
        pStack.onCraftedBy(this.player.level(), this.player, this.removeCount);
        Player player = this.player;
        if (player instanceof ServerPlayer serverplayer) {
            BlockEntity entity = menu.blockEntity;
            if (entity instanceof ExampleFurnaceBlockEntity blockEntity) {
                blockEntity.awardUsedRecipesAndPopExperience(serverplayer);
            }
        }

        this.removeCount = 0;
        ForgeEventFactory.firePlayerSmeltedEvent(this.player, pStack);
    }
}
```
</details>

&nbsp;

``addDataSlots()`` is used for other things, but is important to call anyways.

&nbsp;

Next we will add some functions we will use in the screen.

First we will add two methods that return a ``boolean``, called ``isCooking()`` and ``isLit()``
```java
public boolean isCooking() {
    return data.get(0) > 0; // Gets the cookingProgress as defined in AbstractFurnaceLikeBlockEntity
}

public boolean isLit() {
    return data.get(2) > 0; // Gets the litProgress as defined in AbstractFurnaceLikeBlockEntity
}
```
&nbsp;

Next, add two methods that return an ``int``, called ``getCookingProgress()`` and ``getLitProgress()``
```java
public int getCookingProgress() {
    return data.get(0);
}

public int getLitProgress() {
    return data.get(1);
}
```
&nbsp;

Next, we will add some methods to get the scaled progress used by the screen for the progress arrow and the fuel indicator.
```java
private int getScaledCookingProgress() {
    int progress = this.data.get(0);
    int maxProgress = this.data.get(1);  // Max Progress
    int progressArrowSize = 22; // This is the height in pixels of your arrow
    return maxProgress != 0 && progress != 0 ? progress * progressArrowSize / maxProgress : 0;
}

// Sometimes getScaledCookingProgress() goes past the side, so I use this method to limit it between 0 and 22.
public int getFixedScaledCookingProgress() {
    int progress = this.data.get(0);
    int maxProgress = this.data.get(1);  // Max Progress
    int scaledProgress = getScaledCookingProgress();
    return scaledProgress > maxProgress ? scaledProgress % maxProgress : scaledProgress;
}

public int getScaledLitProgress() {
    int progress = this.data.get(2);
    int maxProgress = this.data.get(3);  // Max Progress
    int progressArrowSize = 14; // This is the height in pixels of your arrow
    return maxProgress != 0 && progress != 0 ? progress * progressArrowSize / maxProgress : 0;
}
```
&nbsp;

Next, we will be adding some boilerplate for really any menu you would make.
Just know all it does it assign numbers to the slots in the player inventory and our block entity. This is **necessary**

```java
// CREDIT GOES TO: diesieben07 | https://github.com/diesieben07/SevenCommons
// must assign a slot number to each of the slots used by the GUI.
// For this container, we can see both the tile inventory's slots as well as the player inventory slots and the hotbar.
// Each time we add a Slot to the container, it automatically increases the slotIndex, which means
//  0 - 8 = hotbar slots (which will map to the InventoryPlayer slot numbers 0 - 8)
//  9 - 35 = player inventory slots (which map to the InventoryPlayer slot numbers 9 - 35)
//  36 - 44 = TileInventory slots, which map to our TileEntity slot numbers 0 - 8)
private static final int HOTBAR_SLOT_COUNT = 9;
private static final int PLAYER_INVENTORY_ROW_COUNT = 3;
private static final int PLAYER_INVENTORY_COLUMN_COUNT = 9;
private static final int PLAYER_INVENTORY_SLOT_COUNT = PLAYER_INVENTORY_COLUMN_COUNT * PLAYER_INVENTORY_ROW_COUNT;
private static final int VANILLA_SLOT_COUNT = HOTBAR_SLOT_COUNT + PLAYER_INVENTORY_SLOT_COUNT;
private static final int VANILLA_FIRST_SLOT_INDEX = 0;
private static final int TE_INVENTORY_FIRST_SLOT_INDEX = VANILLA_FIRST_SLOT_INDEX + VANILLA_SLOT_COUNT;
// THIS YOU HAVE TO DEFINE!
private static final int TE_INVENTORY_SLOT_COUNT = 3;  // must be the number of slots you have!

@Override
public ItemStack quickMoveStack(Player pPlayer, int pIndex) {
    Slot sourceSlot = slots.get(pIndex);
    if (sourceSlot == null || !sourceSlot.hasItem()) return ItemStack.EMPTY;  //EMPTY_ITEM
    ItemStack sourceStack = sourceSlot.getItem();
    ItemStack copyOfSourceStack = sourceStack.copy();
    // Check if the slot clicked is one of the vanilla container slots
    if (pIndex < VANILLA_FIRST_SLOT_INDEX + VANILLA_SLOT_COUNT) {
        // This is a vanilla container slot so merge the stack into the tile inventory
        if (canSmelt(sourceStack)) {
            if (!moveItemStackTo(sourceStack, TE_INVENTORY_FIRST_SLOT_INDEX, TE_INVENTORY_FIRST_SLOT_INDEX + 1, false)) {
                return ItemStack.EMPTY;  // EMPTY_ITEM
            }
        } else if (isFuel(sourceStack)) {
            if (!moveItemStackTo(sourceStack, TE_INVENTORY_FIRST_SLOT_INDEX + 1, TE_INVENTORY_FIRST_SLOT_INDEX + 2, false)) {
                return ItemStack.EMPTY;  // EMPTY_ITEM
            }
        } else if (pIndex >= VANILLA_FIRST_SLOT_INDEX + HOTBAR_SLOT_COUNT) {
            if (!this.moveItemStackTo(sourceStack, VANILLA_FIRST_SLOT_INDEX, VANILLA_FIRST_SLOT_INDEX + HOTBAR_SLOT_COUNT, false)) {
                return ItemStack.EMPTY;
            }
        } else if (pIndex >= VANILLA_FIRST_SLOT_INDEX && !this.moveItemStackTo(sourceStack, VANILLA_FIRST_SLOT_INDEX + HOTBAR_SLOT_COUNT, VANILLA_SLOT_COUNT + TE_INVENTORY_SLOT_COUNT - 1, false)) {
            return ItemStack.EMPTY;
        }
    } else if (pIndex < TE_INVENTORY_FIRST_SLOT_INDEX + TE_INVENTORY_SLOT_COUNT) {
        // This is a TE slot so merge the stack into the players inventory
        if (!moveItemStackTo(sourceStack, VANILLA_FIRST_SLOT_INDEX, VANILLA_FIRST_SLOT_INDEX + VANILLA_SLOT_COUNT, false)) {
            return ItemStack.EMPTY;
        }
    } else {
        System.out.println("Invalid slotIndex:" + pIndex);
        return ItemStack.EMPTY;
    }
    // If stack size == 0 (the entire stack was moved) set slot contents to null
    if (sourceStack.getCount() == 0) {
        sourceSlot.set(ItemStack.EMPTY);
    } else {
        sourceSlot.setChanged();
    }
    sourceSlot.onTake(pPlayer, sourceStack);
    return copyOfSourceStack;
}

protected boolean canSmelt(ItemStack pStack) {
    return this.level.getRecipeManager().getRecipeFor((RecipeType<AbstractFurnaceLikeRecipe>)this.recipeType, new SimpleContainer(pStack), this.level).isPresent();
}

protected boolean isFuel(ItemStack pStack) {
    return ForgeHooks.getBurnTime(pStack, this.recipeType) > 0;
}

private void addPlayerInventory(Inventory playerInventory) {
    for (int i = 0; i < 3; ++i) {
        for (int l = 0; l < 9; ++l) {
            this.addSlot(new Slot(playerInventory, l + i * 9 + 9, 8 + l * 18, 84 + i * 18));
        }
    }
}

private void addPlayerHotbar(Inventory playerInventory) {
    for (int i = 0; i < 9; ++i) {
        this.addSlot(new Slot(playerInventory, i, 8 + i * 18, 142));
    }
}
```
&nbsp;

Finally, we will be adding the stillValid() method. This just makes sure that the menu can still be opened and whatnot.
```java
@Override
public boolean stillValid(Player player) {
    return stillValid(ContainerLevelAccess.create(level, blockEntity.getBlockPos()), player, ExampleBlocks.EXAMPLE_FURNACE.get());
}
```

<details><summary><h4>ExampleFurnaceMenu.java</h4></summary>

```java
public class ExampleFurnaceMenu extends AbstractContainerMenu {
    public final ExampleFurnaceBlockEntity blockEntity;
    private final Level level;
    private final ContainerData data;


    public ExampleFurnaceMenu(int id, Inventory inv, FriendlyByteBuf extraData) {
        this(id, inv, inv.player.level().getBlockEntity(extraData.readBlockPos()), new SimpleContainerData(4));
    }

    public ExampleFurnaceMenu(int id, Inventory inv, BlockEntity entity, ContainerData data) {
        super(ExampleMenuTypes.EXAMPLE_FURNACE_MENU.get(), id);
        checkContainerSize(inv, 3);
        this.blockEntity = (ExampleFurnaceBlockEntity) entity;
        this.level = inv.player.level();
        this.data = data;

        addPlayerInventory(inv);
        addPlayerHotbar(inv);

        this.blockEntity.getCapability(ForgeCapabilities.ITEM_HANDLER).ifPresent(handler -> {
            this.addSlot(new SlotItemHandler(handler, 0, 56, 17));
            this.addSlot(new FuelSlot(handler, 1, 56, 53));
            this.addSlot(new FurnaceOutputSlot(handler, inv.player, this, 2, 116, 35));
        });

        addDataSlots(data);
    }

    public boolean isCooking() {
        return data.get(0) > 0; // Gets the cookingProgress as defined in AbstractFurnaceLikeBlockEntity
    }

    public boolean isLit() {
        return data.get(2) > 0; // Gets the litProgress as defined in AbstractFurnaceLikeBlockEntity
    }

    public int getCookingProgress() {
        return data.get(0);
    }

    public int getLitProgress() {
        return data.get(1);
    }

    private int getScaledCookingProgress() {
        int progress = this.data.get(0);
        int maxProgress = this.data.get(1);  // Max Progress
        int progressArrowSize = 22; // This is the height in pixels of your arrow

        return maxProgress != 0 && progress != 0 ? progress * progressArrowSize / maxProgress : 0;
    }

    public int getFixedScaledCookingProgress() {
        int progress = this.data.get(0);
        int maxProgress = this.data.get(1);  // Max Progress
        int scaledProgress = getScaledCookingProgress();

        return scaledProgress > maxProgress ? scaledProgress % maxProgress : scaledProgress;
    }

    public int getScaledLitProgress() {
        int progress = this.data.get(2);
        int maxProgress = this.data.get(3);  // Max Progress
        int progressArrowSize = 14; // This is the height in pixels of your arrow

        return maxProgress != 0 && progress != 0 ? progress * progressArrowSize / maxProgress : 0;
    }

    // CREDIT GOES TO: diesieben07 | https://github.com/diesieben07/SevenCommons
    // must assign a slot number to each of the slots used by the GUI.
    // For this container, we can see both the tile inventory's slots as well as the player inventory slots and the hotbar.
    // Each time we add a Slot to the container, it automatically increases the slotIndex, which means
    //  0 - 8 = hotbar slots (which will map to the InventoryPlayer slot numbers 0 - 8)
    //  9 - 35 = player inventory slots (which map to the InventoryPlayer slot numbers 9 - 35)
    //  36 - 44 = TileInventory slots, which map to our TileEntity slot numbers 0 - 8)
    private static final int HOTBAR_SLOT_COUNT = 9;
    private static final int PLAYER_INVENTORY_ROW_COUNT = 3;
    private static final int PLAYER_INVENTORY_COLUMN_COUNT = 9;
    private static final int PLAYER_INVENTORY_SLOT_COUNT = PLAYER_INVENTORY_COLUMN_COUNT * PLAYER_INVENTORY_ROW_COUNT;
    private static final int VANILLA_SLOT_COUNT = HOTBAR_SLOT_COUNT + PLAYER_INVENTORY_SLOT_COUNT;
    private static final int VANILLA_FIRST_SLOT_INDEX = 0;
    private static final int TE_INVENTORY_FIRST_SLOT_INDEX = VANILLA_FIRST_SLOT_INDEX + VANILLA_SLOT_COUNT;

    // THIS YOU HAVE TO DEFINE!
    private static final int TE_INVENTORY_SLOT_COUNT = 3;  // must be the number of slots you have!

        @Override
    public ItemStack quickMoveStack(Player pPlayer, int pIndex) {
        Slot sourceSlot = slots.get(pIndex);
        if (sourceSlot == null || !sourceSlot.hasItem()) return ItemStack.EMPTY;  //EMPTY_ITEM
        ItemStack sourceStack = sourceSlot.getItem();
        ItemStack copyOfSourceStack = sourceStack.copy();

        // Check if the slot clicked is one of the vanilla container slots
        if (pIndex < VANILLA_FIRST_SLOT_INDEX + VANILLA_SLOT_COUNT) {
            // This is a vanilla container slot so merge the stack into the tile inventory
            if (canSmelt(sourceStack)) {
                if (!moveItemStackTo(sourceStack, TE_INVENTORY_FIRST_SLOT_INDEX, TE_INVENTORY_FIRST_SLOT_INDEX + 1, false)) {
                    return ItemStack.EMPTY;  // EMPTY_ITEM
                }
            } else if (isFuel(sourceStack)) {
                if (!moveItemStackTo(sourceStack, TE_INVENTORY_FIRST_SLOT_INDEX + 1, TE_INVENTORY_FIRST_SLOT_INDEX + 2, false)) {
                    return ItemStack.EMPTY;  // EMPTY_ITEM
                }
            } else if (pIndex >= VANILLA_FIRST_SLOT_INDEX + HOTBAR_SLOT_COUNT) {
                if (!this.moveItemStackTo(sourceStack, VANILLA_FIRST_SLOT_INDEX, VANILLA_FIRST_SLOT_INDEX + HOTBAR_SLOT_COUNT, false)) {
                    return ItemStack.EMPTY;
                }
            } else if (pIndex >= VANILLA_FIRST_SLOT_INDEX && !this.moveItemStackTo(sourceStack, VANILLA_FIRST_SLOT_INDEX + HOTBAR_SLOT_COUNT, VANILLA_SLOT_COUNT + TE_INVENTORY_SLOT_COUNT - 1, false)) {
                return ItemStack.EMPTY;
            }
        } else if (pIndex < TE_INVENTORY_FIRST_SLOT_INDEX + TE_INVENTORY_SLOT_COUNT) {
            // This is a TE slot so merge the stack into the players inventory
            if (!moveItemStackTo(sourceStack, VANILLA_FIRST_SLOT_INDEX, VANILLA_FIRST_SLOT_INDEX + VANILLA_SLOT_COUNT, false)) {
                return ItemStack.EMPTY;
            }
        } else {
            System.out.println("Invalid slotIndex:" + pIndex);
            return ItemStack.EMPTY;
        }
        // If stack size == 0 (the entire stack was moved) set slot contents to null
        if (sourceStack.getCount() == 0) {
            sourceSlot.set(ItemStack.EMPTY);
        } else {
            sourceSlot.setChanged();
        }
        sourceSlot.onTake(pPlayer, sourceStack);
        return copyOfSourceStack;
    }

    protected boolean canSmelt(ItemStack pStack) {
        return this.level.getRecipeManager().getRecipeFor((RecipeType<AbstractFurnaceLikeRecipe>)this.recipeType, new SimpleContainer(pStack), this.level).isPresent();
    }

    protected boolean isFuel(ItemStack pStack) {
        return ForgeHooks.getBurnTime(pStack, this.recipeType) > 0;
    }

    private void addPlayerInventory(Inventory playerInventory) {
        for (int i = 0; i < 3; ++i) {
            for (int l = 0; l < 9; ++l) {
                this.addSlot(new Slot(playerInventory, l + i * 9 + 9, 8 + l * 18, 84 + i * 18));
            }
        }
    }

    private void addPlayerHotbar(Inventory playerInventory) {
        for (int i = 0; i < 9; ++i) {
            this.addSlot(new Slot(playerInventory, i, 8 + i * 18, 142));
        }
    }

    @Override
    public boolean stillValid(Player player) {
        return stillValid(ContainerLevelAccess.create(level, blockEntity.getBlockPos()), player, ExampleBlocks.EXAMPLE_FURNACE.get());
    }
}
```
</details>

***

Next, we will make the screen.
Create a new class called ``ExampleFurnaceScreen`` and extend ``AbstractContainerScreen<ExampleFurnaceMenu>``

&nbsp;

First, define a new ``ResourceLocation`` called TEXTURE
```java
private static final ResourceLocation TEXTURE = new ResourceLocation(ExampleMod.MODID,"textures/gui/example_furnace_gui.png");
```
An example of a texture (and the one i'll be using) is:

![example_furnace_gui](https://github.com/RealDarkStudios/rdslib/assets/94769968/44791ebf-4243-422f-a8c1-bbdef71dae0a)

_**Note that this texture must be 256x256 and it must be in your assets under that file path.**_

&nbsp;

Next, override ``renderBg()``.
We need to do a number of things here.

First, we need to set the RenderSystem correctly.
```java
RenderSystem.setShader(GameRenderer::getPositionTexShader);
RenderSystem.setShaderColor(1.0F, 1.0F, 1.0F, 1.0F);
RenderSystem.setShaderTexture(0, TEXTURE);
```

Then, we'll define some useful variables, ``x`` and ``y`` which correspond to the top left of our texture.
```java
int x = (width - imageWidth) / 2;
int y = (height - imageHeight) / 2;
```

Then, we'll render the Texture onto the screen.
```java
pGuiGraphics.blit(TEXTURE, x, y, 0, 0, imageWidth, imageHeight);
```
The ``blit()`` method's parameters are the texture to draw, x pos of where to draw, y pos of where to draw, x pos to copy from, y pos to copy from, width, height.

Next, we will render the progress and fuel indicators.
```java
if (this.menu.isLit()) {
    int k = this.menu.getScaledLitProgress();
    pGuiGraphics.blit(TEXTURE, x + 57, y + 36 + 13 - k, 176, 12 - k, 14, k);
}

if (this.menu.isCooking()) {
    int l = this.menu.getFixedScaledCookingProgress();
    pGuiGraphics.blit(TEXTURE, x + 79, y + 34, 176, 14, menu.getFixedScaledCookingProgress(), 17);
}
```
You may need to tweak some of the values, specifically the second and third ones to get the slots lined up just right.

&nbsp;

Finally, we will just override the ``render()`` method
```java
@Override
public void render(GuiGraphics pGuiGraphics, int mouseX, int mouseY, float delta) {
    renderBackground(pGuiGraphics);
    super.render(pGuiGraphics, mouseX, mouseY, delta);
    renderTooltip(pGuiGraphics, mouseX, mouseY);
}
```

<details><summary><h4>ExampleFurnaceScreen.java</h4></summary>

```java
public class ExampleFurnaceScreen extends AbstractContainerScreen<ExampleFurnaceMenu> {
    private static final ResourceLocation TEXTURE = new ResourceLocation(ExampleMod.MODID,"textures/gui/example_furnace_gui.png");

    public ExampleFurnaceScreen(ExampleFurnaceMenu pMenu, Inventory pPlayerInventory, Component pTitle) {
        super(pMenu, pPlayerInventory, pTitle);
    }

    // blit(TEXTURE, draw @ x, draw @ y, copy @ x, copy @ y, x size, y size)
    @Override
    protected void renderBg(GuiGraphics pGuiGraphics, float pPartialTick, int pMouseX, int pMouseY) {
        RenderSystem.setShader(GameRenderer::getPositionTexShader);
        RenderSystem.setShaderColor(1.0F, 1.0F, 1.0F, 1.0F);
        RenderSystem.setShaderTexture(0, TEXTURE);

        int x = (width - imageWidth) / 2;
        int y = (height - imageHeight) / 2;

        pGuiGraphics.blit(TEXTURE, x, y, 0, 0, imageWidth, imageHeight);

        if (this.menu.isLit()) {
            int k = this.menu.getScaledLitProgress();
            pGuiGraphics.blit(TEXTURE, x + 57, y + 36 + 13 - k, 176, 12 - k, 14, k);
        }

        if (this.menu.isCooking()) {
            int l = this.menu.getFixedScaledCookingProgress();
            pGuiGraphics.blit(TEXTURE, x + 79, y + 34, 176, 14, menu.getFixedScaledCookingProgress(), 17);
        }
    }


    @Override
    public void render(GuiGraphics pGuiGraphics, int mouseX, int mouseY, float delta) {
        renderBackground(pGuiGraphics);
        super.render(pGuiGraphics, mouseX, mouseY, delta);
        renderTooltip(pGuiGraphics, mouseX, mouseY);
    }
}
```
</details>

***

Next, we will create the ``ExampleMenuTypes`` class.
This class needs a ``DeferredRegister<MenuType<?>>`` called something like ``MENUS``

Don't forget to register this in your main mod class and import it in ``ExampleFurnaceMenu``!

&nbsp;

Registration:
```java
public static final RegistryObject<MenuType<ExampleFurnaceMenu>> EXAMPLE_FURNACE_MENU =
        registerMenuType(ExampleFurnaceMenu::new, "example_furnace_menu");

private static <T extends AbstractContainerMenu> RegistryObject<MenuType<T>> registerMenuType(IContainerFactory<T> factory, String name) {
    return MENUS.register(name, () -> IForgeMenuType.create(factory));
}
```

<details><summary><h4>ExampleMenuTypes.java</h4></summary>

```java
public class ExampleMenuTypes {
    public static final DeferredRegister<MenuType<?>> MENUS = DeferredRegister.create(ForgeRegistries.MENU_TYPES, ExampleMod.MODID);

    public static final RegistryObject<MenuType<ExampleFurnaceMenu>> EXAMPLE_FURNACE_MENU =
            registerMenuType(ExampleFurnaceMenu::new, "example_furnace_menu");

    private static <T extends AbstractContainerMenu> RegistryObject<MenuType<T>> registerMenuType(IContainerFactory<T> factory, String name) {
        return MENUS.register(name, () -> IForgeMenuType.create(factory));
    }

    public static void register(IEventBus eventBus) {
        MENUS.register(eventBus);
    }
}
```
</details>

***

One last step, we need to register the screen to the menu in your ``onClientSetup()`` or similar method in you main class
```java
MenuScreens.register(ExampleMenuTypes.EXAMPLE_FURNACE_MENU.get(), ExampleFurnaceScreen::new);
```

</details>

***

<details><summary><h3>Recipe Impl</h3></summary>

To add the recipe side, we will need 2 classes (3 if you're using datagen). I will use ``ExampleFurnaceRecipe``, ``ExampleRecipes``, and ``ExampleFurnaceRecipeBuilder`` for datagen. 

RDSLib also has custom furnace integration for JEI and EMI. [Jump To](#integration)

&nbsp;

Let's start with the Recipe. Create a new package, ``recipe`` and add ``ExampleFurnaceRecipe`` which extends ``AbstractFurnaceLikeRecipe``.
You will need to implement the ``getSerializer()`` method.

For ``getSerializer()`` we want to return an instance of our serializer (created in just a moment) (**DO NOT import anything!**)
```java
public RecipeSerializer<?> getSerializer() {
    return Serializer.INSTANCE;
}
```
&nbsp;

Next we will make our ``Type`` class which is an **inner class**. We need to implement ``RecipeType<ExampleFurnaceRecipe>``
```java
public static class Type implements RecipeType<ExampleFurnaceRecipe> {
    private Type() {
    }

    public static final Type INSTANCE = new Type();
    public static final String ID = "example_furnace";
}
```
&nbsp;

Finally, we will make our ``Serializer`` class, which again is an **inner class** which implements ``RecipeSerializer<ExampleFurnaceRecipe>``. This class mainly provides how Minecraft should read recipe files with our type, and how to write them (for datagen)
```java
public static class Serializer implements RecipeSerializer<ExampleFurnaceRecipe> {
    public static final Serializer INSTANCE = new Serializer();
    public static final ResourceLocation ID = new ResourceLocation(ExampleMod.MODID, "example_furnace");
    private final int defaultCookingTime = 100;

    public ExampleFurnaceRecipe fromJson(ResourceLocation pRecipeId, JsonObject pJson) {
        String s = GsonHelper.getAsString(pJson, "group", "");
        JsonElement jsonelement = (JsonElement)(GsonHelper.isArrayNode(pJson, "ingredient") ? GsonHelper.getAsJsonArray(pJson, "ingredient") : GsonHelper.getAsJsonObject(pJson, "ingredient"));
        Ingredient ingredient = Ingredient.fromJson(jsonelement);
        //Forge: Check if primitive string to keep vanilla or a object which can contain a count field.
        if (!pJson.has("result")) throw new com.google.gson.JsonSyntaxException("Missing result, expected to find a string or object");
        ItemStack itemstack;
        if (pJson.get("result").isJsonObject()) itemstack = ShapedRecipe.itemStackFromJson(GsonHelper.getAsJsonObject(pJson, "result"));
        else {
            String s1 = GsonHelper.getAsString(pJson, "result");
            ResourceLocation resourcelocation = new ResourceLocation(s1);
            itemstack = new ItemStack(BuiltInRegistries.ITEM.getOptional(resourcelocation).orElseThrow(() -> {
                return new IllegalStateException("Item: " + s1 + " does not exist");
            }));
        }
        float f = GsonHelper.getAsFloat(pJson, "experience", 0.0F);
        int i = GsonHelper.getAsInt(pJson, "cookingtime", this.defaultCookingTime);
        return new ExampleFurnaceRecipe(pRecipeId, s, ingredient, itemstack, f, i);
    }

    public ExampleFurnaceRecipe fromNetwork(ResourceLocation pRecipeId, FriendlyByteBuf pBuffer) {
        String s = pBuffer.readUtf();
        Ingredient ingredient = Ingredient.fromNetwork(pBuffer);
        ItemStack itemstack = pBuffer.readItem();
        float f = pBuffer.readFloat();
        int i = pBuffer.readVarInt();
        return new ExampleFurnaceRecipe(pRecipeId, s, ingredient, itemstack, f, i);
    }

    public void toNetwork(FriendlyByteBuf pBuffer, ExampleFurnaceRecipe pRecipe) {
        pBuffer.writeUtf(pRecipe.group);
        pRecipe.ingredient.toNetwork(pBuffer);
        pBuffer.writeItem(pRecipe.result);
        pBuffer.writeFloat(pRecipe.experience);
        pBuffer.writeVarInt(pRecipe.cookingTime);
    }
}
```

<details><summary><h4>ExampleFurnaceRecipe.java</h4></summary>

```java
public class ExampleFurnaceRecipe extends AbstractFurnaceLikeRecipe {
    public ExampleFurnaceRecipe(ResourceLocation pId, String pGroup, Ingredient pIngredient, ItemStack pResult, float pExperience, int pCookingTime) {
        super(pId, Type.INSTANCE, pGroup, pIngredient, pResult, pExperience, pCookingTime);
    }

    public RecipeSerializer<?> getSerializer() {
        return Serializer.INSTANCE;
    }

    public static class Type implements RecipeType<ExampleFurnaceRecipe> {
        private Type() {
        }

        public static final Type INSTANCE = new Type();
        public static final String ID = "example_furnace";
    }


    public static class Serializer implements RecipeSerializer<ExampleFurnaceRecipe> {
        public static final Serializer INSTANCE = new Serializer();
        public static final ResourceLocation ID = new ResourceLocation(ExampleMod.MODID, "example_furnace");
        private final int defaultCookingTime = 100;

        public ExampleFurnaceRecipe fromJson(ResourceLocation pRecipeId, JsonObject pJson) {
            String s = GsonHelper.getAsString(pJson, "group", "");
            JsonElement jsonelement = (JsonElement)(GsonHelper.isArrayNode(pJson, "ingredient") ? GsonHelper.getAsJsonArray(pJson, "ingredient") : GsonHelper.getAsJsonObject(pJson, "ingredient"));
            Ingredient ingredient = Ingredient.fromJson(jsonelement);
            //Forge: Check if primitive string to keep vanilla or a object which can contain a count field.
            if (!pJson.has("result")) throw new com.google.gson.JsonSyntaxException("Missing result, expected to find a string or object");
            ItemStack itemstack;
            if (pJson.get("result").isJsonObject()) itemstack = ShapedRecipe.itemStackFromJson(GsonHelper.getAsJsonObject(pJson, "result"));
            else {
                String s1 = GsonHelper.getAsString(pJson, "result");
                ResourceLocation resourcelocation = new ResourceLocation(s1);
                itemstack = new ItemStack(BuiltInRegistries.ITEM.getOptional(resourcelocation).orElseThrow(() -> {
                    return new IllegalStateException("Item: " + s1 + " does not exist");
                }));
            }
            float f = GsonHelper.getAsFloat(pJson, "experience", 0.0F);
            int i = GsonHelper.getAsInt(pJson, "cookingtime", this.defaultCookingTime);
            return new ExampleFurnaceRecipe(pRecipeId, s, ingredient, itemstack, f, i);
        }

        public ExampleFurnaceRecipe fromNetwork(ResourceLocation pRecipeId, FriendlyByteBuf pBuffer) {
            String s = pBuffer.readUtf();
            Ingredient ingredient = Ingredient.fromNetwork(pBuffer);
            ItemStack itemstack = pBuffer.readItem();
            float f = pBuffer.readFloat();
            int i = pBuffer.readVarInt();
            return new ExampleFurnaceRecipe(pRecipeId, s, ingredient, itemstack, f, i);
        }

        public void toNetwork(FriendlyByteBuf pBuffer, ExampleFurnaceRecipe pRecipe) {
            pBuffer.writeUtf(pRecipe.group);
            pRecipe.ingredient.toNetwork(pBuffer);
            pBuffer.writeItem(pRecipe.result);
            pBuffer.writeFloat(pRecipe.experience);
            pBuffer.writeVarInt(pRecipe.cookingTime);
        }
    }
}
```
</details>

***

Next, we will create the ``ExampleRecipes`` class.
This class needs a ``DeferredRegister<RecipeSerialzier<?>>`` called something like ``SERIALIZERS``

Don't forget to register this in your main mod class!

&nbsp;

Registration:
```java
public static final RegistryObject<RecipeSerializer<ExampleFurnaceRecipe>> EXAMPLE_SMELTING = SERIALIZERS.register("example_smelting",
        () -> ExampleFurnaceRecipe.Serializer.INSTANCE);
```

<details><summary><h4>ExampleRecipes.java</h4></summary>

```java
public class ExampleRecipes {
    public static final DeferredRegister<RecipeSerializer<?>> SERIALIZERS = DeferredRegister.create(ForgeRegistries.RECIPE_SERIALIZERS, ExampleMod.MODID);

    public static final RegistryObject<RecipeSerializer<ExampleFurnaceRecipe>> EXAMPLE_SMELTING = SERIALIZERS.register("example_smelting",
            () -> ExampleFurnaceRecipe.Serializer.INSTANCE);

    public static void register(IEventBus eventBus) {
        SERIALIZERS.register(eventBus);
    }
}
```
</details>

***

Next we will make the RecipeBuilder for datagen.
Create a new class called ``ExampleFurnaceRecipeBuilder``

First, we will define a few fields used for the recipe.
```java
private final RecipeCategory category;
private final Item result;
private final Ingredient ingredient;
private final float experience;
private final int cookingTime;
private final Advancement.Builder advancement = Advancement.Builder.advancement();
@Nullable
private String group;
private final RecipeSerializer<? extends Recipe> serializer;
```

Next, we will make a private constructor, and take in a ``RecipeCategory``, ``ItemLike``, ``Ingredient``, ``float``, ``int``, and ``RecipeSerializer<? extends Recipe>``
```java
private ExampleFurnaceRecipeBuilder(RecipeCategory pCategory, ItemLike pResult, Ingredient pIngredient, float pExperience, int pCookingTime, RecipeSerializer<? extends Recipe> pSerializer) {
    this.category = pCategory;
    this.result = pResult.asItem();
    this.ingredient = pIngredient;
    this.experience = pExperience;
    this.cookingTime = pCookingTime;
    this.serializer = pSerializer;
}
```

Next we will define a furnace-specific recipe method. This is to mimic how you would register a normal smelting recipe.
```java
public static ExampleFurnaceRecipeBuilder exampleSmelting(RecipeCategory pCategory, Ingredient pIngredient, ItemLike pResult, float pExperience, int pCookingTime) {
    return new ExampleFurnaceRecipeBuilder(pCategory, pResult, pIngredient, pExperience, pCookingTime, ExampleRecipes.EXAMPLE_SMELTING.get());
}
```

Finally, we will add some boilerplate classes for unlocking and the recipe group, saving, etc.
```java
public ExampleFurnaceRecipeBuilder unlockedBy(String pCriterionName, CriterionTriggerInstance pCriterionTrigger) {
    this.advancement.addCriterion(pCriterionName, pCriterionTrigger);
    return this;
}

public ExampleFurnaceRecipeBuilder group(@Nullable String pGroupName) {
    this.group = pGroupName;
    return this;
}

public Item getResult() {
    return this.result;
}

public void save(Consumer<FinishedRecipe> pFinishedRecipeConsumer, ResourceLocation pRecipeId) {
    this.ensureValid(pRecipeId);
    this.advancement.parent(ROOT_RECIPE_ADVANCEMENT).addCriterion("has_the_recipe", RecipeUnlockedTrigger.unlocked(pRecipeId)).rewards(AdvancementRewards.Builder.recipe(pRecipeId)).requirements(RequirementsStrategy.OR);
    pFinishedRecipeConsumer.accept(new ExampleFurnaceRecipeBuilder.Result(pRecipeId, this.group == null ? "" : this.group, this.ingredient, this.result, this.experience, this.cookingTime, this.advancement, pRecipeId.withPrefix("recipes/" + this.category.getFolderName() + "/"), this.serializer));
}

/**
 * Makes sure that this obtainable.
 */
private void ensureValid(ResourceLocation pId) {
    if (this.advancement.getCriteria().isEmpty()) {
        throw new IllegalStateException("No way of obtaining recipe " + pId);
    }
}
```
&nbsp;

Lastly, we need to make an inner class called ``Recipe`` that implements ``FinishedRecipe``
```java
static class Result implements FinishedRecipe {
    private final ResourceLocation id;
    private final String group;
    private final Ingredient ingredient;
    private final Item result;
    private final float experience;
    private final int cookingTime;
    private final Advancement.Builder advancement;
    private final ResourceLocation advancementId;
    private final RecipeSerializer<? extends Recipe> serializer;

    public Result(ResourceLocation pId, String pGroup, Ingredient pIngredient, Item pResult, float pExperience, int pCookingTime, Advancement.Builder pAdvancement, ResourceLocation pAdvancementId, RecipeSerializer<? extends Recipe> serializer) {
        this.id = pId;
        this.group = pGroup;
        this.ingredient = pIngredient;
        this.result = pResult;
        this.experience = pExperience;
        this.cookingTime = pCookingTime;
        this.advancement = pAdvancement;
        this.advancementId = pAdvancementId;
        this.serializer = serializer;
    }

    public void serializeRecipeData(JsonObject pJson) {
        if (!this.group.isEmpty()) {
            pJson.addProperty("group", this.group);
        }
        pJson.add("ingredient", this.ingredient.toJson());
        pJson.addProperty("result", BuiltInRegistries.ITEM.getKey(this.result).toString());
        pJson.addProperty("experience", this.experience);
        pJson.addProperty("cookingtime", this.cookingTime);
    }

    public RecipeSerializer<?> getType() {
        return this.serializer;
    }

    public ResourceLocation getId() {
        return this.id;
    }

    @Nullable
    public JsonObject serializeAdvancement() {
        return this.advancement.serializeToJson();
    }

    @Nullable
    public ResourceLocation getAdvancementId() {
        return this.advancementId;
    }
}
```

<details><summary><h4>ExampleFurnaceRecipeBuilder.java</h4></summary>

```java
public class ExampleFurnaceRecipeBuilder {
    private final RecipeCategory category;
    private final Item result;
    private final Ingredient ingredient;
    private final float experience;
    private final int cookingTime;
    private final Advancement.Builder advancement = Advancement.Builder.advancement();
    @Nullable
    private String group;
    private final RecipeSerializer<? extends Recipe> serializer;

    private ExampleFurnaceRecipeBuilder(RecipeCategory pCategory, ItemLike pResult, Ingredient pIngredient, float pExperience, int pCookingTime, RecipeSerializer<? extends Recipe> pSerializer) {
        this.category = pCategory;
        this.result = pResult.asItem();
        this.ingredient = pIngredient;
        this.experience = pExperience;
        this.cookingTime = pCookingTime;
        this.serializer = pSerializer;
    }

    public static ExampleFurnaceRecipeBuilder exampleSmelting(RecipeCategory pCategory, Ingredient pIngredient, ItemLike pResult, float pExperience, int pCookingTime) {
        return new ExampleFurnaceRecipeBuilder(pCategory, pResult, pIngredient, pExperience, pCookingTime, ExampleRecipes.EXAMPLE_SMELTING.get());
    }

    public ExampleFurnaceRecipeBuilder unlockedBy(String pCriterionName, CriterionTriggerInstance pCriterionTrigger) {
        this.advancement.addCriterion(pCriterionName, pCriterionTrigger);
        return this;
    }

    public ExampleFurnaceRecipeBuilder group(@Nullable String pGroupName) {
        this.group = pGroupName;
        return this;
    }

    public Item getResult() {
        return this.result;
    }

    public void save(Consumer<FinishedRecipe> pFinishedRecipeConsumer, ResourceLocation pRecipeId) {
        this.ensureValid(pRecipeId);
        this.advancement.parent(ROOT_RECIPE_ADVANCEMENT).addCriterion("has_the_recipe", RecipeUnlockedTrigger.unlocked(pRecipeId)).rewards(AdvancementRewards.Builder.recipe(pRecipeId)).requirements(RequirementsStrategy.OR);
        pFinishedRecipeConsumer.accept(new ExampleFurnaceRecipeBuilder.Result(pRecipeId, this.group == null ? "" : this.group, this.ingredient, this.result, this.experience, this.cookingTime, this.advancement, pRecipeId.withPrefix("recipes/" + this.category.getFolderName() + "/"), this.serializer));
    }

    /**
     * Makes sure that this obtainable.
     */
    private void ensureValid(ResourceLocation pId) {
        if (this.advancement.getCriteria().isEmpty()) {
            throw new IllegalStateException("No way of obtaining recipe " + pId);
        }
    }

    static class Result implements FinishedRecipe {
        private final ResourceLocation id;
        private final String group;
        private final Ingredient ingredient;
        private final Item result;
        private final float experience;
        private final int cookingTime;
        private final Advancement.Builder advancement;
        private final ResourceLocation advancementId;
        private final RecipeSerializer<? extends Recipe> serializer;

        public Result(ResourceLocation pId, String pGroup, Ingredient pIngredient, Item pResult, float pExperience, int pCookingTime, Advancement.Builder pAdvancement, ResourceLocation pAdvancementId, RecipeSerializer<? extends Recipe> serializer) {
            this.id = pId;
            this.group = pGroup;
            this.ingredient = pIngredient;
            this.result = pResult;
            this.experience = pExperience;
            this.cookingTime = pCookingTime;
            this.advancement = pAdvancement;
            this.advancementId = pAdvancementId;
            this.serializer = serializer;
        }

        public void serializeRecipeData(JsonObject pJson) {
            if (!this.group.isEmpty()) {
                pJson.addProperty("group", this.group);
            }

            pJson.add("ingredient", this.ingredient.toJson());
            pJson.addProperty("result", BuiltInRegistries.ITEM.getKey(this.result).toString());
            pJson.addProperty("experience", this.experience);
            pJson.addProperty("cookingtime", this.cookingTime);
        }

        public RecipeSerializer<?> getType() {
            return this.serializer;
        }


        public ResourceLocation getId() {
            return this.id;
        }


        @Nullable
        public JsonObject serializeAdvancement() {
            return this.advancement.serializeToJson();
        }

        @Nullable
        public ResourceLocation getAdvancementId() {
            return this.advancementId;
        }
    }
}
```
</details>

</details>

<details><summary><h3>Integration</h3></summary>

<details><summary><h4>JEI</h4></summary>

**_Make sure you already have JEI in your project!_**

We only need 2 classes for JEI, ``ExampleFurnaceRecipeCategory`` and ``ExampleJEIPlugin``

&nbsp;

We'll create the Plugin class first. Under a new package, ``integration``, create the ``ExampleJEIPlugin`` class.
Annotate the class with ``@JeiPlugin`` and implement ``IModPlugin``.

You need to implement the methods ``getPluginUid()``, ``registerCategories()``, and ``registerRecipes()``

&nbsp;

For ``getPluginUid()``, return a resource location with your plugin ID.
```java
@Override
public ResourceLocation getPluginUid() {
    return new ResourceLocation(ExampleMod.MODID, "jei_plugin");
}
```
&nbsp;

For ``registerCategories()``, register a new ``ExampleFurnaceRecipeCategory``
```java
@Override
public void registerCategories(IRecipeCategoryRegistration registration) {
    registration.addRecipeCategories(new ExampleFurnaceRecipeCategory(registration.getJeiHelpers().getGuiHelper()));
}
```

Finally, for ``registerRecipes()``, register all recipes for your custom recipe.
```java
@Override
public void registerRecipes(IRecipeRegistration registration) {
    RecipeManager rm = Objects.requireNonNull(Minecraft.getInstance().level).getRecipeManager();

    List<ExampleFurnaceRecipe> exampleFurnaceRecipes = rm.getAllRecipesFor(ExampleFurnaceRecipe.Type.INSTANCE);
    registration.addRecipes(EXAMPLE_FURNACE, exampleFurnaceRecipes);
}
```

<details><summary><h4>ExampleJEIPlugin.java</h4></summary>

```java
@JeiPlugin
public class ExampleJEIPlugin implements IModPlugin {
    public static RecipeType<ExampleFurnaceRecipe> EXAMPLE_FURNACE = new RecipeType<>(ExampleFurnaceRecipeCategory.UID, ExampleFurnaceRecipe.class);

    @Override
    public ResourceLocation getPluginUid() {
        return new ResourceLocation(ExampleMod.MODID, "jei_plugin");
    }

    @Override
    public void registerCategories(IRecipeCategoryRegistration registration) {
        registration.addRecipeCategories(new ExampleFurnaceRecipeCategory(registration.getJeiHelpers().getGuiHelper()));
    }

    @Override
    public void registerRecipes(IRecipeRegistration registration) {
        RecipeManager rm = Objects.requireNonNull(Minecraft.getInstance().level).getRecipeManager();

        List<ExampleFurnaceRecipe> exampleFurnaceRecipes = rm.getAllRecipesFor(ExampleFurnaceRecipe.Type.INSTANCE);
        registration.addRecipes(EXAMPLE_FURNACE, exampleFurnaceRecipes);
    }
}
```
</details>

***

Now we'll create the Recipe Category. Create a class called ``ExampleFurnaceRecipeCategory`` and extend ``AbstractFurnaceCategory<ExampleFurnaceRecipe>``.

Make sure you import this class in ``ExampleJEIPlugin``!

You need to implement ``getRecipeType()``

&nbsp;

First define a new ``ResourceLocation`` called ``UID``
```java
public static final ResourceLocation UID = new ResourceLocation(ExampleMod.MODID, "example_smelting");
```
&nbsp;

Next, define your constructor, _**but only take in an**_ ``IGuiHelper``!
Define your Block, Translation Key, and Default Cook Time in the ``super()`` call!
```java
public ExampleFurnaceRecipeCategory(IGuiHelper guiHelper) {
    super(guiHelper, ExampleBlocks.EXAMPLE_FURNACE.get(), "container.example_furnace", 100);
}
```
&nbsp;

Finally, in ``getRecipeType()``, return your recipe type from ``ExampleJEIPlugin``
```java
@Override
public RecipeType<ExampleFurnaceRecipe> getRecipeType() {
    return ExampleJEIPlugin.EXAMPLE_FURNACE;
}
```

<details><summary><h4>ExampleFurnaceRecipeCategory.java</h4></summary>

```java
public class ExampleFurnaceRecipeCategory extends AbstractFurnaceCategory<ExampleFurnaceRecipe> {
    public static final ResourceLocation UID = new ResourceLocation(ExampleMod.MODID, "example_smelting");

    public ExampleFurnaceRecipeCategory(IGuiHelper guiHelper) {
        super(guiHelper, ExampleBlocks.EXAMPLE_FURNACE.get(), "container.example_furnace", 100);
    }

    @Override
    public RecipeType<ExampleFurnaceRecipe> getRecipeType() {
        return ExampleJEIPlugin.EXAMPLE_FURNACE;
    }
}
```
</details>

</details>

***

<details><summary><h4>EMI</h4></summary>

**_Make sure you already have EMI in your project!_**

Create a new class for the plugin in your ``integration`` package, called ``ExampleEMIPlugin``.
Annotate it with ``@EmiEntrypoint`` and implement ``EmiPlugin``

&nbsp;

First, define a new ResourceLocation containing the location of sprites for your mod. These sprites are used in the Recipe Tree.
```java
public static final ResourceLocation SPRITES = new ResourceLocation(ExampleMod.MODID, "textures/gui/emi_sprites.png");
```
An example of a sprite texture (and the one i'll be using) is:

![emi_sprites](https://github.com/RealDarkStudios/rdslib/assets/94769968/28e42c6c-2af0-4b6c-b7a7-82e45570cc7f)

_**Note that this texture must be 256x256 and it must be in your assets under that file path.**_

&nbsp;

Next, define a new ``EmiStack`` for you custom furnace block.
```java
public static final EmiStack EXAMPLE_FURNACE = EmiStack.of(ExampleBlocks.EXAMPLE_FURNACE.get());
```
&nbsp;

Next, define a new ``EmiRecipeCategory``.
```java
public static final EmiRecipeCategory EXAMPLE_FURNACE_CATEGORY = new EmiRecipeCategory(new ResourceLocation(ExampleMod.MODID, "nether_brick_furnace"),
        EXAMPLE_FURNACE, sprite(0, 0));
```
My ``sprite()`` function returns a new ``EmiTexture`` based off a grid of 16x16 squares. You can view it in the **ExampleEMIPlugin.java** dropdown

&nbsp;

Finally, override the ``register()`` method.

Add the category, workstation, and recipes.
```java
@Override
public void register(EmiRegistry registry) {
    registry.addCategory(EXAMPLE_FURNACE_CATEGORY);
    registry.addWorkstation(EXAMPLE_FURNACE_CATEGORY, EXAMPLE_FURNACE);

    RecipeManager rm = registry.getRecipeManager();
    for (AbstractFurnaceLikeRecipe recipe: rm.getAllRecipesFor(ExampleFurnaceRecipe.Type.INSTANCE)) {
        registry.addRecipe(new EMIFurnaceRecipe(recipe, EXAMPLE_FURNACE_CATEGORY, 2, false));
    }
}
```

<details><summary><h4>ExampleEMIPlugin.java</h4></summary>

```java
@EmiEntrypoint
public class ExampleEMIPlugin implements EmiPlugin {
    public static final ResourceLocation SPRITES = new ResourceLocation(ExampleMod.MODID, "textures/gui/emi_sprites.png");
    public static final EmiStack EXAMPLE_FURNACE = EmiStack.of(ExampleBlocks.EXAMPLE_FURNACE.get());
    public static final EmiRecipeCategory EXAMPLE_FURNACE_CATEGORY = new EmiRecipeCategory(new ResourceLocation(ExampleMod.MODID, "nether_brick_furnace"),
            EXAMPLE_FURNACE, sprite(0, 0));

    @Override
    public void register(EmiRegistry registry) {
        registry.addCategory(EXAMPLE_FURNACE_CATEGORY);
        registry.addWorkstation(EXAMPLE_FURNACE_CATEGORY, EXAMPLE_FURNACE);

        RecipeManager rm = registry.getRecipeManager();
        for (AbstractFurnaceLikeRecipe recipe: rm.getAllRecipesFor(ExampleFurnaceRecipe.Type.INSTANCE)) {
            registry.addRecipe(new EMIFurnaceRecipe(recipe, EXAMPLE_FURNACE_CATEGORY, 2, false));
        }
    }

    private static EmiTexture sprite(int u, int v) {
        return new EmiTexture(SPRITES, u / 16, v / 16, 16, 16);
    }
}
```
</details>

</details>

</details>