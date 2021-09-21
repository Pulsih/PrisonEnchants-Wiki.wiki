# `config.yml`

```yaml
#
# PrisonEnchants by Pulsi_
#
command-aliases: # Must be lowercase
  - "tokens"
  - "token"
  - "te"

# The token-item given when withdrawing
# you can remove the lore if you don't want it
token-check:
  material: PAPER
  displayname: "&d&l⛃&7%amount_formatted% &a&lToken Check"
  lore:
    - ""
    - "&7Right-Click to redeem tokens!"
    - "&7You will receive &d%amount_formatted% tokens&7!"
  glowing: true

# Enable or not the deenchant-refund option
# that gives back an amount of tokens when
# de-enchanting.
deenchant-refund:
  enabled: true
  amount: 0.05 # 0.5% of the enchantment cost

sounds:
  enchant-sound:
    enabled: true
    sound-type: "ENTITY_PLAYER_LEVELUP 5 1"

  deenchant-sound:
    enabled: true
    sound-type: "ENTITY_ORB_PICKUP 5 1"

options:
  # The prefix for all messages
  prefix: "&8&l[&2&lP&9&lE&8&l] "
  # Remove all effects on join
  remove-potions-on-join: true

prisonEnchantsExplosionEvent:
  # Do not touch this if you don't know how it works
  mechanics:
    # In ticks, helps to reduce lag to the server
    # You can put to 0 for instantly break blocks
    wait-delay: 1
    # Every 2500 blocks, it will wait 1 ticks
    blocks-count: 2500
  # Enabling this option the blocks broken will count
  # the level of fortune in your tool, and they will be
  # multiplied casually based on your fortune level.
  support-fortune: true
  # This option is STRONGLY SUGGESTED.
  # This option will drastically reduce the lag from
  # any enchant that is using the PrisonEnchantsExplosionEvent.
  auto-pickup: true
  # Drops broken blocks on group if the players has
  # inventory full, this is STRONGLY NOT suggested
  # if you are using an enchantment that created giant
  # holes.
  inv-full-drop-items: false

# Addons are cool features that support other plugins.
addons:
  worldguard:
    # Hook to disable explosion in regions with BLOCK-BREAK flag set on deny
    hook: true
  essentialsX:
    hook: false
    sell-blocks: false
  autosell:
    hook: false
    # This part will always activate
    # autosell / autosmelt without
    # typing /autosell with the clip's
    # autosell plugin.
    always-selling: true
    always-autosmelting: true
    # This option will instantly sell the exploded blocks to AutoSell
    sell-exploded-blocks:
      enabled: true
      shop: "MyAutoSellShop"
  prison:
    hook: false
    # This option will activate the autosell
    # for the Prison plugin
    always-selling: true
    # This option will instantly sell the exploded blocks to Prison
    sell-exploded-blocks: true
```

# `messages.yml`
```yaml
#
# Messages Configuration
#

plugin:
  player-balance: "&aYou have &d%balance% Tokens&a!"
  others-balance: "&a%player% has &d%balance% Tokens&a!"
  received-message: "&aYou just received &d%amount% Tokens&a!"
  removed-message: "&c- %amount% Tokens"
  success-withdraw: "&aYou have withdrew &d%amount% Tokens &a!"
  set-message: "&aYou have set %player%'s &dTokens &ato &d%amount%&a!"
  add-message: "&aYou have added &d%amount% Tokens &ato %player%!"
  remove-message: "&aYou have removed &d%amount% Tokens &afrom %player%!"
  successfully-enchanted: "&aSuccessfully added &b%level% &alevel of &b%enchant% &afor &d%cost% Tokens&a!"
  successfully-deenchanted: "&aSuccessfully removed &b%level% &alevel of &b%enchant%!"
  refund-deenchanted: "&aSuccessfully removed &b%level% &alevel of &b%enchant%&a! &d + %amount% Tokens&a."
  # In case you don't want a message, you can remove it or add a # to the message, example:
  #enchant-others: "&aSuccessfully enchanted &b%player% &awith &b%enchant%&a!"
  #deenchant-others: "&aSuccessfully deenchanted &b%player% &awith &b%enchant%&a!"

  help-message:
    - ""
    - "&a&lPrison&9&lEnchants &aHelp page"
    - ""
    - "&7Members Commands:"
    - "&f/token balance|bal [player] &7View the tokens of a player."
    - "&f/token pay [player] [amount] &7Pay a player with your tokens."
    - "&f/token withdraw [amount] &7Withdraw an amount of tokens"
    - "&f/token enchant [enchant] <level> &7Enchant your item with an enchant."
    - "&f/token deenchant [enchant] <level> &7Remove a level of an enchant."
    - ""

errors:
  no-permission: "&cYou don't have the permission!"
  invalid-enchant: "&cPlease choose a valid enchant!"
  invalid-number: "&cPlease choose a valid number!"
  specify-player: "&cPlease specify a player!"
  specify-number: "&cPlease specify a number!"
  cannot-deenchant: "&cYou cannot deenchant this item anymore!"
  nothing-in-hand: "&cYou have nothing in your hand!"
  insufficient-tokens: "&cYou do not have enough tokens!"
  non-player: "&cYou are not a player!"
  no-more-tokens: "&c%player% has no more tokens!"
  inventory-full: "&cYour inventory is full!"
  already-maxed: "&cYour &b%enchant% &cEnchant is already maxed!"
  not-enough-tokens: "&cYou don't have enough tokens!"
  cannot-enchant-this-item: "&cYou cannot enchant this item!"
  cannot-find-player: "&cI can't find this player!"
  cannot-set-negative-number: "&cYou can't set a negative number!"

system:
  reload-message: "&2Plugin successfully reloaded!"
  unknown-command: "&cUnknown command!"

usage:
  enchant-usage: "&cUsage: /token enchant <enchant> [level] [player]"
  deenchant-usage: "&cUsage: /token deenchant <enchant> [level] [player]"
```

# `enchants.yml`
```yaml
#
# Enchants File
#

# You can't change the Enchant / Potion name, only
# the cost and max level.
# Do not add more enchantments / potions.

# Negative potions will be applied to the enemy,
# For example if a sword is enchanted with Poison
# and you hit your opponent, he will receive Poison.

# You can add a list of allowed-items
# to manage which item can be enchanted
# with that specific enchant.

enchants:
  # From here starts Potions Enchants
  fireresistance:
    cost: 10
    max: 10
    allowed-items:
      - "DIAMOND_CHESTPLATE"
  haste:
    cost: 10
    max: 10
    description: "Allow you to mine every type of blocks faster."
  healthboost:
    cost: 10
    max: 10
  invisibility:
    cost: 10
    max: 10
  jump:
    cost: 10
    max: 10
    description: "Allow you to jump higher."
  nightvision:
    cost: 10
    max: 10
    description: "Gives you NightVision."
  poison:
    cost: 10
    max: 10
  regeneration:
    cost: 10
    max: 10
  slowness:
    cost: 10
    max: 10
  speed:
    cost: 10
    max: 10
    description: "Allow you to run faster."
  strength:
    cost: 10
    max: 10
    description: "Increase the damage dealt to your opponent."
  weakness:
    cost: 10
    max: 10

  # From here starts the Vanilla Enchants
  aqua_affinity:
    cost: 10
    max: 10
  bane_af_arthropods:
    cost: 10
    max: 10
  binding:
    cost: 10
    max: 10
  blast_protection:
    cost: 10
    max: 10
  channeling:
    cost: 10
    max: 10
  depth:
    cost: 10
    max: 10
  efficiency:
    cost: 10
    max: 10
    description: "Allow you to mine blocks faster."
  feather_falling:
    cost: 10
    max: 10
  fire_aspect:
    cost: 10
    max: 10
    description: "Allow you to burn your opponent."
  fire_protection:
    cost: 10
    max: 10
  flame:
    cost: 10
    max: 10
  fortune:
    cost: 10
    max: 10
    description: "Allow you to find bonus blocks while mining."
  infinity:
    cost: 10
    max: 10
  impaling:
    cost: 10
    max: 10
  knockback:
    cost: 10
    max: 10
  loyalty:
    cost: 10
    max: 10
  looting:
    cost: 10
    max: 10
  luck_of_the_sea:
    cost: 10
    max: 10
  mending:
    cost: 10
    max: 10
  multishot:
    cost: 10
    max: 10
  piercing:
    cost: 10
    max: 10
  power:
    cost: 10
    max: 10
  projectile_protection:
    cost: 10
    max: 10
  protection:
    cost: 10
    max: 10
  punch:
    cost: 10
    max: 10
  quick_Charge:
    cost: 10
    max: 10
  respiration:
    cost: 10
    max: 10
  riptide:
    cost: 10
    max: 10
  sharpness:
    cost: 10
    max: 10
    description: "Deal more damage to your opponent."
  silktouch:
    cost: 10
    max: 10
  smite:
    cost: 10
    max: 10
  sweeping:
    cost: 10
    max: 10
  thorns:
    cost: 10
    max: 10
  unbreaking:
    cost: 10
    max: 10
    description: "Increase the durability of your tool."
  vanishing:
    cost: 10
    max: 10

enchants-names:
  fireresistance: "&7FireResistance"
  haste: "&7Haste"
  healthboost: "&7HealthBoost"
  invisibility: "&7Invisibility"
  jump: "&7Jump"
  nightvision: "&7NightVision"
  poison: "&7Poison"
  regeneration: "&7Regeneration"
  slowness: "&7Slowness"
  speed: "&7Speed"
  strength: "&7Strength"
  weakness: "&7Weakness"
  aqua_affinity: "&7AquaAffinity"
  bane_of_arthropods: "&7BaneOfArthropods"
  binding: "&7Binding"
  blast_protection: "&7BlastProtection"
  channeling: "&7Channeling"
  depth: "&7Depth"
  efficiency: "&7Efficiency"
  feather_falling: "&7FeatherFalling"
  fire_aspect: "&7FireAspect"
  fire_protection: "&7FireProtection"
  flame: "&7Flame"
  fortune: "&7Fortune"
  infinity: "&7Infinity"
  impaling: "&7Impaling"
  knockback: "&7Knockback"
  loyalty: "&7Loyalty"
  looting: "&7Looting"
  luck_of_the_sea: "&7LuckOfTheSea"
  mending: "&7Mending"
  multishot: "&7Multishot"
  piercing: "&7Piercing"
  power: "&7Power"
  projectile_protection: "&7ProjectileProt"
  protection: "&7Protection"
  punch: "&7Punch"
  quick_charge: "&7QuickCharge"
  respiration: "&7Respiration"
  riptide: "&7Riptide"
  sharpness: "&7Sharpness"
  silk_touch: "&7SilkTouch"
  smite: "&7Smite"
  sweeping: "&7Sweeping"
  thorns: "&7Thorns"
  unbreaking: "&7Unbreaking"
  vanishing: "&7Vanishing"
```