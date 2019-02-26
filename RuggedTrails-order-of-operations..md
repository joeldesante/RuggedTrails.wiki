# In what order do blocks degrade?

Block degradation in RuggedTrails is based off an order of operations. By default the plugin's order looks a bit like this:

* **Stone, Andesite, Diorite, Granite, Grass**
* **Cobblestone**
* **Coarse Dirt** (I skip gravel so that I don't have to deal with canceling the physics update for now)
* **Dirt** (If dirt is near grass it may turn back to grass which will allow for cyclical paths)

At first glance, this may or may not make any sense, but after some background, it will become clear how this works.

The first bullet point lists ALL top level materials. If a player steps on these blocks, there is no possibility that the block will degrade into one of those materials.

Next, you have secondary materials. If a player steps on to a top-level material that decides to change it will immediately turn into one of the second level materials. This pattern continues for as long as you would like.

[TODO: MENTION ALTERNATE DEGRADATION PATHS]

***

Here is an example of a potential custom degradation path:
```
main_path:
     - DIAMOND_BLOCK, DIAMOND_ORE
     - GOLD_BLOCK, GOLD_ORE
     - IRON_BLOCK
     - STONE
     - WOOD
```

_It should be noted that custom degradation paths are not yet implemented. This example is subject to change._
