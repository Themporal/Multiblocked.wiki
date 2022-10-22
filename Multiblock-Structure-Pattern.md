**Pattern** is arguably the most complex thing in Multiblocked. If you want to simply build a multiblock, setting up an automatic build may not require a complete understanding of it. But if you want to make more complex multiblocks, the content of this page is quite important.

Don't worry about it. This page tries to instruct users how to set pattern in simple terms.

# Multiblock Structure Patterns

The multiblock used in the following example is an **electric assembler**. The machine uses **Pedestals** as item inputs and outputs. It also makes use of tanks to input fluids. You will learn how to edit **Predicates** and how to add them.

![build](https://user-images.githubusercontent.com/38329479/197335798-7edda92e-3a8d-4b03-a363-19a4db644afc.png)

### Adding a symbol

There are also **Symbols**, these are used to tell the multiblock which blocks use which **Predicates**. When you create a multiblock, every type of block gets their own **symbol** and each symbol gets their own **Predicate**. You can add symbols by clicking **Add** `*2`.

Start by opening the multiblock in the blueprint table, go to Structure Pattern Setup `S4` and click **Pattern Settings**. There are 3 tabs here, there is the **Pattern** tab, the **Predicate** tab and the **JSON** tab. 

We are going to start by adding a symbol so click **Add** `*2`, you'll see that one extra symbol has been added. Now click a block you want to add the symbol to and then click the symbol, now you've added that symbol to the block. Do the same thing for the other 3 middle blocks on the side.

![tabs](https://user-images.githubusercontent.com/38329479/197336299-778fe917-0d37-4f68-b8ac-eccaf68f6b81.png)

### Adding a Predicate

To add a new **Predicate** simply click the **+** button `*1`. Now scroll down and click on the **Predicate Setting** button `*2`. Now you can replace the barrier block with a energy input hatch using JEI and edit the other settings as you wish.

![addPredicate](https://user-images.githubusercontent.com/38329479/197337005-9318f44c-8bd7-477e-9a0d-fc11635ed521.png)
![editPredicate](https://user-images.githubusercontent.com/38329479/197337070-50c15c88-33ab-4827-9dfc-8efac28d6bdd.png)

### Adding a Predicate to Symbol

Click on a block that uses the **Symbol** you want to add a predicate to. Now select the **Predicate** `*1` you want to add to the symbol. You can now click on the Arrow button `*2` to add the predicate to the symbol. Repeat this to add the newly created **Predicate** as well.

![addPredicateToSymbol](https://user-images.githubusercontent.com/38329479/197337206-1969e346-e9e9-4fe0-abb4-fc1dfeda2d72.png)

### Minimum and Maximum count

If you want the possibility for players to choose how many inputs/outputs or other blocks they want to place. You can use **Min** and **Max** count settings in **Predicates**. 

_Tip: Make sure you add a replacement **Predicate** to the symbol (AIR/ANY)!_

Click on a Fluid Tank. Since not all recipes require a tank and some will require 4 tanks the player can choose whether to place 0 up to 4 Fluid Tanks. Start by adding the **AIR** **Predicate** to the symbol. Now click the **Fluid Tank Predicate** and click the predicate setting button. Click on **Min** `*1` and set it to 0, now click on **Max** `*2` and set it to 4

![maxmin](https://user-images.githubusercontent.com/38329479/197337848-5b825664-eb4b-4094-808f-e0a1a3a71ce9.png)
