To add a custom fuel to the game, create a file called `custom_fuels.json` in `data/<namespace>/utils`.

**Don't override vanilla/modded entries!**

Fields:
  - `item` the item to add the entry to.
  - `tag` the tag to add the entry to. This field has precedence over `item`.
  - `duration` fuel ticks for this entry. For example `minecraft:coal` has `1600`.

Example:
```json
[
  {
    "item": "minecraft:dirt",
    "duration": 2000
  }
]
```