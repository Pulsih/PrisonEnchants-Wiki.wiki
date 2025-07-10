This page contains all the properties of **every single prisonenchant's enchant**.

Not all enchants will have all of these because they are optional.

> [!NOTE]
> Properties marked with `<*>` are necessary.

```yaml
# The name visualized in the item lore, you can use colors.
displayname: "EnchantName" <*>

# The description shown in the description placeholder.
description: "Enchant Description." 

# The max level of the enchant.
max-level: 2 

# The base cost the enchant.
cost: 10

# The cost increase formula that will override the default one if specified here.
cost-increase-formula: "base_cost + base_cost * current_level"

# The registered economy that will be used for the cost.
# If not specified it will use the one set in the config.
enchant-economy: "availableEconomy" 

# Enchant names that will conflict with this one.
# (It means that you won't be able to enchant if you have already one of these enchants in the item)
conflicts-with: 
  - "enchantName"

# List of items where you won't be able to add this enchant.
item-blacklist: 
  - "DIAMOND_SWORD"
  - "GOLD_SWORD"

# Turns the item blacklist in a whitelist.
item-blacklist-is-whitelist: false

# The list of world names where this enchant won't activate.
world-blacklist:
- "yourCustomWorld1"
- "yourCustomWorld2"

# List of commands executed every time the item has been enchanted.
# Available plsceholders:
# %player% -> Returns the player name.
# %levels% -> The total amount of levels added.
# %newLevel% -> The new level of the enchant.
#
# Command types:
# [CONSOLE] -> The command will be executed from the console. (Don't need a / at the beginning)
# [PLAYER] -> The command will be executed from the player. (Need a / at the beginning or it will be typed as a message)
commands-on-enchant: # Here you can see some examples.
- "[CONSOLE] command"
- "[PLAYER] this is a message from the player"
- "[PLAYER] /command"
```

> **Continue to: [Custom enchant properties](https://github.com/Pulsih/PrisonEnchants-Wiki/wiki/%F0%9F%93%96-%7C-Custom-enchant-properties)**