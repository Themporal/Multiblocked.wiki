KubeJS can be used to add recipes to multiblocks. We assume you have a decent knowledge of KubeJS. For more information about KubeJS you can visit their wiki [here](https://mods.latvian.dev/books/kubejs).

# KubeJS adding Recipe

Multiblocked recipes like all KubeJS recipes are added in the `server_scripts` folder.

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