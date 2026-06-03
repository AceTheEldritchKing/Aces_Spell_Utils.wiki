# Custom Item Rarities
Ace's Spell Utils provides various custom item rarities to make your items more unique and special. These new item rarities are also easy to add to your items.

## How To Use Them
When adding item properties to your item, add in the ``.rarity()`` method when defining your item properties. In the parentheses, pass in ``ASRarities``, and select the rarity you want to use. At the end of the rarity, make sure to add in ``.getValue()``. It should look similar to the constructor below.
```java
public ExampleImbueCurioItem() {
        super(ItemPropertiesHelper.equipment().stacksTo(1).fireResistant().rarity(ASRarities.ARID_RARITY_PROXY.getValue()), Curios.NECKLACE_SLOT);
    }
```

## List of Item Rarities

### Glacial $\color{#4fc6ff}{\text{■}}$
Used for ice items or similar

### Aquatic $\color{#006aeb}{\text{■}}$
Used for water items or similar

### Verdant $\color{#4de83a}{\text{■}}$
Used for nature items or similar

### Cosmic $\color{#9b13e8}{\text{■}}$
Used for space items or similar