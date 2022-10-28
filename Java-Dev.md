# EMCWorld API  
This wiki for modpack version: `0.1.0`  
  
Get INSTANCE : `biggestxuan.emcworld.api.getInstance();`  
|Modifier and Type|Method|
|-|-|
|static EMCWorldAPI|getInstance()|
|IUtilCapability|getUtilCapability(PlayerEntity player)|
|IPlayerSkillCapability|getPlayerSkillCapability(PlayerEntity player)|
|IItemTier|getGodWeaponTier()|
|IItemTier|getATMTier()|
|IItemTier|getVibraniumTier()|
|IItemTier|getUnobtainiumTier()|
  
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

# Item  
## Base Abstract Class  
### BaseCuriosItem
Extend EWItem.  
Constructor:  
`public BaseCuriosItem(int durability)`
Method:  
|Modifier and Type|Method|
|-|-|
|@Override boolean|isFireResistant()|
|@Override double|getEMCCostRate()|
  
### BaseDifficultyItem
Extend EWItem.  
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
|@Override void|appendHoverText(@Nonnull ItemStack p_77624_1_, @Nullable World p_77624_2_, @Nonnull List<ITextComponent> p_77624_3_, @Nonnull ITooltipFlag p_77624_4_) |  

### BaseFestivalItem
Extends BaseFoodItem.  
Constructor:  
`public BaseFestivalItem(int h,float s,String info)`
  
Field:  
|Modifier and Type|Method|
|-|-|
|private String|info|
  
Method:
|Modifier and Type|Method|
|-|-|
|@Override void|appendHoverText(@Nonnull ItemStack p_77624_1_, @Nullable World p_77624_2_, @Nonnull List<ITextComponent> p_77624_3_, @Nonnull ITooltipFlag p_77624_4_)|
|@Override double|getEMCCostRate()| 

### BaseFoodItem  
Extends EWItem.
Constructor:  
`public BaseFoodItem(int hunger, int saturation)`  
`public BaseFoodItem(int hunger, float saturation,boolean hasCreativeTab)`  

### BaseModPackItem  
Extends EWItem.  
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
|@Override void|appendHoverText(@Nonnull ItemStack p_77624_1_, @Nullable World p_77624_2_, @Nonnull List<ITextComponent> p_77624_3_, @Nonnull ITooltipFlag p_77624_4_)|

### BaseArmorItem
Extends net.minecraft.item.ArmorItem.
Constructor:  
`public BaseArmorItem(IArmorMaterial p_i48534_1_, EquipmentSlotType p_i48534_2_, Properties p_i48534_3_)`  
`public BaseArmorItem(IArmorMaterial p_i48534_1_, EquipmentSlotType p_i48534_2_)`
  
Method:
|Modifier and Type|Method|
|-|-|
|@Override boolean|isFireResistant()|
|@Override net.minecraft.item.Rarity|getRarity(@Nonnull ItemStack stack)|

### BaseEMCGodArmorItem
Extends BaseArmorItem implements IUpgradeableMaterial,IUpgradeableArmor,ISpeedArmor.  
Constructor:  
`public BaseEMCGodArmorItem(IArmorMaterial p_i48534_1_, EquipmentSlotType p_i48534_2_)`  
`public BaseEMCGodArmorItem(IArmorMaterial p_i48534_1_, int p_i48534_2_) `  
  
Method:
|Modifier and Type|Method|
|-|-|
|@Override double|costEMCWhenAttack(ItemStack stack)|
|@Override long|getTickCost(ItemStack stack)|
|abstract long|EMCModifySecond(ItemStack stack)|
|@Override int|getMaxLevel()|
|@Override float|getSpeed(ItemStack stack)|
|@Override int|getLevel(ItemStack stack)|
|@Override void|setLevel(ItemStack stack, int level)|
|@Override void|addLevel(ItemStack stack, int level)|
|@Override void|lossLevel(ItemStack stack, int level)|
|@Override int|getWeightRequired(ItemStack stack)|
|@Override void|appendHoverText(@Nonnull ItemStack p_77624_1_, @Nullable World p_77624_2_, List<ITextComponent> p_77624_3_, @Nonnull ITooltipFlag p_77624_4_)|
|@Override ITextComponent|getName(@Nonnull ItemStack p_200295_1_)|
|@Override int|getWeight(ItemStack stack)|
|@Override boolean|isEnchantable(ItemStack p_77616_1_)|
|abstract float|extraHealth(ItemStack stack)|
|abstract double|hurtRate(ItemStack stack)|
|static EquipmentSlotType|getType(int index)|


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