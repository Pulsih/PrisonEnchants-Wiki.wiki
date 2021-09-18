# `config.yml`

`#`
`# PrisonEnchants by Pulsi_`
`#`
``
`command-aliases: # Must be lowercase`
  `- "tokens"`
  `- "token"`
  `- "te"`

`# The token-item given when withdrawing`
`# you can remove the lore if you don't want it`
`token-check:`
  `material: PAPER`
  `displayname: "&d&l⛃&7%amount_formatted% &a&lToken Check"`
  `lore:`
    `- ""`
    `- "&7Right-Click to redeem tokens!"`
    `- "&7You will receive &d%amount_formatted% tokens&7!"`
  `glowing: true`

`# Enable or not the deenchant-refund option`
`# that gives back an amount of tokens when`
`# de-enchanting.`
`deenchant-refund:`
  `enabled: true`
  `amount: 0.05 # 0.5% of the enchantment cost`

`sounds:`
  `enchant-sound:`
    `enabled: true`
    `sound-type: "ENTITY_PLAYER_LEVELUP 5 1"`

  `deenchant-sound:`
    `enabled: true`
    `sound-type: "ENTITY_ORB_PICKUP 5 1"`

`options:`
  `# The prefix for all messages`
  `prefix: "&8&l[&2&lP&9&lE&8&l] "`
  `# Remove all effects on join`
  `remove-potions-on-join: true`

`prisonEnchantsExplosionEvent:`
  `# Do not touch this if you don't know how it works`
  `mechanics:`
    `# In ticks, helps to reduce lag to the server`
    `# You can put to 0 for instantly break blocks`
    `wait-delay: 1`
    `# Every 9600 blocks, it will wait 1 ticks`
    `blocks-count: 9600`
  `# Enabling this option the blocks broken will count`
  `# the level of fortune in your tool, and they will be`
  `# multiplied casually based on your fortune level.`
  `support-fortune: true`
  `# This option is STRONGLY SUGGESTED.`
  `# This option will drastically reduce the lag from`
  `# any enchant that is using the PrisonEnchantsExplosionEvent.`
  `auto-pickup: true`
  `# Drops broken blocks on group if the players has`
  `# inventory full, this is STRONGLY NOT suggested`
  `# if you are using an enchantment that created giant`
  `# holes.`
  `inv-full-drop-items: false`

`# Addons are cool features that support other plugins.`
`addons:`
  `worldguard:`
    `# Hook to disable explosion in regions with BLOCK-BREAK flag set on deny`
    `hook: true`
  `essentialsX:`
    `hook: false`
    `sell-blocks: false`
  `autosell:`
    `hook: false`
    `# This part will always activate`
    `# autosell / autosmelt without`
    `# typing /autosell with the clip's`
    `# autosell plugin.`
    `always-selling: true`
    `always-autosmelting: true`
    `# This option will instantly sell the exploded blocks to AutoSell`
    `sell-exploded-blocks:`
      `enabled: true`
      `shop: "MyAutoSellShop"`
  `prison:`
    `hook: false`
    `# This option will activate the autosell`
    `# for the Prison plugin`
    `always-selling: true`
    `# This option will instantly sell the exploded blocks to Prison`
    `sell-exploded-blocks: true`