This page mainly covers MBD's visual editor. To see how to use CraftTweaker for more detailed control, please see the CT Section (TODO).

All multiblock definitions will be saved in the folder `"./multiblocked/definition/controller/"`.

Let's demonstrate the visual editor by making an example electric blast furnace machine. The machine will use energy to smelt items into other items or fluids.

***
### 1. Build your multiblock

First place down your multiblock's structure, and use the Blueprint right click to select the area of the structure. This will save the structure onto the Blueprint item.

_Tip: shift-right click to remove selected area!_

![Multiblock build in world](https://github.com/Themporal/Images/blob/main/basic_ebf/controller_build.png?raw=true)

### 2. Build the Blueprint Table

Place the **Blueprint Table** down and insert the **Blueprint **into the table by simply adding the blueprint to the **Blueprint Table**'s drawer. The **Blueprint Table** is the core of MBD, you can configure nearly everything about your multiblocks through this multiblock. For how to build it, you can refer via **JEI **or use **Builder **to right-click on the controller for automatic building.

![Multiblocked Blueprint Table](https://user-images.githubusercontent.com/18493855/162575210-75cfda22-db37-432f-b46a-e50b3a43faeb.png)

### 3. Create multiblock

1. Right-click the **Blueprint Table** to open the GUI
2. Select **Controller**
3. Select the blueprint you want to use `*1`
4. Select which block you want the controller of the multiblock to be `*2` as well as selecting a default face for it, the facing cannot be of the Y-axis (up/down) 
5. Select **Create a controller for Specified Blueprint** `*3`

_Tip: You can open the `"./multiblocked/definition/controller/"` folder by clicking **Open Folder** `*4`!_

![Controller Creation](https://github.com/Themporal/Images/blob/main/basic_ebf/controller_creation.png?raw=true)

### 4. Register multiblock

This is where you can se up all the details of your multiblock controller. From the definition to the stacksize and even whether the multiblock is formed by clicking the controller with an item.

![multiblock controller registry](https://github.com/Themporal/Images/blob/main/basic_ebf/controller_registry.png?raw=true)

* `Registry Name`: controller's registry name must be unique, the format is as follows **group:name**, be sure to set it first each time you create a new multiblock.
* `rotateState`: whether the multiblock's controller is allowed to be rotated, and the relative position of the multiblock would be determined by the controller's front face. If set to **NON_Y_AXYS**, the copntroller can face **North**, **East**, **South** and **West**. If set to **none**, the controller always faces **North**, and there is no orientation restriction for formed checking.
* `showInJei`: whether to display this multiblock in JEI.
* `isOpaqueCube`: this is an **important** property, if your model (renderer) is not **opaque** please do not check it, otherwise it can cause render issues. Check it for better performance (face culling, etc., although not as necessary) when you are sure your model is made of complete full blocks.
* `hasDynamicShape`: **???????**
* `hasCollision`: If disabled, players and other entities will be able to go trough the controller.
* `destroyTime`: How long it takes for the player to mine this block.
* `explosionResistance`: How resistant it is to explosions.
* `speedFactor`: How fast entities will walk/run on this block.
* `jumpFactor`: How high entities will jump on this block
* `friction`: **???????**
* `harvestLevel`: This determines the harvestlevel needed to mine this block.
* `stackSize`: How many items will fit into one stack.
* `tabGroup`: **???????**
* `needCatalyst`: If **false**, the multiblock is formed automatically. Otherwise, the player would need to provide a **catalyst** and right-click the controller to trigger the multiblock to be formed. You can set the catalyst by dragging from **JEI** into **Catalyst**. (Please note that JEI mustn't be in cheat mode)
* `consumeCatalyst`: If the catalyst is needed, whether to consume the catalyst (consume one).

### 5. Controller and Multiblock visuals

This is where you can change how the controller and multiblock look and sound. There is a list of build in status types `*1`. Each type follows the settings from the previous types unless they are altered (**suspend** > **working** > **idle** > **unformed**)

![Controller and Multiblock visuals](https://github.com/Themporal/Images/blob/main/basic_ebf/controller_visuals.png?raw=true)

* `unformed`: Renderer for the mutliblock **controller** block.
* `idle`: Renderer for when the multiblock is **build** but isn't active.
* `working`: Renderer for when the multiblock is **build** and **active**.
* `suspend`: Renderer for when the multiblock is **build** but the recipe was stopped during the process.