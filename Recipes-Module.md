The recipes module is designed to add new ways to craft.



## Features

The tweaks module currently contains the following features:



### Anvil Smashing

<img src="/KnightMiner/Inspirations/wiki/images/recipes/anvil_smash.png" width="50%" alt="Anvils breaking glass and smashing cobblestone">

Anvils landing on blocks may modify the block. Glass is broken, stone is smashed into cobblestone, and many other interactions are added by default.

The config file supports adding new smashing and removing default ones.



### Cauldron Brewing

<img src="/KnightMiner/Inspirations/wiki/images/recipes/cauldron_brewing.png" width="50%" alt="Brewing a strength potion in a cauldron">

Right clicking a cauldron which is over a fire block with brewing ingredients will now brew potions inside the cauldron. Any type of potion can be brewed using the same ingredients as a brewing stand.

After brewing, the cauldron can be right clicked with a regular glass bottle, a new splash potion bottle or lingering potion bottle, or arrows to put the potion in a usable form.

Since this feature adds a tile entity to cauldrons, it prevents them from being moved by pistons. For a block with similar behavior, check out the redstone barrel from the utility module.



### Cauldron Dyeing

<img src="/KnightMiner/Inspirations/wiki/images/recipes/cauldron_dyeing.png" width="50%" alt="Dyeing leather armor in a cauldron">

Right clicking a cauldron with dyes will dye the water the color of the dye. If the water is already dyed, the colors will mix. Dyed water can either be used to dye leather armor by right clicking the cauldron with the armor, or can be bottled.

If the cauldron contains just a single dye rather than multiple dyes mixed, it can additionally be used to dye wool and the bottle of the dyed water functions as a dye itself.



### Cauldron Stew

<img src="/KnightMiner/Inspirations/wiki/images/recipes/cauldron_stew.png" width="50%" alt="Making stew in a cauldron">

Mushroom, rabbit, and beetroot stew can all be made in a cauldron. Simply right click the proper ingredients into a water filled cauldron above fire. (mushroom and rabbit stew will require some pre-crafting). If the water is already dyed, the colors will mix.

In addition, this feature adds the ability for more recipes using fluids other than water to be added using the API.



### Dyed Water Bottles

<img src="/KnightMiner/Inspirations/wiki/images/recipes/dyed_bottle.png" width="50%" alt="Crafting green from yellow and blue">

Right clicking a cauldron filled with dyed water allow storing it in a bottle. If the water is pure, or it comes from just one dye, it can be used in crafting in place of dyes.

Additionally, a few extra recipes exist to combine dyed bottles than normal dyes, allowing crafting green and brown.




### More Cauldron Recipes

<img src="/KnightMiner/Inspirations/wiki/images/recipes/cauldron_recipe.png" width="50%" alt="Wetting a sponge">

Inspirations adds additional recipes upon right clicking a cauldron, including cleaning sticky pistons and wetting sponges. There is additionally a config to add more recipes