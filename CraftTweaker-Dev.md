This wiki for EMCWorld version `0.1.0`  
# Recipes  
## CraftTweaker API
  //TODO
## CraftTweaker Integrations  
- You should use `<recipetype:modid:typename>` to use!  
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

# Loot Tables  