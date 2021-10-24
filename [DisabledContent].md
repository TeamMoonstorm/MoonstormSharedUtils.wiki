The [DisabledContent] is an "Decorative" Attribute (Has no methods inside and holds no information) that's main purpose is to disable a specific content class to be loaded from it's respective module base.

The DisabledContent attribute is valid on only Classes, below is an example of a class that's decorated with the DisabledContent attribute.

    [DisabledContent]
    public class BitterRoot : ItemBase
    {
        public override ItemDef ItemDef { get; set; } = Assets.LITAssets.LoadAsset<ItemDef>("BitterRoot");

        public static float rootIncrease = 4f;

        public static float rootCap = 0f;

        public override void AddBehavior(ref CharacterBody body, int stack)
        {
            body.AddItemBehavior<BitterRootBehavior>(stack);
        }

        public class BitterRootBehavior: CharacterBody.ItemBehavior, IStatItemBehavior
        {
            public void RecalculateStatsStart() { }
            public void RecalculateStatsEnd()
            {
                float rootTotal = 0;
                if (rootCap > 0)
                    rootTotal = Mathf.Min(rootIncrease * stack, rootCap);
                else
                    rootTotal = rootIncrease * stack;

                float rootGain = (rootTotal / 100) * (body.baseMaxHealth + (body.levelMaxHealth * (body.level - 1)));
                body.maxHealth += rootGain;
            }
        }
    }

Below is a technical code snippet on how most of the modules in MSU uses the disabled content attribute.

    //Grabs all the types in the assembly that inherits from PickupsModuleBase that inherits from ItemBase, and DONT have the DisabledContent attribute.
    public virtual IEnumerable<ItemBase> InitializeItems()
    {
        MSULog.LogD($"Getting the Items found inside {GetType().Assembly}...");
        return GetType().Assembly.GetTypes()
                       .Where(type => !type.IsAbstract && type.IsSubclassOf(typeof(ItemBase)))
                       .Where(type => !type.GetCustomAttributes(true)
                                .Select(obj => obj.GetType())
                                .Contains(typeof(DisabledContent)))
                       .Select(itemType => (ItemBase)Activator.CreateInstance(itemType));
    }