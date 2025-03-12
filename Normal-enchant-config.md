This page contains all the properties of **every single prisonenchant's enchant**.

Not all enchants will have all of these because they are optional.

```yaml
displayname: "&aEnchantName" <*> # The name visualized in the item lore.
description: "Enchant Description." # The description shown in the description placeholder.
max-level: 2 # The max level of the enchant.
cost: 10 # The base cost the enchant.
cost-multiplier: "50%" # The cost increasing %
enchant-economy: "availableEconomy" # The registered economy that will be used for the cost.
conflicts-with: # Enchant names that will conflict with this one (you won't be able to enchant if you have already one of these enchants in the item)
  - "enchantName"
item-blacklist: # List of items where you won't be able to add this enchant.
  - "DIAMOND_SWORD"
  - "GOLD_SWORD"
item-blacklist-is-whitelist: false # Turns the item blacklist in a whitelist.
world-blacklist: # The list of world names where this enchant won't activate.
- "yourCustomWorld1"
- "yourCustomWorld2"
commands-on-enchant: # List of commands executed once the item has been enchanted.
- "yourCmd %levels% %newLevel%"
```