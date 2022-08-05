Condensed Entries will be loaded from the assets folder located at `assets/{Your Modid Here}/condensed_entries/` and the given files can be named whatever to make it easier to debug. 

Basically you nest all your Condensed Entries within the JsonObject that has the given ItemGroup name and if you are using Owo, you can define within that another JsonObject with a tab index to target a certain OwoItemGroup Tab.

Here is a example of the formatting down below:

```
{
  // The given ItemGroups name to be adding the Entries too
  "misc": {
    ...

    // The Condensed Entries Identifier with the given modid followed by the Entries Name
    "condensed_creative:test1": {

      // Starting Item inwhich this Entry should be placed
      "base_item": "minecraft:string",
      ...
    },
    ...

    // [For OwoItemGroups Only!] You can also define a tab index to put the Entries in.
    0: {
      "condensed_creative:test2": {
      ...
      }
    }
  }
}
```

***

A Entry can either be defiend in there ways:

1. Using a Item Tag
```
...
"condensed_creative:wool_carpets": {
  "base_item": "minecraft:white_carpet",
  "item_tag": "minecraft:wool_carpets"
}
...
```

2. Using a Block Tag
```
...
"condensed_creative:doors": {
  "base_item": "minecraft:iron_door",
  "block_tag": "minecraft:doors"
}
...
```


3. Via A collection of Items
```
...
"condensed_creative:materials": {
  "base_item": "minecraft:string",
  "items": [
     "minecraft:string",
     "minecraft:feather",
     "minecraft:gunpowder"
   ]
}
...
```