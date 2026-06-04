# Making a Custom Boss
> NOTE: This page is still a work in progress as more is added to the tutorial.

Ace's Spell Utils allows for the simplification of making a custom boss entity. The API handles both initiating phases, a [custom generic boss music handler](https://github.com/AceTheEldritchKing/Aces_Spell_Utils/wiki/How-To-Use-The-Boss-Music-Manager), and support for custom Geckolib models. The two main classes for making a custom boss include ``GenericBossEntity`` and ``GenericUniqueBossEntity``. The former is for bosses that utilize the same model as the AbstractSpellCastingMob, and the latter class are for entities who use their own custom model by using the framework provided by the ``UniqueAbstractMeleeCastingMob`` class.

## GenericBossEntity
To create a boss entity using the AbstractSpellCastingMob model, create a class for your boss entity and extend ``GenericBossEntity``. Once the class is extended, import any methods needed by the super class.

## GenericUniqueBossEntity
To create a boss entity using a custom Geckolib model, create a class for your boss entity and extend ``GenericUniqueBossEntity``. Once the class is extended, import any methods needed by the super class.