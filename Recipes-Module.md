The recipes module is designed to add new ways to craft.



## Anvil Smashing

<img src="/KnightMiner/Inspirations/wiki/images/recipes/anvil_smash.png" width="50%" alt="Anvils breaking glass and smashing cobblestone">

Anvils landing on blocks may modify the block. Glass is broken, stone is smashed into cobblestone, and many other interactions are added by default.

The config file supports adding new smashing and removing default ones.



## Better Cauldrons

<img src="/KnightMiner/Inspirations/wiki/images/recipes/cauldron_recipe.png" width="50%" alt="Wetting a sponge">

Inspirations adds many improvements to the cauldron as part of this module. Cauldrons gain an additional recipe system and are allowed to hold liquids besides water, fluids, and potions.

Along side recipes, the fluid contents will apply an effect to the player, with hot fluids or boiling liquids burning the player and potions applying their effect. Additionally, cauldrons can be made to fill faster from rain as vanilla is very slow.

If an item is dropped into the cauldron, it will try and perform a recipe with the current fluid. This allows automation using a dropper to add items and a hopper or collector to remove the result. Likewise, cauldrons now act as a fluid tank, allowing some modded pipes to fill them. It is limited to 1000mb increments (250mb if bigger cauldrons is enabled), but the dispenser filling fluid tanks from the utility module will easily support this.

Since this feature adds a tile entity to cauldrons, it prevents them from being moved by pistons. For a block with similar behavior, check out the redstone barrel from the utility module.



### Cauldron Brewing

<img src="/KnightMiner/Inspirations/wiki/images/recipes/cauldron_brewing.png" width="50%" alt="Brewing a strength potion in a cauldron">

Right clicking a cauldron which is over a fire block with brewing ingredients will now brew potions inside the cauldron. Any type of potion can be brewed using the same ingredients as a brewing stand.

After brewing, the cauldron can be right clicked with a regular glass bottle, a new splash potion bottle or lingering potion bottle, or arrows to put the potion in a usable form.

By default, each potion ingredient will brew two potions to m, meaning a full cauldron requires a stack of two of the ingredient. This allows brewing stands to still be useful and prevents breaking balance when bigger cauldrons is enabled. This can be disabled in the config to allow a full cauldron of potions to be made with a single ingredient.



### Cauldron Dyeing

<img src="/KnightMiner/Inspirations/wiki/images/recipes/cauldron_dyeing.png" width="50%" alt="Dyeing leather armor in a cauldron">

Right clicking a cauldron with dyes will dye the water the color of the dye. If the water is already dyed, the colors will mix. Dyed water can either be used to dye leather armor by right clicking the cauldron with the armor, or can be bottled.

If the cauldron contains just a single dye rather than multiple dyes mixed, it can additionally be used to dye wool and the bottle of the dyed water functions as a dye itself.



### Cauldron Stew

<img src="/KnightMiner/Inspirations/wiki/images/recipes/cauldron_stew.png" width="50%" alt="Making stew in a cauldron">

Mushroom, rabbit, and beetroot stew can all be made in a cauldron. Simply right click the proper ingredients into a water filled cauldron above fire. (mushroom and rabbit stew will require some pre-crafting).

In addition, this feature adds the ability for more recipes using fluids other than water to be added using the API. To improve customizability, milk is added as a fluid in addition to the vanilla water and lava and the stews added by this feature.



### Dispensers Fill Cauldrons

<img src="/KnightMiner/Inspirations/wiki/images/recipes/dispenser_cauldron.png" width="50%" alt="Cauldrons being filled with mushroom stew using a dispenser">

Dispensers can perform a small list of cauldron recipes to fill and empty the cauldron with fluids. This is primarily items such as potions, stews, and colored water bottles. More items can be added in the config, even allowing non-fluid container recipes.

Note that items such as buckets are handled through the utility module's dispensers fill fluid tanks, though if that feature is disabled it is easy to add buckets to the config for this feature.



### Bigger Cauldrons

<img src="/KnightMiner/Inspirations/wiki/images/recipes/bigger_cauldron.png" width="50%" alt="Cauldrons containing between 0 and 4 bottles">

If enabled in the config, cauldrons can hold up to 4 bottles instead of 3. This allows better balancing with other mods as each layer can be equated to 250mb instead of 333 1/3mb. This is disabled by default as it may break other mod's assumptions on how much a cauldron holds, so using CraftTweaker to adjust their recipes is required.



### Cauldrons Drop Contents

<img src="/KnightMiner/Inspirations/wiki/images/recipes/cauldrons_drop_contents.png" width="50%" alt="A broken cauldron dropping a potion">

When breaking a cauldron full of a fluid, that fluid will be left behind as a source block, encouraging emptying the cauldron before breaking. Additionally, breaking a cauldron containing a potion will leave a lingering potion behind. This feature is disabled by default since it may be unexpected behavior.



### Dyed Water Bottles

<img src="/KnightMiner/Inspirations/wiki/images/recipes/dyed_bottle.png" width="50%" alt="Crafting green from yellow and blue">

Right clicking a cauldron filled with dyed water allow storing it in a bottle. If the water is pure, or it comes from just one dye, it can be used in crafting in place of dyes.

Additionally, a few extra recipes exist to combine dyed bottles than normal dyes, allowing crafting green and brown.
