# Spell Combo Goal
The spell combo goal is a mob goal that allows spellcasting entities to cast spells in a linear order to achieve a combo.

## Implementation
In your mob's ``registerGoals()``, add a new goal selector and put in ``WizardSpellComboGoal``, passing in the entity as ``this``, a ``List.of()`` passing in a list of spells to be casted in order, as well as spell min and max quality, and attack min and max intervals in ticks. The implementation should look similar to below.
```java
this.goalSelector.addGoal(2, new WizardSpellComboGoal(this,
                List.of(
                        SpellRegistry.ASCENSION_SPELL.get(),
                        SpellRegistry.VOLT_STRIKE_SPELL.get(),
                        SpellRegistry.SHOCKWAVE_SPELL.get()
                ), 1.3f, 1.3f, 100, 250));
```