# Emissive Geckolib Armor
> __NOTE:__ This tutorial will assume you have already created your own armor material registry, Geckolib armor item, Geckolib armor item model, and the armor item class itself.

Adding an emissive texture to your Geckolib armor item only requires a few extra setup steps compared to normal Geckolib armor. In your item armor class (in this example named ``ExampleWarlockArmorItem``), add in the ``supplyRenderer()`` method and annotate it with ``@OnlyIn(Dist.CLIENT)`` underneath the override annotation. Above the method, create a ``ResourceLocation`` static final variable which will hold the glowmask texture location for the emissive parts of the armor you want. Returning to the ``supplyRenderer()`` method, add a local ``RenderType`` variable which will hold the render type for the texture, and pass in the glowmask variable made earlier into the render type. At the end of the method, return a new ``EmissiveGenericCustomArmorRenderer<>()`` class, passing in the armor model class, texture location for the glowmask, and the render type for the glowmask in order. The class should look similar to the example below.
```java
public class ExampleWarlockArmorItem extends ImbuableExtendedGeoArmorItem {
    public ExampleWarlockArmorItem(ArmorItem.Type slot, Item.Properties settings) {
        super(ExampleArmorMaterialRegistry.EXAMPLE_ARMOR, slot, settings, schoolAttributesWithResistance(AttributeRegistry.ELDRITCH_SPELL_POWER, AttributeRegistry.MANA_REGEN, 150, 0.10F, 0.05F, 0.05F));
    }

    private static final ResourceLocation LAYER = ResourceLocation.fromNamespaceAndPath(
            AcesSpellUtils.MOD_ID,
            "textures/models/armor/evil_armor_tips.png");

    @Override
    @OnlyIn(Dist.CLIENT)
    public GeoArmorRenderer<?> supplyRenderer() {
        RenderType GLOW_RENDER_TYPE = RenderType.breezeEyes(LAYER);

        return new EmissiveGenericCustomArmorRenderer<>(new ExampleWarlockMaskModel(), LAYER, GLOW_RENDER_TYPE);
    }
}
```
You can experiment with different render types to achieve the style you want for your armor. ``RenderType.breezeEyes()`` is recommended as it provides an emissive texture which making it look irradiated (looking at you, ``RenderType.eyes()``).