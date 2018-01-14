### What is an Integration?
an integration basically means that UniDict is compatible with a mod.

here we will be listing mods/machines that UniDict has integration with.

**Note** some Integrations may not be present on all UniDict versions.

### Can I create my own Integration and can I distribute it?
yes, you can.

### How to create an Integration?
first, you must use the following annotation on your class: `wanion.unidict.UniDict.Integration`

and, you must extend `wanion.unidict.integration.AbstractIntegrationThread`. 

then, on your constructor, you need the pass to the superclass the name of your integration, per example `super("Example Integration");`

then, implement just the method `String call()`, the returned `String` is what will shown in the log.

for several references, check `wanion.unidict.integration` or [click here](https://github.com/WanionCane/UniDict/tree/1.12.2/src/main/java/wanion/unidict/integration).

### Table of Content
Minecraft versions that UniDict is compatible with:
*  [1.7.10](#1710)
*  [1.10.2](#1102)
*  [1.11.2](#1112)
*  [1.12.1](#1121)
*  [1.12.2](#1122)

***

###  [[1.7.10|integrations#1710]]
* AbyssalCraft (Transmutator)
* Applied Energistics 2 (Grindstone)
* Electrical Age (Macerator, Plate Machine)
* Ender IO (Alloy Smelter, Sag Mill)
* Flaxbeard's Steam Power (Crucible, Rock Crusher)
* Forestry (Carpenter)
* Foundry (Alloy Furnace, Casting, Metal Atomizer)
* Hydraulicraft (Crusher, Washer)
* Immersive Engineering (Arc Furnace, Blast Furnace, Crusher, Metal Press)
* Industrial Craft 2 (Macerator, Thermal Centrifuge, Compressor, Blast Furnace)
* IC2 Classic (Macerator, Compressor)
* Magneticraft (Crusher, Grinder, Sifter)
* Mekanism (Crusher, Enrichment Chamber, Metallurgic Infuser)
* NuclearCraft (Crusher, Electric Crusher)
* Railcraft (Blast Furnace)
* Thermal Expansion (Pulverizer, Redstone Furnace, Induction Smelter)
* Vanilla (Crafting Table, Furnace)

### [[1.10.2|integrations#1102]]
* AbyssalCraft (Transmutator)
* Advanced Rocketry (All Machines)
* Applied Energistics 2 (Grindstone)
* Base Metals (Crack Hammer)
* Blood Magic (Alchemy Table)
* Calculator (Stone Separator, Algorithm Separator)
* Chickens (Chickens)
* Embers (Stamper)
* Ender IO (Alloy Smelter, Sag Mill)
* Forestry (Carpenter, Centrifuge)
* Foundry (Alloy Furnace, Casting, Metal Atomizer)
* Immersive Engineering (Arc Furnace, Blast Furnace, Crusher, Metal Press)
* Industrial Craft 2 (Macerator, Thermal Centrifuge, Compressor, Blast Furnace)
* Mekanism (Crusher, Enrichment Chamber, Metallurgic Infuser)
* Modular-Machines (All Machines)
* Railcraft (Blast Furnace)
* Refined Storage (Solderer)
* TechReborn (All Machines)
* Thermal Expansion (Compactor, Fractionating Still, Pulverizer, Redstone Furnace, Induction Smelter).
* Vanilla (Crafting Table, Furnace)

### [[1.11.2|integrations#1112]]
* AbyssalCraft (Transmutator)
* Advanced Rocketry (All Machines)
* Blood Magic (Alchemy Table)
* Embers (Stamper)
* Immersive Engineering (Arc Furnace, Blast Furnace, Crusher, Metal Press)
* Industrial Craft 2 (Macerator, Thermal Centrifuge, Compressor, Blast Furnace)
* Mekanism (Crusher, Enrichment Chamber, Metallurgic Infuser)
* Refined Storage (Solderer)
* Tech Reborn (All Machines)
* Thermal Expansion (Compactor, Fractionating Still, Pulverizer, Redstone Furnace, Induction Smelter).
* Vanilla (Crafting, Furnace)

### [[1.12.1|integrations#1121]]
* AbyssalCraft (Transmutator)
* Embers (Stamper)
* Industrial Craft 2 (Macerator, Thermal Centrifuge, Compressor, Blast Furnace)
* Immersive Engineering (Arc Furnace, Blast Furnace, Crusher, Metal Press)
* Mekanism (Crusher, Enrichment Chamber, Metallurgic Infuser)
* TechReborn (All Machines)
* Thermal Expansion (Compactor, Fractionating Still, Pulverizer, Redstone Furnace, Induction Smelter)
* Vanilla (Furnace)

### [[1.12.2|integrations#1122]]
* AbyssalCraft (Transmutator)
* Advanced Rocketry (All Machines)
* Applied Energistics 2 (Grindstone)
* Base Metals (Crack Hammer)
* Embers (Stamper)
* Extreme Energy (High-Pressure Crusher, High-Pressure Assembler)
* Forestry (Centrifuge)
* Industrial Craft 2 (Macerator, Thermal Centrifuge, Compressor, Blast Furnace, Scrap Box, Block Cutting Machine)
* Industrial Foregoing (Laser)
* Immersive Engineering (Arc Furnace, Blast Furnace, Crusher, Metal Press, Alloy Kiln)
* Kitsu's ForgeCraft (Anvil, Bloomery, Casting, Forge)
* Magneticraft (Crushing Table, Sluice Box)
* Mekanism (Crusher, Enrichment Chamber, Metallurgic Infuser)
* TechReborn (All Machines)
* Thermal Expansion (Compactor, Fractionating Still, Pulverizer, Redstone Furnace, Induction Smelter)
* Vanilla (Crafting, Furnace)