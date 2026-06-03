# Implementing A Custom Sheath
Creating a custom sheath is a straight forward process. Below are the steps you can take to create your own custom sheath. Note, this is using a normal curio entity and not a Geckolib or Azurelib item. If you want to use either of the libraries for an animated model for your sheath, I recommend also looking at how their item implementation works as well. This guide will assume that you understand the basics of Java enough to follow along.

## Creating the Sheath Class
To start, first create a new custom class in your items Java package in your mod (I often nest my packages as item -> curios -> item.java). For this example, we'll be calling the class ``ExampleSheathCurioItem``. From there, you'll extend the ``SheathCurioItem`` class and import any methods that the class requires you to override. You'll want to add a variable to define the length of time for the cooldown of the passive ability for the sheath item.

```java
public class ExampleSheathCurioItem extends SheathCurioItem {
    public static final int COOLDOWN = 5 * 20;

    public ExampleSheathCurioItem() {
        super(new Properties().stacksTo(1), "sheath");
    }

    @Override
    protected int getCooldownTicks() {
        return COOLDOWN;
    }
}
```

## Adding Attributes
To add attributes, in you sheath item class override the ``getAttributeModifiers()`` method to add in attributes for your sheath to apply when worn as a curio. Below is an example of the implementation of how to do so.

```java
public class ExampleSheathCurioItem extends SheathCurioItem {
    public static final int COOLDOWN = 5 * 20;

    public ExampleSheathCurioItem() {
        super(new Properties().stacksTo(1), "sheath");
    }

    @Override
    protected int getCooldownTicks() {
        return COOLDOWN;
    }

    @Override
    public Multimap<Holder<Attribute>, AttributeModifier> getAttributeModifiers(SlotContext slotContext, ResourceLocation id, ItemStack stack) {
        Multimap<Holder<Attribute>, AttributeModifier> attr = LinkedHashMultimap.create();
        attr.put(AttributeRegistry.ENDER_SPELL_POWER, new AttributeModifier(id, 0.10, AttributeModifier.Operation.ADD_MULTIPLIED_BASE));
        attr.put(ASAttributeRegistry.EVASIVE, new AttributeModifier(id, 50, AttributeModifier.Operation.ADD_VALUE));
        attr.put(Attributes.ATTACK_SPEED, new AttributeModifier(id, 0.05, AttributeModifier.Operation.ADD_MULTIPLIED_BASE));

        return attr;
    }
}
```

## Adding a Passive Ability
Adding a passive ability to a sheath is more involved compared to the earlier parts. To start off, you want to annotate the top of your class with ``@EventBusSubscriber`` (WARNING: If you do not annotate it, the events added in the class won't trigger!). This will allow your class to use game events which you can use to create different effects. For this example, we will be hooking into the NeoForge ``LivingIncomingDamageEvent`` event.

To use this event, create a method with a custom name -  ``handleAbility()`` will be used for the example item class. Afterwards, add ``LivingIncomingDamageEvent event`` to the method parameters and annotate the method with ``@SubscribeEvent``. Inside the method, you will want to create a var variable to hold the instance of the sheath item from your item registry and an Entity variable to hold the attacker who is wearing the curio. In an if statement, check if the attacker is an instance of ``ServerPlayer player`` and check if the player is wearing the curio using ``sheath.isEquippedBy(player)``. In a following if statement, check if the ability can proc using ``sheath.tryProcCooldown(player)``, and place the rest of your logic there.

```java
@EventBusSubscriber
public class ExampleSheathCurioItem extends SheathCurioItem {
    public static final int COOLDOWN = 5 * 20;

    public ExampleSheathCurioItem() {
        super(new Properties().stacksTo(1), "sheath");
    }

    @Override
    protected int getCooldownTicks() {
        return COOLDOWN;
    }

    @SubscribeEvent
    public static void handleAbility(LivingIncomingDamageEvent event)
    {
        var sheath = ((ExampleSheathCurioItem) ExampleItemRegistry.EXAMPLE_SHEATH.get());
        Entity attacker = event.getSource().getEntity();

        if (attacker instanceof ServerPlayer player)
        {
            if (sheath.isEquippedBy(player))
            {
                if (sheath.tryProcCooldown(player))
                {
                    var victim = event.getEntity();

                    Comet comet = new Comet(player.level(), player);
                    comet.setDamage(5);
                    comet.setPos(victim.getX(), victim.getY() + 7, victim.getZ());
                    var trajectory = new Vec3(0.05F, -0.85F, 0).normalize();
                    comet.shoot(trajectory, 0.045F);
                    comet.setExplosionRadius(4.5F);

                    player.level().addFreshEntity(comet);
                }
            }
        }
    }

    @Override
    public Multimap<Holder<Attribute>, AttributeModifier> getAttributeModifiers(SlotContext slotContext, ResourceLocation id, ItemStack stack) {
        Multimap<Holder<Attribute>, AttributeModifier> attr = LinkedHashMultimap.create();
        attr.put(AttributeRegistry.ENDER_SPELL_POWER, new AttributeModifier(id, 0.10, AttributeModifier.Operation.ADD_MULTIPLIED_BASE));
        attr.put(ASAttributeRegistry.EVASIVE, new AttributeModifier(id, 50, AttributeModifier.Operation.ADD_VALUE));
        attr.put(Attributes.ATTACK_SPEED, new AttributeModifier(id, 0.05, AttributeModifier.Operation.ADD_MULTIPLIED_BASE));

        return attr;
    }
}
```

## Model & Texture
Finally, adding the model and texture is similar to any other item. If you've followed [this tutorial](https://github.com/AceTheEldritchKing/Aces_Spell_Utils/wiki/Modeling-a-custom-sheath) for making a custom sheath item, you can export the textures and model json to your mod's assets folder under ``texture/item/[SHEATH MODEL TEXTURE]`` and ``model/item/[SHEATH MODEL JSON]``. There are a few more steps to be taken in order to render your sheath properly in game.

### Textures
Add in your sheath __model__ texure to ``texture/item/[SHEATH MODEL TEXTURE]``. Then, create a 16x16 __GUI__ item texture and put it into ``texture/item/[SHEATH GUI TEXTURE]``.

### Models
Sheaths often use a 3D model when worn and a 2D item texture in the GUI. To achieve this, you need four JSON files labeled: ``[SHEATH ID].json``, ``[SHEATH ID]_model.json``, ``[SHEATH ID]_gui.json``, and ``[SHEATH ID]_fixed.json``.

**Item**

Your ``[SHEATH ID].json`` should be formated similarly to below.
```json
{
    "parent": "minecraft:item/handheld",
    "loader": "neoforge:separate_transforms",
    "base": {
        "parent": "aces_spell_utils:item/example_sheath_handheld"
    },
    "perspectives": {
        "gui": {
            "parent": "aces_spell_utils:item/example_sheath_gui"
        },
        "fixed": {
            "parent": "aces_spell_utils:item/example_sheath_fixed"
        }
    }
}
```

**Model**

Your ``[SHEATH ID]_model.json`` should be the model json that you exported from Blockbench (NOTE: Make sure to format the texture string in the model json as ``[MOD ID]:item/[SHEATH MODEL TEXTURE]``, otherwise the sheath will have a missing texture on it.

**GUI**

Your ``[SHEATH ID]_gui.json`` file should formatted similarly to below.
```json
{
    "parent": "item/generated",
    "textures": {
        "layer0": "[MOD ID]:item/[PATH]/[TO]/[SHEATH GUI]"
    }
}
```

**Fixed**

The ``[SHEATH ID]_fixed.json`` file is to ensure that the sheath is rendered correctly on the player model and isn't poking inside of them. If you are using a custom Geckolib or Azurelib model, export the __unedited__ model transformations to create your fixed model json. If you are using the sheath Blockbench model template I have provided without any modifications, use the json below as follows, editing the texture path to your own.
```json
{
	"format_version": "1.9.0",
	"credit": "Made by Ace The Eldritch King",
	"texture_size": [64, 64],
	"textures": {
		"0": "[MOD ID]:item/[PATH]/[TO]/[SHEATH MODEL TEXTURE]",
		"particle": "[MOD ID]:item/[PATH]/[TO]/[SHEATH MODEL TEXTURE]"
	},
	"elements": [
		{
			"from": [7, 0, 1],
			"to": [10, 5, 15],
			"rotation": {"angle": -22.5, "axis": "x", "origin": [8.5, 2.5, 8]},
			"faces": {
				"north": {"uv": [4.25, 3.5, 5, 4.75], "texture": "#0"},
				"east": {"uv": [5, 3.5, 8.5, 4.75], "texture": "#0"},
				"south": {"uv": [0, 3.5, 0.75, 4.75], "texture": "#0"},
				"west": {"uv": [0.75, 3.5, 4.25, 4.75], "texture": "#0"},
				"up": {"uv": [4.25, 0, 5, 3.5], "texture": "#0"},
				"down": {"uv": [4.25, 4.75, 5, 8.25], "texture": "#0"}
			}
		},
		{
			"from": [6.75, -0.25, 0.75],
			"to": [10.25, 5.25, 15.25],
			"rotation": {"angle": -22.5, "axis": "x", "origin": [8.5, 2.5, 8]},
			"faces": {
				"north": {"uv": [11.75, 4.75, 12.5, 6], "texture": "#0"},
				"east": {"uv": [12.5, 4.75, 16, 6], "texture": "#0"},
				"south": {"uv": [7.5, 4.75, 8.25, 6], "texture": "#0"},
				"west": {"uv": [8.25, 4.75, 11.75, 6], "texture": "#0"},
				"up": {"uv": [11.75, 1.25, 12.5, 4.75], "texture": "#0"},
				"down": {"uv": [11.75, 6, 12.5, 9.5], "texture": "#0"}
			}
		}
	],
	"display": {},
	"groups": [
		{
			"name": "base",
			"origin": [8, 8, 8],
			"color": 0,
			"children": [0, 1]
		}
	]
}
```