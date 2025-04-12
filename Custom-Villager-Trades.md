**This feature only works on versions above 1.20.5!**

To add a custom villager trade to the game, create a file called `custom_trades.json` in `data/<namespace>/utils`.

Fields:
  - `profession` the profession to add offers for.
  - `replace` whether to replace existing entries.
  - `offers` Array of [Offer](#offer) objects.

Example:
```json
[
  {
    "profession": "minecraft:farmer",
    "replace": true,
    "offers": [
      {
        "buy": {
          "id": "minecraft:dirt",
          "count": 5
        },
        "sell": {
          "id": "minecraft:emerald",
          "count": 1
        }
      }
    ]
  }
]
```

# Objects
## Offer
**Fields marked with an * are optional!**

Fields:
  - `buy` The main item the villager will buy for this offer, as an [Item Cost](#item-cost) object.
  - `buyB` The secondary item the villager will buy for this offer, as an [Item Cost](#item-cost) object. Default value is nothing.*
  - `sell` The item the villager sells for this offer, as an [Item Stack](#item-stack) object.
  - `maxUses` max uses before this offer is out of stock. Default value is `4`.*
  - `rewardExp` Whether this offer rewards xp. Default value is `true`.*
  - `priceMultiplier` Represents a price multiplier which is used to adjust the price based on factors like demand. Default value is `0.0`.*
  - `xp` Amount of experience this offer rewards. Default value is `1`.*
## Item Cost
**Fields marked with an * are optional!**

Fields:
  - `id` Item id of this cost. Must not be air.
  - `count` Count of this cost. Must be above 0.
  - `components` Components of this cost. Default value is none.*
## Item Stack
**Fields marked with an * are optional!**

Fields:
  - `id` Item id of this item. Must not be `air`.
  - `count` Count/Stack amount of this item. Must be above `0`.
  - `components` Components of this item. **Only for 1.20.5+**. Default value is none.*
  - `tag` NBT of this item. **Only for versions below 1.20.5**. Default value is none.*