
## Setting Up Condensed Entries Registry Entry point
 
For **all loaders** you will need a class that implements `CondensedCreativeInitializer`

Fabric and Quilt: 
- Add the following to your fabric.mod.json `entrypoints`:
```
    ...
    "condensed_creative": [
      "Your.Path.To.Entrypoint"
    ],
    ...
```

Forge: 
- Annotated the Class with the `@InitializeCondensedEntries` found within the `CondensedCreativeInitializer` interface

**Note: You must Register the Condensed Entries within the `onInitializeCondensedEntries(boolean refreshed)`.**

## Registering Entries

You can start Registering Entries using the `CondensedEntryRegistry` which will give you a builder back allowing you to change certain things like:

- `compareItemNotStack()`
  - Toggles the comparison mode to be item :: item rather than the stacks themselves

- `setTitleString(Text condensedEntryTitle)`
  - Sets the tooltip title text to be based of the given `condensedEntryTitle`

- `setTitleStringFromTagKey()`
  - Sets the tooltip title text to be based of the already given Tag if such has been set

- `setExtraInfoText(Text extraInfoText)`
  - Adds extra text onto the Entries tooltip

- `setEntrySorting(Consumer<List<ItemStack>> childrenSort)`
  - Used to modify the children list during creation whether to sort or such

*Note: The Condensed Entries title will be based off the given Identifier if none specified.*

***

Some basic Examples for registering Entries are below:

Register Via Block Or Item Tag:
```
//Item Tag
CondensedEntryRegistry.fromItemTag(new Identifier({Your Modid here}, "fence_gates"), Blocks.OAK_FENCE_GATE, BlockTags.FENCE_GATES)
   .setTitleStringFromTagKey()
   .addItemGroup(ItemGroup.REDSTONE);

//Block Tag
CondensedEntryRegistry.fromBlockTag(new Identifier({Your Modid here}, "shulkers"), Blocks.SHULKER_BOX, BlockTags.SHULKER_BOXES)
   .setTitleStringFromTagKey()
   .addItemGroup(ItemGroup.DECORATIONS);
```

Register Via A Predicte:
```
CondensedEntryRegistry.of(CondensedCreative.createID("spawn_eggs"), Items.AXOLOTL_SPAWN_EGG, item -> item instanceof SpawnEggItem)
   .addItemGroup(ItemGroup.MISC);
```

Register Via a given Collection:
```
CondensedEntryRegistry.fromItems(CondensedCreative.createID("ores"), Blocks.IRON_ORE, List.of(Blocks.COAL_ORE, Blocks.DEEPSLATE_COAL_ORE, ...)
   .addItemGroup(ItemGroup.BUILDING_BLOCKS);
```


