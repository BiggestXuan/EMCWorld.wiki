# EMCWorld API  
This wiki for modpack version: `0.1.0`  
  
Get INSTANCE : `biggestxuan.emcworld.api.EMCWorldAPI.getInstance();`  
|Modifier and Type|Method|
|-|-|
|static EMCWorldAPI|getInstance()|
|IUtilCapability|getUtilCapability(PlayerEntity player)|
|IPlayerSkillCapability|getPlayerSkillCapability(PlayerEntity player)|
|IItemTier|getGodWeaponTier()|
|IItemTier|getATMTier()|
|IItemTier|getVibraniumTier()|
|IItemTier|getUnobtainiumTier()|
  
# Item  
## Interface  
### ISpeedArmor  
`package biggestxuan.emcworld.api.item.equipment.armor`  
Equipment that implements this interface can increase the player's movement speed.  
  
Method:  
|Modifier and Type|Method|
|-|-|
|float|getSpeed(ItemStack stack)|

### IUpgradeableArmor
`package biggestxuan.emcworld.api.item.equipment.armor`  
Extends `IUpgradeableItem`  
Implementing this interface allows equipment upgrades,improve player's max health and modify players hurt rate.  
  
Method:  
|Modifier and Type|Method|
|-|-|
|double|hurtRate(ItemStack stack)|
|float|extraHealth(ItemStack stack)|

### IRangeAttackWeapon
`package biggestxuan.emcworld.api.item.equipment.weapon`  
Implementing this interface allows the weapon to have a range attack.
    
Method:  
|Modifier and Type|Method|
|-|-|
|double|getAttackRange(ItemStack stack)|

### IUpgradeableWeapon
`package biggestxuan.emcworld.api.item.equipment.weapon`  
Extends `IUpgradeableItem`,`IRangeAttackWeapon`,`IAdditionsDamageWeapon`  
Implementing this interface allows weapons to be upgraded while gaining additional damage.  
  
Method:  
|Modifier and Type|Method|
|-|-|
|double|getAttackRange(ItemStack stack)|
  
### IAdditionsDamageWeapon  
`package biggestxuan.emcworld.api.item.equipment.weapon`  
Implementing this interface allows weapons to get additions damage.  
  
Method:  
|Modifier and Type|Method|
|-|-|  
|float|getAdditionsDamage(ItemStack stack)|
  
### ICostEMCItem
`package biggestxuan.emcworld.api.item`  
Items that implement this interface can modify the item's EMC multiplier, such as using item attacks, death penalties, and picking up this item.  
  
Method:  
|Modifier and Type|Method|
|-|-|
|double|getEMCCostRate()|
|double|costEMCWhenAttack(ItemStack stack)|

### IDifficultyItem 
`package biggestxuan.emcworld.api.item`  
Items that implement this interface must be above the specified difficulty level to be acquired and used.  
  
Method:  
|Modifier and Type|Method|
|-|-|
|double|getDifficulty()|
|boolean|isHardcore()|

### IEMCRepairableItem
`package biggestxuan.emcworld.api.item`  
Items that implement this interface will automatically use EMC to repair items when the player is in the inventory.  
  
Method:  
|Modifier and Type|Method|
|-|-|
|long|getTickCost(ItemStack stack)|

### INeedLevelItem
`package biggestxuan.emcworld.api.item`  
Items that implement this interface must reach a certain professional level before they can be used.  
  
Method:  
|Modifier and Type|Method|
|-|-|
|double|getUseLevel(ItemStack stack)|

### IPlayerDifficultyItem
`package biggestxuan.emcworld.api.item`  
Items that implement this interface must reach a set level of difficulty throughout the game to be used.  
  
Method:  
|Modifier and Type|Method|
|-|-|
|double|requireDifficulty()|

### ISecondEMCItem
`package biggestxuan.emcworld.api.item`  
Items that implement this interface increase or decrease a certain amount of EMC per second in the player's inventory.  
  
Method:  
|Modifier and Type|Method|
|-|-|
|long|EMCModifySecond(ItemStack stack)|

### ISponsorItem
`package biggestxuan.emcworld.api.item`  
Items that implement this interface correspond to sponsors who see thanks.  
  
Method:  
|Modifier and Type|Method|
|-|-|
|default biggestxuan.emcworld.common.utils.Sponsors|getSponsor()|
 
### IUpgradeableItem
`biggestxuan.emcworld.api.item`  
Extends `ICostEMCItem`, `ISecondEMCItem`, `IEMCRepairableItem`  
Items that implement this interface can upgrade levels in the weapon upgrade core.  
  
Method:  
|Modifier and Type|Method|
|-|-|
|int|getMaxLevel()|
|int|getLevel(ItemStack stack)|
|void|setLevel(ItemStack stack, int level)|
|void|addLevel(ItemStack stack, int level)|
|void|lossLevel(ItemStack stack, int level)|
|default int|getWeightRequired(ItemStack stack)|
|default double|getEMCCostRate()|

### IUpgradeableMaterial
`package biggestxuan.emcworld.api.item`
Items that implement this interface can be used as materials in weapon upgrade cores.  
  
Method:  
|Modifier and Type|Method|
|-|-|
|default int|getWeight(ItemStack stack)|
|default double|breakWeaponRate()|

## Base Abstract Class  
### EMCWorldBaseItem  
This is a base class for EMCWorld, `EWItem` extends this class.  
Constructor:  
`public EMCWorldBaseItem()`  
`public EMCWorldBaseItem(Properties properties)`  
`public EMCWorldBaseItem(int rarity)`  
Method:  
|Modifier and Type|Method|
|-|-|
|private Rarity|getRarity(int r)|
|double|costEMCWhenAttack(ItemStack stack)|
|double|getEMCCostRate()|
  

### BaseCuriosItem  
`package biggestxuan.emcworld.api.item.base`  
  
Extend `EWItem`.   
Constructor:  
`public BaseCuriosItem(int durability)`
Method:  
|Modifier and Type|Method|
|-|-|
|boolean|isFireResistant()|
|double|getEMCCostRate()|
  
### BaseDifficultyItem  
`package biggestxuan.emcworld.api.item.base`  
  
Extend `EWItem`.  
All items inherited from this class require a world difficulty greater than or equal to the set difficulty to get.  
  
Constructor:  
`public BaseDifficultyItem(float difficulty,boolean isHardCore,TranslationTextComponent usage)`  
`public BaseDifficultyItem(float difficulty,boolean isHardCore)`  
`public BaseDifficultyItem(Properties properties)`  
  
Field:  
|Modifier and Type|Method|
|-|-|
|protected float|difficulty|
|protected boolean|isHardCore|
|protected TranslationTextComponent|usage|  

Method:  
|Modifier and Type|Method|
|-|-|
|float|getDifficulty()|
|boolean|isHardCore()|
|void|appendHoverText(@Nonnull ItemStack p_77624_1_, @Nullable World p_77624_2_, @Nonnull List<ITextComponent> p_77624_3_, @Nonnull ITooltipFlag p_77624_4_) |  

### BaseFestivalItem
`package biggestxuan.emcworld.api.item.base`  
  
Extends `BaseFoodItem`.  
Constructor:  
`public BaseFestivalItem(int h,float s,String info)`
  
Field:  
|Modifier and Type|Method|
|-|-|
|private String|info|
  
Method:
|Modifier and Type|Method|
|-|-|
|void|appendHoverText(@Nonnull ItemStack p_77624_1_, @Nullable World p_77624_2_, @Nonnull List<ITextComponent> p_77624_3_, @Nonnull ITooltipFlag p_77624_4_)|
|double|getEMCCostRate()| 

### BaseFoodItem  
`package biggestxuan.emcworld.api.item.base`  
  
Extends `EWItem`.
Constructor:  
`public BaseFoodItem(int hunger, int saturation)`  
`public BaseFoodItem(int hunger, float saturation,boolean hasCreativeTab)`  

### BaseModPackItem  
`package biggestxuan.emcworld.api.item.base`  
  
Extends `EWItem`. 
Constructor: 
`BaseModPackItem(String name,String usage)`
  
Field:  
|Modifier and Type|Method|
|-|-|
|private String|name|
|private String|usage|
  
Method:
|Modifier and Type|Method|
|-|-|
|void|appendHoverText(@Nonnull ItemStack p_77624_1_, @Nullable World p_77624_2_, @Nonnull List<ITextComponent> p_77624_3_, @Nonnull ITooltipFlag p_77624_4_)|

### BaseWeaponItem
`biggestxuan.emcworld.api.item.equipment.weapon`  
Extends `net.minecraft.item.SwordItem` implements `INeedLevelItem`  
Constructor:  
`public BaseWeaponItem(IItemTier tier,int damage,float damageSpeed)`  
  
Method:
|Modifier and Type|Method|
|-|-|
|boolean|isFireResistant()|
|net.minecraft.item.Rarity|getRarity(@Nonnull ItemStack stack)|

### BaseArmorItem
`package biggestxuan.emcworld.api.item.equipment.armor`  
  
Extends `net.minecraft.item.ArmorItem`.  
Constructor:  
`public BaseArmorItem(IArmorMaterial p_i48534_1_, EquipmentSlotType p_i48534_2_, Properties p_i48534_3_)`  
`public BaseArmorItem(IArmorMaterial p_i48534_1_, EquipmentSlotType p_i48534_2_)`
  
Method:
|Modifier and Type|Method|
|-|-|
|boolean|isFireResistant()|
|net.minecraft.item.Rarity|getRarity(@Nonnull ItemStack stack)|

### BaseEMCGodArmorItem
`package biggestxuan.emcworld.api.item.equipment.armor`  
  
Extends `BaseArmorItem` implements `IUpgradeableMaterial`,`IUpgradeableArmor`,`ISpeedArmor`.  
Constructor:  
`public BaseEMCGodArmorItem(IArmorMaterial p_i48534_1_, EquipmentSlotType p_i48534_2_)`  
`public BaseEMCGodArmorItem(IArmorMaterial p_i48534_1_, int p_i48534_2_) `  
  
Method:
|Modifier and Type|Method|
|-|-|
|double|costEMCWhenAttack(ItemStack stack)|
|long|getTickCost(ItemStack stack)|
|abstract long|EMCModifySecond(ItemStack stack)|
|int|getMaxLevel()|
|float|getSpeed(ItemStack stack)|
|int|getLevel(ItemStack stack)|
|void|setLevel(ItemStack stack, int level)|
|void|addLevel(ItemStack stack, int level)|
|void|lossLevel(ItemStack stack, int level)|
|int|getWeightRequired(ItemStack stack)|
|void|appendHoverText(@Nonnull ItemStack p_77624_1_, @Nullable World p_77624_2_, List<ITextComponent> p_77624_3_, @Nonnull ITooltipFlag p_77624_4_)|
|ITextComponent|getName(@Nonnull ItemStack p_200295_1_)|
|int|getWeight(ItemStack stack)|
|boolean|isEnchantable(ItemStack p_77616_1_)|
|abstract float|extraHealth(ItemStack stack)|
|abstract double|hurtRate(ItemStack stack)|
|static EquipmentSlotType|getType(int index)|

### BaseEMCGodWeapon
`package biggestxuan.emcworld.api.item.equipment.weapon`  
  
Extends `BaseWeaponItem` implements `IUpgradeableWeapon`, `IUpgradeableMaterial`, `vazkii.botania.api.mana.ILensEffect`  
Constructor:  
`public BaseEMCGodWeapon(float baseDamage,String name,int color)`  
  
Field:  
|Modifier and Type|Method|
|-|-|
|protected final float|baseDamage|
|private final String|name|
|private final int|color|  
  
Method:
|Modifier and Type|Method|
|-|-|
|@ZenCodeType.Method static int|getWeaponMaxLevel()|
|int|getMaxLevel()|
|int|getUseLevel(ItemStack stack)|
|boolean|canBeHurtBy(@Nonnull DamageSource p_234685_1_)|
|long|getTickCost(ItemStack stack)|
|abstract long|EMCModifySecond(ItemStack stack)|
|private double|getManaBurstSpeed(ItemStack stack)|
|int|getLevel(ItemStack stack)|
|void|setLevel(ItemStack stack, int level)|
|void|addLevel(ItemStack stack, int level)|
|void|lossLevel(ItemStack stack, int level)|
|abstract float|getAdditionsDamage(ItemStack stack)|
|abstract double|getAttackRange(ItemStack stack)|
|void|appendHoverText(@Nonnull ItemStack p_77624_1_, @Nullable World p_77624_2_, List<ITextComponent> p_77624_3_, @Nonnull ITooltipFlag p_77624_4_) |
|ITextComponent|getName(@Nonnull ItemStack p_200295_1_)|
|private int|getColor()|
|void|spawnManaBurst(PlayerEntity player)|
|abstract int|getEnchantmentValue()|
|ActionResult<ItemStack>|use(World p_77659_1_, PlayerEntity p_77659_2_, @Nonnull Hand p_77659_3_)|
|Rarity|getRarity(@Nonnull ItemStack p_77613_1_)|
|private float|getManaBurstDamage(ItemStack stack)|
|abstract double|costEMCWhenAttack(ItemStack stack)|
|void|inventoryTick(@Nonnull ItemStack p_77663_1_, @Nonnull World p_77663_2_, @Nonnull Entity p_77663_3_, int p_77663_4_, boolean p_77663_5_)|
|void|apply(ItemStack stack, BurstProperties props) |
|boolean|collideBurst(IManaBurst burst, RayTraceResult pos, boolean isManaBlock, boolean dead, ItemStack stack)|
|void|updateBurst(IManaBurst burst, ItemStack stack)|
|boolean|doParticles(IManaBurst burst, ItemStack stack)|

# Event
`package biggestxuan.emcworld.api.event;`  
  
All events extends PlayerEvent.  
### PlayerAddMaxLevelEvent
 
This event fired when player use item to add max professional level.  
It is not cancelable.  

|Modifier and Type|Method|
|-|-|
|int|getOriginalLevel()|
|int|getNowLevel()|

### PlayerCostEMCEvent  
This event fired when player cost emc,such as attacking mob,hurt damage,use hoe etc.  
Use transmutation table don't fire this event.  
This event is not cancelable.  

|Modifier and Type|Method|
|-|-|
|long|getEMC()|

### PlayerGetXPEvent  
This event fired when player get professional exp.  
You can modify exp amount.  
This event is not cancelable.  
|Modifier and Type|Method|
|-|-|
|int|getAmount()|
|void|setAmount(int value)|
  
### PlayerUpgradeItemEvent  
This event fired when player upgrade weapons or armors.It will not fire it himself.  
This event has two subclasses.   
|Modifier and Type|Method|
|-|-|
|ItemStack|getItem()|
|double|getBreakChance()|
|double|getSuccessChance()|
|biggestxuan.emcworld.common.blocks.WeaponUpgradeBlock.WeaponUpgradeBlockTileEntity|getTile()|
  
#### Pre  
This event fired when player pressing shift key right on weapon upgrade core.  
You can modify success chance or break item chance.  
|Modifier and Type|Method|
|-|-|
|void|setSuccessChance(double chance)|
|void|setBreakChance(double chance)|
  
#### After  
This event fired when the weapon is upgraded.
  
|Modifier and Type|Method|
|-|-|
|boolean|isBreakItem()|
|boolean|isSucceed()|
  

# Recipe  
### Update Recipe  
`package biggestxuan.emcworld.api.recipe;`

Interface `IUpdateRecipe`

Use enum implements this interface to add UpdateRecipe.  
If recipe level reach 1,this recipe only craft by Advanced Update Core.  
Input and Output amount always only 1.  
Not supported JEI Plugin.  
  
|Modifier and Type|Method|
|-|-|
|ItemStack|getInput()|
|ItemStack|getOutput()|
|long|costEMC()|
|default int|recipeLevel() {return 0;}|

### Infuser Recipe  
You can use datapack or CraftTweaker to add a infuser recipe.  
Datapack:  
```
{
  "type": "emcworld:infuser",
  "ingredients": [
    {
      "item": "minecraft:coal"
    }
  ],
  "output": {
    "item": "minecraft:diamond"
  },
  "craftLevel": 1,
  "costEMC": 7500,
  "costTime": 100
}
```
### Steel Furnace Recipe  
You can use datapack or CraftTweaker to add a Steel Furance recipe.  
Datapack:  
```
{
  "type": "emcworld:steel_furnace",
  "ingredients": [
    {
      "item": "mekanism:enriched_iron"
    }
  ],
  "output": {
    "item": "mekanism:dust_steel"
  },
  "time": 200
}
```