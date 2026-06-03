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
Below are the list of item rarities along with a preview of their tooltip color.

### Glacial $\color{#4fc6ff}{\text{■}}$
Used for ice items or similar

### Aquatic $\color{#006aeb}{\text{■}}$
Used for water items or similar

### Verdant $\color{#4de83a}{\text{■}}$
Used for nature items or similar

### Cosmic $\color{#9b13e8}{\text{■}}$
Used for space items or similar

### Forbidden $\color{#121f1b}{\text{■}}$
Used for ancient items or similar

### Arid $\color{#FFB642}{\text{■}}$
Used for ancient items or similar

### Accursed $\color{#F52C2C}{\text{■}}$
Used for evil items or similar

### Sculk $\color{#0B9A9C}{\text{■}}$
Used for sculk items or similar