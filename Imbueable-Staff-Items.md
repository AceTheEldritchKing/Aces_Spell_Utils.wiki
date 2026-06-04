# Imbueable Staff Items
There are two main imbueable staff item classes: ``PresetImbueStaffItem`` and ``ImbueableStaffItem``. Below are examples of how to use them.

## PresetImbueStaffItem
Create a new Java class for your staff item, and extend ``PresetImbueStaffItem`` class.
```java
public class ExamplePresetStaffItem extends PresetImbueStaffItem {
    public ExamplePresetStaffItem() {
        super(
                ItemPropertiesHelper.equipment(1).attributes(ExtendedSwordItem.createAttributes(ASStaffTier.EXAMPLE_STAFF)),
                // Add SpellDataRegistry here, can hold any amount of spells
                SpellDataRegistryHolder.of(
                        new SpellDataRegistryHolder(SpellRegistry.BLACK_HOLE_SPELL, 6),
                        new SpellDataRegistryHolder(SpellRegistry.STARFALL_SPELL, 10))
        );
    }
}
```

## ImbueableStaffItem
Create a new Java class for your staff item, and extend ``ImbueableStaffItem`` class.
```java
public class ExampleImbueStaffItem extends ImbueableStaffItem {
    public ExampleImbueStaffItem() {
        super(
                ItemPropertiesHelper.equipment(1).attributes(ExtendedSwordItem.createAttributes(ASStaffTier.EXAMPLE_STAFF_TWO))
        );
    }
}
```