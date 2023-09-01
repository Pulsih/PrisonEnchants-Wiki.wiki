PrisonEnchants gives a massive amount of choices to edit custom enchants, this is the place where everything will be explained!

## Displayname
The displayname is the name that will be shown in the item lore, you can also use color codes and hex colors, if you choose to add a prefix to the enchants in the config.yml (custom-enchantment-lore.enchantment-prefix), the name of the enchant will be prefix + enchant name for **every** enchant.
 
Identifier | Value
-----------|------------
displayname | String


## Max Level
This section is self-explanatory, the **max level** of the enchant.

Identifier | Value
-----------|------------
max-level | Integer

## Enchant chance
The enchant chance is how likely is it to activate, this will only affect the enchant if the `activation-type` is on `BLOCK_BREAK`.

Identifier | Value
-----------|------------
chance | Double (0.00...)

## Enchant cooldown
The enchant cooldown starts when the enchant has been activated, it is used most likely to reduce the usage of an enchant.
The cooldown value is in ticks (20 ticks = 1 second)

Identifier | Value
-----------|------------
cooldown | Integer
