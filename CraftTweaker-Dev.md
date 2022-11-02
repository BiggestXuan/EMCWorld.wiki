This wiki for EMCWorld version `0.1.0`  
# Recipes  
## CraftTweaker API
### Astral Sorcery
Add a Astral Altar Recipe.  
`function astralAltarRecipe(input as IIngredient[][],output as IItemStack,level as int) as void`  
  
Add a Block Transmutation Recipe.  
`function astralTransmutationRecipe(input as MCBlockState,output as MCBlock) as void`  
  
Add a Infusion Recipe.  
`function astralInfusionRecipe(input as IIngredient,output as IItemStack) as void`  
  
Remove Astral Altar Recipes.  
`function removeAstralAltarRecipe(item as IItemStack[]) as void`  
  
Remove a Block Transmutation Recipe.  
`function removeAstralTransmutationRecipe(input as MCBlockState) as void`

### Blood Magic
Add a Blood Altar Recipe.  
`function bloodAltarRecipe(input as IIngredient,output as IItemStack,costs as int,level as int) as void`  
  
Modify Blood Altar Recipe.(In fact, this recipe is deleted according to the output and then added, and the same is true below)  
`function modifyAltarRecipe(input as IIngredient,output as IItemStack,costs as int,level as int) as void`  
  
Add a Tartaric Forge Recipe.  
`function tartaricForgeRecipe(input as IIngredient[],output as IItemStack,m as double,c as double) as void`  
  
Add a Reaction Chamber Recipe.  
`function reactionChamberRecipe(input as IIngredient,output as IItemStack,inputFluid as IFluidStack,outputFluid as IFluidStack,tool as IIngredient,addedItems as MCWeightedItemStack[]) as void`  
  
Add a Alchemal Table Recipe.  
`function alchemalTableRecipe(input as IIngredient[],output as IItemStack,cost as int,tier as int) as void`  
  
Add a Alchemal Array Recipe.  
`function alchemalArrayRecipe(base as IIngredient,added as IIngredient,output as IItemStack) as void`  
  
Remove Alchemal Table Recipes.  
`function removeAlchemalTableRecipe(input as IItemStack[]) as void`  
  
Remove Tartaric Forge Recipes.  
`function removeTartaricForgeRecipe(input as IItemStack[]) as void`  
  
  
- From here, the input item in the latter part is `ItemStack`, because I did not pay attention to this problem when I first wrote it, so you need to pay attention. `ItemStack` can be converted to `IItemStack` by `ItemStack.asIItemStack()`  
  
  
### Botania  
Add a mana Infusion Recipe.  
`function manaInfusionRecipe(input as Ingredient,output as ItemStack,mana as int) as void`  
  
Add a Rune Altar Recipe.  
`function runeAltarRecipe(input as IIngredient[],output as IItemStack,mana as int) as void`  
  
Add a Terra Plate Recipe.  
`function terraPlateRecipe(input as IIngredient[],output as IItemStack,mana as int) as void`  
  
Modify Rune Altar Recipe.  
`function modifyRuneAltarRecipe(input as IIngredient[],output as IItemStack,mana as int) as void`  
  
Remove Mana Infusion Recipes.  
`function removeManaInfusionRecipe(input as ItemStack[]) as void`  
  
Remove Rune Altar Recipe.  
`function removeRuneAltarRecipe(output as IItemStack) as void`  
  
### EMCWorld  
#### Static class
```
public class emcOres{
    public var item as ItemStack;
    public var rate as int;

    public this(item as ItemStack,rate as int){
        this.item = item;
        this.rate = rate;
    }

    public getItem() as ItemStack{
        return this.item;
    }

    public getRate() as int{
        return this.rate;
    }
}
```
  
Make EMC Gem Ores support Mekanism's ores processing.  
`function emcOreProcessing(ore as emcOres) as void`  
  
Add a EMCWorld Infuser Recipe.  
`function infuserRecipe(input as IIngredient[],output as IItemStack,time as int,emc as int,level as int) as void`  
  
Add a MythicBotany Infuser Recipe.  
`function mythicInfuserRecipe(input as IIngredient[],output as IItemStack,mana as int,color as int,color1 as int) as void`  
  
Add a Steel Furnace Recipe.  
`function steelFurnaceRecipe(input as IIngredient[],output as IItemStack,time as int) as void`  
  
### Extended Crafting
Add a Ender Crafting Recipe.  
`function enderCraftingRecipe(input as IIngredient[][],output as IItemStack) as void`  
  
`function enderCraftingShapelessRecipe(input as IIngredient[],output as IItemStack) as void`  
  
Add a Extended Table Crafting Recipe.  
`function extendedCraftingShapedRecipe(input as IIngredient[][],output as IItemStack,tier as int) as void`  
  
`function extendedCraftingShapelessRecipe(input as IIngredient[],output as IItemStack,tier as int) as void`  
  
Add a Combination Recipe.  
`function extendedCombinationRecipe(input as IIngredient[],output as IItemStack) as void`  
  
Add a Compression Recipe.  
`function extendedCompressionRecipe(input as IIngredient,output as IItemStack,amount as int,addon as int) as void`  
  
Modify a Compression Recipe.  
`function modifyExtendedCompressionRecipe(input as IIngredient,output as IItemStack,amount as int,addon as int) as void`
- Addon can be any number, only use get different recipe name.  
  
Remove a Compression Recipe.  
`function removeCompressionRecipe(output as IItemStack) as void`  
  
### Mekanism
Definition:  
|Name|Package|
|--|--|
|IFluidStack|crafttweaker.api.fluid.IFluidStack|
|GasStack|mods.mekanism.api.chemical.GasStack|
|SlurryStack|mods.mekanism.api.chemical.SlurryStack|
|PigmentStack|mods.mekanism.api.chemical.PigmentStack|
|InfusionStack|mods.mekanism.api.chemical.InfusionStack|
  
Explain:  
|Params|Explain|
|--|--|
|addon as string|Additional recipe names are provided to distinguish between recipes of the same type|
|rate as string|Additional multiplier for output items|
  
```
function DLRecipeSlurry(input as ItemStack,gasInput as GasStack,output as SlurryStack,addon as string) as void  
function DLRecipeGas(input as ItemStack,gasInput as GasStack,output as GasStack) as void  
function washingRecipe(fluid as IFluidStack,input as SlurryStack,output as SlurryStack) as void  
function crystallizingRecipe(slurry as SlurryStack,output as ItemStack) as void  
function crystallizingGasRecipe(slurry as GasStack,output as ItemStack) as void  
function injectingRecipe(input as ItemStack,output as ItemStack,rate as int) as void  
function purifyingRecipe(input as ItemStack,output as ItemStack,rate as int) as void  
function crushingRecipe(input as ItemStack,output as ItemStack,rate as int) as void  
function enrichingRecipe(input as ItemStack,output as ItemStack,rate as int) as void  
function combiningRecipe(input as ItemStack,extra as ItemStack,output as ItemStack) as void  
function blastRecipe(output as ItemStack,input as ItemStack) as void  
function infusionConversionRecipe(input as ItemStack,output as InfusionStack) as void  
function compressingRecipe(input as ItemStack,output as ItemStack) as void  
function pigmentRecipe(input as ItemStack,output as PigmentStack) as void  
function metallurgicInfusingRecipe(input as ItemStack,inputInfuse as InfusionStack,output as ItemStack) as void  
```
  
It is used to add multiple production lines to ores that do not support Mekanism.  
`function addNormalOreProceRecipe(i_117525_0 as ItemStack,dirty_slurry as SlurryStack,clean_slurry as SlurryStack,crystal as ItemStack,shard as ItemStack,clump as ItemStack,dirty_dust as ItemStack,dust as ItemStack,ingot as ItemStack)as void`  
  
Remove recipe:  
```
function removeInfusionRecipe(name as string[]) as void  
function removeCompressedRecipe(input as string[]) as void  
function removeReactionRecipe(input as string[]) as void  
function removeMetallurgicRecipe(input as string[]) as void
```
### Nature Aura  
Add a Nature Altar Recipe.  
`function natureAltarRecipe(input as IIngredient,output as ItemStack,type as int,aura as int) as void`  
Type: 1 -> `"overworld"`; 2 -> `"nether"`; 3 -> `"end"` ; 4 -> `"other"`  
  
Add a Offering Recipe.  
`function offeringRecipe(input as IIngredient,input1 as IIngredient,output as IItemStack) as void`  
  
Add a Nature Spawner Recipe.  
`function natureSpawnerRecipe(input as IIngredient[],aura as int,entity as MCEntityType,name as string) as void`  
  
Add a Tree Ritual Recipe.  
`function treeRitualRecipe(inputs as IIngredient[],sapling as IIngredient,output as IItemStack) as void`  

Remove Nature Altar Recipes.  
`function removeNatureAltarRecipe(output as IItemStack[]) as void`  
  
Remove Tree Ritual Recipes.  
`function removeTreeRitualRecipe(output as IItemStack[]) as void`  
  
Remove Offering Recipes.  
`function removeOfferingRecipe(output as IItemStack[]) as void`  

### Minecraft  
Add a CraftShaped Recipe.  
`function addCraftShapedRecipe(input as IIngredient[][],output as ItemStack,addon as string) as void`  
  
Add a CraftShaped Recipe, but not provided recipe name.  
`function addCraftShapedRecipeNoName(input as IIngredient[][],output as ItemStack) as void` 
   
Add a CraftShapeless Recipe.  
`function addCraftShapelessRecipe(input as IIngredient[],output as ItemStack) as void`  
  
Modify a CraftShaped Recipe.  
`modifyShapedRecipe(input as IIngredient[][],output as ItemStack) as void`  
  
Modify a CraftShapeless Recipe.  
`function modifyShapelessRecipe(input as IIngredient[],output as ItemStack) as void`
  
Remove Furnace Recipe according recipe name.  
`function removeFurnaceRecipeByName(name as string[]) as void`  
  
Remove Crafting Table Recipes.  
`function removeCraftRecipe(input as ItemStack[]) as void`  

And then,but use IItemStack.  
`function removeRecipe(input as IItemStack[]) as void`  
  
Remove Crafting Recipes by recipe name.  
`function removeCraftRecipeByName(input as string[]) as void`  
  
Remove Furnace Recipes.  
`function removeFurnaceRecipe(input as ItemStack[]) as void`  
  
Add a Furnace Recipe.  
`function furnaceRecipe(name as string,output as ItemStack,input as ItemStack,exp as double,time as int) as void`  
  
Add a Furnace Recipe, but not provide recipe name.  
`function furnaceRecipeNoName(output as ItemStack,input as ItemStack,nya as int) as void`  
  
Give recipe a stage.  
`function modifyStageRecipe(input as IIngredient[][],output as ItemStack,stage as string) as void`  
  
Add a nugget and ingot together recipe.  
`function addNuggetAndIngotRecipe(nugget as ItemStack,ingot as ItemStack) as void`  
  
Add a Nugget and block together recipe.  
`function addNuggetAndBlockRecipe(nugget as ItemStack,ingot as ItemStack,block as ItemStack) as void`  
  
Add many items together recipes.  
`function craftTogether(input as ItemStack[]) as void`  
  
Add a smithing recipe.  
`function smithingRecipe(input as IIngredient,input1 as IIngredient,output as IItemStack) as void`  
  
Remove a smithing recipe.  
`function removeSmithingRecipe(output as IItemStack) as void`  
  
Add Armor Crafting Recipes.  
```
function helmetRecipe(i as IItemStack,output as ItemStack) as void  
function chestRecipe(i as IItemStack,output as ItemStack) as void  
function legRecipe(i as IItemStack,output as ItemStack) as void  
function bootRecipe(i as IItemStack,output as ItemStack) as void  
```

## CraftTweaker Integrations  
- You should use `<recipetype:modid:typename>`!  
### Nature Aura Altar  
  
ZenCodeType.Method:  
  
`void addRecipe(String name, IItemStack output, IIngredient input,int type,int aura)`  
  
`void removeRecipe(IItemStack output)`

### EMCWorld Infuser
  
ZenCodeType.Method: 
   
`void addRecipe(String name, IIngredient[] input, IItemStack output,int level,int time,int costEMC)`  

### MythicBotany Infusion  

[Here](https://github.com/BiggestXuan/MythicBotanyTweaker/wiki)

### Nature Aura Offering
  
ZenCodeType.Method: 
   
`void addRecipe(String name, IIngredient input, IIngredient input1, IItemStack output)`  
  
`void removeRecipe(IItemStack output)`  

### Nature Aura Spawning
  
ZenCodeType.Method: 
   
`void addRecipe(String name, MCEntityType entity, int aura, int time, IIngredient... inputs)`

### EMCWorld Steel Furance
  
ZenCodeType.Method: 
   
`void addRecipe(String name, IIngredient[] inputs, IItemStack output,int ticks)`  
  
`void removeRecipeByName(String recipeName)`

### Nature Aura Tree Ritual
  
ZenCodeType.Method: 
   
`void addRecipe(String name, IIngredient tree,IItemStack output,IIngredient... ingredients)`
  
### Crock Pot  
  
#### CrTFoodValue  
`import mods.emcworld.CrTFoodValue;`  
  
ZenCodeType.Constructor: 
  
`CrTFoodValue()`  
  
ZenCodeType.Method:  
  
`CrTFoodValue put(String Category,float value)`
  
ZenCodeType.Method:  
  
`com.sihenzhang.crockpot.base.FoodValues get()`
  
#### Crock Pot Value Definition  
  
ZenCodeType.Method:  
`void addRecipe(String name, IIngredient item, CrTFoodValue values, boolean isTag)`  
  

# Loot Tables  
Add item(s) to any loot table.   
  
`function modifyLootTable(input as IItemStack,base as float,rl as MCResourceLocation) as void`