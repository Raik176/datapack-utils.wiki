To add a custom compostable item to the game, create a file called `custom_compostables.json` in `data/<namespace>/utils`.

**Don't override vanilla/modded entries!**

Fields:
  - `item` the item to add the entry to.
  - `tag` the tag to add the entry to. This field has precedence over `item`.
  - `chance` chance for each composting to succeed.

Example:
```json
[
  {
    "item": "minecraft:dirt",
    "chance": 50
  }
]
```