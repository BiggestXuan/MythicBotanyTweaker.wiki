## Import
`import mods.mythicbotany.CTRunePosition;`  

  
## Get CTRunePosition Object  

### Dynamic Get  

`new CTRunePosition(IIngredient item, int x, int y, boolean consume);`  

### Static Get  

`CTRunePosition.getPosition(IIngredient item, int x, int y, boolean consume);`  

|params|mean|
|--|--|
|IIngredient item|This item|
|int x|X Position|
|int y|Y Position|
|boolean consume|Whether or not to consume this item when crafting|  

## Add Rune Ritual Recipe  
`<recipetype:mythicbotany:rune_ritual>.addRecipe(String name, IIngredient centerRunes,CTRunePosition[] runes, int mana, int ticks, IIngredient[] inputs, IItemStack[] outputs);`

|params|mean|
|--|--|
|String name|This recipe name|
|IIngredient centerRunes|The center item|
|CTRunePosition[] runes|Item around|
|int mana|Cost mana|
|int ticks|Cost ticks|
|IIngredient[] inputs|Items input|
|IItemStack[] outputs|Items output|  

## Remove Rune Ritual Recipe  
`<recipetype:mythicbotany:rune_ritual>.removeRecipe(String recipeName);`
Delete the recipe according to its name.