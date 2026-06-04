# Imbueable Curio Items
There are two main imbueable curio item classes: ``PresetImbueCurio`` and ``ImbueableCurioItem``. Below are examples of how to use them.

## PresetImbueCurio
Create a new Java class for your curio item, and extend ``PresetImbueCurio`` class.
```java
public class ExamplePresetCurioItem extends PresetImbueCurio {
    public ExamplePresetCurioItem() {
        super(ItemPropertiesHelper.equipment().stacksTo(1).fireResistant(), Curios.NECKLACE_SLOT,
                // Add SpellDataRegistry here, can hold only one spell
                SpellDataRegistryHolder.of(new SpellDataRegistryHolder(SpellRegistry.RAISE_DEAD_SPELL, 10)));
    }
}
```

## ImbueableCurioItem
Create a new Java class for your curio item, and extend ``ImbueableCurioItem`` class.
```java
public class ExampleImbueCurioItem extends ImbueableCurioItem {
    public ExampleImbueCurioItem() {
        super(ItemPropertiesHelper.equipment().stacksTo(1), Curios.NECKLACE_SLOT);
    }
}
```