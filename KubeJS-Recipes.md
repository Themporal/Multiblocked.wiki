KubeJS can be used to add recipes to multiblocks. We assume you have a decent knowledge of KubeJS. For more information about KubeJS you can visit their wiki [here](https://mods.latvian.dev/books/kubejs).

# KubeJS adding Recipe

Multiblocked recipes like all KubeJS recipes are added in the `server_scripts` folder.

A list of everything Recipe related Multiblock adds to KubeJS.
```js
// Input and Output
 // Items
  .inputItem('Item').ignoreNBT()) 
  .outputItem('Item').ignoreNBT())
  .inputItems('Item1', 'Item2')
  .outputItems('Item1', 'Item2')
 // Fluids
  .inputFluid('Fluid')
  .outputFluid('Fluid')
 // Stress
  .inputStress(int)
  .outputStress(int)
 // Mana
  .inputMana(int)
  .outputMana(int)

// Alter Input and Output (place before the input or output to alter them)
  .setChance(int) // int <= 1
  .setPerTick(boolean) // Switch perTick on/off

// Recipe conditions
  .thunder(1)
  .dimension('Dimension')
  .biome('Biome')
  .yLevel(int, int)
  .text('')

// Data
  .data({})
  .duration(int)
```

```js
onEvent('recipes', event => {
    //Start the recipe by getting the RecipeMap for your Multiblock
    event.recipes.multiblocked.multiblock("RecipeMap HERE")
        .inputItem('minecraft:cobblestone')
        .setPerTick(true)
        .inputFE(10)
        .setPerTick(false)
        .outputItem('minecraft:stone')
        .duration(100)
})
```