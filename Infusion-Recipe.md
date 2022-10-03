## Add recipe  
`<recipetype:mythicbotany:infusion>.addRecipe(String name, IItemStack output, IIngredient[] inputs, int mana, int fromColor, int toColor);`
|params|mean|
|--|--|
|String name|Recipe name|
|IItemStack output|Output item|
|IIngredient[] inputs|Input item|
|int mana|This recipe will cost how much mana|
|int fromColor|Color when you start making|
|int toColor|End the color at the time of making|

## Remove recipe  
Remove this recipe according to the output item.  
  
`<recipetype:mythicbotany:infusion>.removeRecipe(IItemStack output);`  