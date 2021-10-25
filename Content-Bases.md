
# Content Bases

The Content Bases are a type of class found inside MSU. Their main function is handling the code and functionality of the content found inside Risk of Rain 2. They work by inheriting from them, so you can populate any needed properties or fields.

A good way of thinking about these is the following: For each item you want to create, you create a new Class that inherits from ItemBase.

A ContentBase will usually include the following properties:
* Abstract Type so you can inherit from it.
* Virtual Property for the Content's main asset (ArtifactDef for Artifacts, EquipmentDef for Equipment, GameObject for Projectiles/Characters, etc)

Content Bases work alongside their respective module bases. The module base that manages them will find all the instances of classes that inherit from a content base, create a new instance of it and then adding them to the game via the provided content pack in the module base.

There are a total of 10 Content Bases.
|Content Name|Abstract Property Types|Can use ItemBehaviors |Notes|
|--|--|--|--|
|[ArtifactBase](https://github.com/TeamMoonstorm/MoonstormSharedUtils/blob/main/MSU/Modules/ContentBases/ArtifactBase.cs)|ArtifactDef|No| |
|[BuffBase](https://github.com/TeamMoonstorm/MoonstormSharedUtils/blob/main/MSU/Modules/ContentBases/BuffBase.cs)|BuffDef|Yes|You should create a static buffDef field and populate it.
|[CharacterBase](https://github.com/TeamMoonstorm/MoonstormSharedUtils/blob/main/MSU/Modules/ContentBases/CharacterBase.cs)|GameObject(Body Prefab); GameObject(Master Prefab)|No|You should probably use SurvivorBase or MonsterBase instead.
|[DamageTypeBase](https://github.com/TeamMoonstorm/MoonstormSharedUtils/blob/main/MSU/Modules/ContentBases/DamageTypeBase.cs)|ModdedDamageType|No|Contains Virtual methods for using Delegates/Hooks. The Abstract method called "GetDamageType" should return your ModdedDamageType|
|[EliteEquipmentBase](https://github.com/TeamMoonstorm/MoonstormSharedUtils/blob/main/MSU/Modules/ContentBases/EliteEquipmentBase.cs)|EliteDef; MSAspectAbilityData; EquipmentDef|Yes|Inherits from EquipmentBase, MSAspectAbilityData can be left null, since its just for supporting Aspect Abilities. (MSAspectAbilityData will be deprecated in the future)
|[EquipmentBase](https://github.com/TeamMoonstorm/MoonstormSharedUtils/blob/main/MSU/Modules/ContentBases/EquipmentBase.cs)|EquipmentDef|Yes|Contains a virtual method for writing the Equipment logic, called FireAction.|
|[ItemBase](https://github.com/TeamMoonstorm/MoonstormSharedUtils/blob/main/MSU/Modules/ContentBases/ItemBase.cs)|ItemDef|Yes||
|[MonsterBase](https://github.com/TeamMoonstorm/MoonstormSharedUtils/blob/main/MSU/Modules/ContentBases/MonsterBase.cs)|MSMonsterDirectorCardHolder; GameObject(BodyP Prefab); GameObject(Master Prefab)|No|Inherits from CharacterBase. MonsterDirectorCardHolder holds the director cards for your monster
|[ProjectileBase](https://github.com/TeamMoonstorm/MoonstormSharedUtils/blob/main/MSU/Modules/ContentBases/ProjectileBase.cs)|GameObject(Projectile Prefab)|No||
|[SurvivorBase](https://github.com/TeamMoonstorm/MoonstormSharedUtils/blob/main/MSU/Modules/ContentBases/SurvivorBase.cs)|SurvivorDef; GameObject(Body Prefab); GameObject(Master Prefab)|No|Inherits From CharacterBase
|[StageBase]()|SceneDef|No|Scene Def accepts Scene Definitions from ROS|