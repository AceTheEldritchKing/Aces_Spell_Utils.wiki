# Loot Bag Items
Creating a custom loot bag item is a relatively straight forward process, only requiring a single Java class as well as a loot table JSON made.

## Creating the Item
To make a loot bag item, create a new Java class and give it a name (``ExampleLootBagItem`` for this tutorial). In your item class, extend the ``LootBagItem`` class and import any methods needed. Then, you want to create a static ``ResourceLocation`` variable to store the location of the loot table that you want to be generated when opening the loot bag item. In the constructor of the item, after adding the item properties for the loot bag, add in the variable for the loot table. Register your item as usual in your item registry after creating the class. Below is what your item class itself should look like after implementation.
```java
public class ExampleLootBagItem extends LootBagItem {
    // Location for the loot table, supply the mod id where the loot table resides
    // then the file path to the loot table from inside the loot table directory
    static ResourceLocation lootTable = ResourceLocation.fromNamespaceAndPath(IronsSpellbooks.MODID, "entities/fire_boss");

    public ExampleLootBagItem() {
        super(ItemPropertiesHelper.equipment(8), lootTable);
    }
}
```