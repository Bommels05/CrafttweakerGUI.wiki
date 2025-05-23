Welcome to the CraftTweaker GUI wiki!

## Supported recipe types
- Crafting
- Smelting
- Blasting
- Smoking
- Campfire Cooking
- Stonecutting
- Smithing
- Tags (Only EMI and for items)
- Brewing (Only EMI and Neoforge)
- (Furnace) Fuel (Only EMI)
- Composting (Only EMI)
- Mekanism recipe types:
  - Nutritional liquifying, SPS, Fission Reactor and Boiler recipes can't be editited with CraftTweaker and are thus not supported.
  - Shaped recipes with Mekanism items as outputs automatically have Mekanism recipe support: Things like energy and chemicals inside input items are tranferred into the output item.
  - Currently all required recipe slots are filled with placeholders as opposed to vanilla recipe types. For items this is a barrier and it has to be replaced for the recipe to become valid.
  - Fluid or chemical amounts can be changed by scrolling while hovering over tanks in the recipe. You can use _shift_ to change the amount faster or use _CTRL_ to change the amount with a smaller rate.
  - There are currently two bugs in Mekanism already fixed in 1.20.6 ([#8079](https://github.com/mekanism/Mekanism/pull/8079)). In EMI tanks for chemicals are only filled with one row when they have a tag ingredient and in JEI tag tooltips for chemicals display wrong names.

Support for more mods is planned in the future.

***

## Current plans
Everything here can change at any time
### 0.3.0
- Fabric support
- Port to ~~1.20.1 and maybe~~ 1.21.1
- Support for Brewing, (Furnace) Fuel, Composter, Item Info (Emi Only)~~and maybe non item tags~~
### 0.3.1
- Non item Tags
- Better Jei support
### 1.0.0
- Support for AE2, Immersive Engineering and Create
### 1.1.0
- Exporting as a Datapack
- Maybe support for KubeJS