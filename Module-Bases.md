

# Module Bases

The Module bases are a type of class found inside Moonstorm shared utils. their main use is handling everything related to a specific kind of content found in Risk of Rain 2. They work by inheriting from them so you can populate the properties and fields.

A Module base will usually include the following properties:

* Abstract type so you can inherit from it.
* Virtual properties for your AssetBundle & ContentPack.
* Virtual Methods for creating instances of your content or registering it to the game.

Module Bases work alongside their respective content bases, most of these will create instances of all the types that inherit from their content base, and then using the provided content pack, add them to the game.

Each Module Contains Dictionaries or Lists that are used to store the content that's initialized via MSU, these Enumerables are later used inside the systems which are created via hooks or components.

There are a total of 11 Module bases in MSU.

|Module Name|Type of Content|Content Base Class|Uses R2Api|
|--|--|-- |--|
| Artifact Module | Artifacts|ArtifactBase| Optional (ArtifactCodeAPI) |
| Buff Module |Buffs|BuffBase|No|
| Character Module|Enemies and Survivors|SurvivorBase, MonsterBase|No|
|Damage Type Module|Damage Types|DamageTypeBase|Yes (DamageAPI)|
|Elite Module|Elites|None|No
|Interactable Module|Interactables | InteractableBase | Yes (DirectorAPI)
| Item Display Module|Item Displays|None|No|
|Pickup Module|Items, Equipments and Elite Equipments|ItemBase, EquipmentBase, EliteEquipmentBase|No|
| Projectile Module|Projectiles|ProjectileBase|No|
|Scene Module|Scenes|SceneBase|No|
|Unlockables Module|Unlockables and Achievements|UnlockableBase|No
