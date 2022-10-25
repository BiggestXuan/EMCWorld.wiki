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

# Recipe  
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