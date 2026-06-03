# Implementing Passive Ability Spellbooks
Passive ability spellbooks act as normal spellbooks but with the added functionality of a passive ability curio. The passive ability for these spellbooks are a flat amount and are not affected the cooldown reduction attribute.

## Creating The Spellbook
To create a passive ability spellbook, create a new Java class and give it a name (``ExamplePassiveAbilitySpellbook`` in this case). From there, extend from the ``PassiveAbilitySpellbook`` class and import any methods needed by the super class. Then, create a variable to hold the cooldown length in ticks and return that variable in the ``getCooldownTicks()`` method. Add in the class constructor, and the item class should look similar to below.
```java
public class ExamplePassiveAbilitySpellbook extends PassiveAbilitySpellbook {
    public static final int COOLDOWN = 5 * 20;

    public ExamplePassiveAbilitySpellbook()
    {
        super(12, ItemPropertiesHelper.equipment().fireResistant().stacksTo(1).rarity(ASRarities.ARID_RARITY_PROXY.getValue()));
        withSpellbookAttributes(
                new AttributeContainer(AttributeRegistry.MAX_MANA, 300, AttributeModifier.Operation.ADD_VALUE),
                new AttributeContainer(AttributeRegistry.SPELL_POWER, 0.25F, AttributeModifier.Operation.ADD_MULTIPLIED_BASE)
        );
    }

    @Override
    protected int getCooldownTicks() {
        return COOLDOWN;
    }
}
```

## Adding a Passive Ability
Adding a passive ability to the spellbook works similarly to other passive ability curios, however, there is a difference for passive ability spellbooks. Unlike other passive ability curio classes, the spellbook cannot have a server event in the item class itself. The event to trigger the passive ability must be in a dedicated server event class. If you haven't already, I recommend creating a server event class in your mod (we'll name ours ``SpellbookAbilities``).

At the top of the event class, annotate it with ``@EventBusSubscriber`` to register it to do game events. Then inside the class, create a method which will hold the event for the spellbook's ability (``exampleAbility()`` is the name of the method in this exampe). Annotate the top of the method with ``@SubscribeEvent``, and in the method paramters put in the game event that you want to trigger, ``LivingIncomingDamageEvent event`` will be the parameter. Once inside the method, create a var variable to hold the instance of the spellbook item and cast it to the spellbook class you had created above. Create another Entity variable to hold the information for the event attacker. In an if statement, check if the attacker is an instance of ``ServerPlayer player``, and in a following if statement, check if the spellbook is equipped using ``spellbook.isEquippedBy(player)``. Nested in the prior if statement check if the spellbook can proc the spellbook ability using ``spellbook.tryProcCooldown(player)``, and within that statement add your logic for the ability. Below is an example of what the ability event should look like following this tutorial.
```java
@EventBusSubscriber
public class SpellbookAbilities {
  
    @SubscribeEvent
    public static void exampleAbility(LivingIncomingDamageEvent event)
    {
        var spellbook = ((ExamplePassiveAbilitySpellbook) ExampleItemRegistry.EXAMPLE_PASSIVE_ABILITY_SPELLBOOK.get());
        Entity attacker = event.getSource().getEntity();

        if (attacker instanceof ServerPlayer player)
        {
            if (spellbook.isEquippedBy(player))
            {
                if (spellbook.tryProcCooldown(player))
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
}
```