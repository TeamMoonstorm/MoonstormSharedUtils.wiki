
# Module Bases

The Module bases are a type of class found inside Moonstorm shared utils. their main use is handling everything related to a specific kind of content found in Risk of Rain 2. They work by inheriting from them so you can populate the properties and fields.

A Module base will usually include the following properties:

* Abstract type so you can inherit from it.
* Virtual properties for your AssetBundle & ContentPack.
* Virtual Methods for creating instances of your content or registering it to the game.

Each Module Contains Dictionaries or Lists that are used to store the content that's initialized via MSU, these Enumerables are later used inside the systems which are created via hooks or components. Almost all the modules need to be inherited from somwhere for them to be used properly, the exception to this rule is the ItemDisplay module.

There are a total of 8 Module bases in MSU.

|Module Name|Type of Content|Uses R2Api|
|--|--|-- |
| [Artifact Module](https://github.com/TeamMoonstorm/MoonstormSharedUtils/blob/main/MSU/Modules/ModuleBases/ArtifactModuleBase.cs) | Artifacts | No |
| [Buff Module](https://github.com/TeamMoonstorm/MoonstormSharedUtils/blob/main/MSU/Modules/ModuleBases/BuffModuleBase.cs) |Buffs|No|
| [Character Module](https://github.com/TeamMoonstorm/MoonstormSharedUtils/blob/main/MSU/Modules/ModuleBases/CharacterModuleBase.cs)|Enemies and Survivors|No|
|[Damage Type Module](https://github.com/TeamMoonstorm/MoonstormSharedUtils/blob/main/MSU/Modules/ModuleBases/DamageTypeModuleBase.cs)|Damage Types|Yes|
| [Elite Module](https://github.com/TeamMoonstorm/MoonstormSharedUtils/blob/main/MSU/Modules/ModuleBases/EliteModuleBase.cs)|Elites|No
| [Item Display Module](https://github.com/TeamMoonstorm/MoonstormSharedUtils/blob/main/MSU/Modules/ModuleBases/ItemDisplayModuleBase.cs)|Item Displays|No|
|[Pickup Module](https://github.com/TeamMoonstorm/MoonstormSharedUtils/blob/main/MSU/Modules/ModuleBases/PickupModuleBase.cs)|Items, Equipments and Elite Equipments|No|
| [Projectile Module](https://github.com/TeamMoonstorm/MoonstormSharedUtils/blob/main/MSU/Modules/ModuleBases/ProjectileModuleBase.cs)|Projectiles|No|

