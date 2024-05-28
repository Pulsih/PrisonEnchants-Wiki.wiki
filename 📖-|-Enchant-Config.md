# Custom enchant config

The custom enchant file **implements** part of the paths that were contained in a normal enchant file.

```yaml
displayname: "&aApocalypse" <*>
description: "Summon 3 zombies to mine blocks for you."
max-level: 2
cost: 10
cost-multiplier: "100%"
enchant-economy: gems
chance: 1%
cooldown: 1200
conflicts-with:
  - "dragon_rush"
activation-type: "BLOCK-BREAK" <*>
on-activation: <*>
  send-title:
    action: "SEND_TITLE"
    title: "&4&lApocalypse,&cIncoming!,10,20,40"
  play-sound:
    action: "PLAY_SOUND"
    sound: "BLOCK_END_PORTAL_SPAWN,5,1,true"
  spawn-miner1:
    action: "SPAWN_MINER"
    location: "RANDOM-5"
    entity-type: "ZOMBIE"
    range: "BASED_ON_LEVEL"
    direction: "DOWN"
    speed: 5
    stay-time: 10
    custom-name: "&a&l%player%'s Zombie"
  spawn-miner2:
    action: "SPAWN_MINER"
    location: "RANDOM-5"
    entity-type: "ZOMBIE"
    range: "BASED_ON_LEVEL"
    direction: "DOWN"
    speed: 5
    stay-time: 10
    custom-name: "&a&l%player%'s Zombie"
  spawn-miner3:
    action: "SPAWN_MINER"
    location: "RANDOM-5"
    entity-type: "ZOMBIE"
    range: "BASED_ON_LEVEL"
    direction: "DOWN"
    speed: 5
    stay-time: 10
    custom-name: "&a&l%player%'s Zombie"
```

> [!NOTE]
> `<*>` means that the config must contains that path.

This is an example of a custom enchant config, the **apocalypse** enchant, custom enchants are a particular group of enchants that can **execute various tasks** when activating them.

A custom enchant must specify an **activation-type** and at least **1 activating action**.


***


# Activation type
You can choose between **2** different activation types:
- `BLOCK_BREAK` | _Activate the enchant when breaking a block._
- `INTERACT[...]` | _Activate the enchant when interacting with the item._

The **INTERACT** activation type need an **additional argument** in order to activate the enchant:
- `LEFT` | _Activate the enchant when left-clicking._
- `SHIFT_LEFT` | _Activate the enchant when ONLY shifting + left-clicking._
- `UP_LEFT` | _Activate the enchant when ONLY not shifting + left-clicking._
- `RIGHT` | _Activate the enchant when right-clicking._
- `SHIFT_RIGHT` | _Activate the enchant when ONLY shifting + right-clicking._
- `UP_RIGHT` | _Activate the enchant when ONLY not shifting + right-clicking._

Examples: 
![image](https://github.com/Pulsih/PrisonEnchants-Wiki/assets/74119488/20613e2b-1762-4e6c-8e8c-1bb9d62f3763)
![image](https://github.com/Pulsih/PrisonEnchants-Wiki/assets/74119488/30bee428-68ea-428c-841c-3c98dc982e1c)


***


# Activating Action Location
Some activating actions needs to specify a **location** in order to work (ex: `EXPLOSION` or `SPAWN_ENTITY`).

PrisonEnchants comes with various ways to specify the action location.

Summary:
- [BROKEN_BLOCK](https://github.com/Pulsih/PrisonEnchants-Wiki/wiki/%F0%9F%93%96-%7C-Enchant-Config/#broken_block)
- [PLAYER](https://github.com/Pulsih/PrisonEnchants-Wiki/wiki/%F0%9F%93%96-%7C-Enchant-Config/#player)
- [RANDOM](https://github.com/Pulsih/PrisonEnchants-Wiki/wiki/%F0%9F%93%96-%7C-Enchant-Config/#random)
- [WATCHING_DIRECTION](https://github.com/Pulsih/PrisonEnchants-Wiki/wiki/%F0%9F%93%96-%7C-Enchant-Config/#watching_direction)


## BROKEN_BLOCK
- Format: 
```yaml
on-activation:
  action-name:
    action: "YourAction"
    location: "BROKEN_BLOCK"
```
- Explanation

Use the broken block location, this location can be **specified only** when using the `activation-type: "BLOCK-BREAK"`.


## PLAYER
- Format: 
```yaml
on-activation:
  action-name:
    action: "YourAction"
    location: "PLAYER"
```
- Explanation

Use the player location.


## RANDOM
- Format: 
```yaml
on-activation:
  action-name:
    action: "YourAction"
    location: "RANDOM[distance]"
```
- Explanation

Use a random location inside the specified `distance`, if not specified, it will use 0.

The **center** of the random location is the player position.

The distance must be a number **without decimals**.


## WATCHING_DIRECTION
- Format: 
```yaml
on-activation:
  action-name:
    action: "YourAction"
    location: "WATCHING_DIRECTION"
```
- Explanation

Get the location on the block the player is **looking at**.

The max distance of the player watching direction is specified in the **config.yml** file in the option `enchant-settings.max-watching-direction-distance`


***


# Activating Action List | Total: 7
Here you can find a list with detailed explanations of all the available `on-activation` actions.

> [!NOTE]
> `<*>` means that the action must specify that path.

Summary:
- [CONSOLE_CMD](https://github.com/Pulsih/PrisonEnchants-Wiki/wiki/%F0%9F%93%96-%7C-Enchant-Config#console_cmd)
- [EXPLOSION](https://github.com/Pulsih/PrisonEnchants-Wiki/wiki/%F0%9F%93%96-%7C-Enchant-Config#explosion)
- [PLAY_SOUND](https://github.com/Pulsih/PrisonEnchants-Wiki/wiki/%F0%9F%93%96-%7C-Enchant-Config#play_sound)
- [SEND_MESSAGE](https://github.com/Pulsih/PrisonEnchants-Wiki/wiki/%F0%9F%93%96-%7C-Enchant-Config#send_message)
- [SEND_TITLE](https://github.com/Pulsih/PrisonEnchants-Wiki/wiki/%F0%9F%93%96-%7C-Enchant-Config#send_title)
- [SPAWN_ENTITY](https://github.com/Pulsih/PrisonEnchants-Wiki/wiki/%F0%9F%93%96-%7C-Enchant-Config#spawn_entity)
- [SPAWN_MINER](https://github.com/Pulsih/PrisonEnchants-Wiki/wiki/%F0%9F%93%96-%7C-Enchant-Config#spawn_miner)

## CONSOLE_CMD
- Format:
```yaml
on-activation:
  action-name:
    action: "CONSOLE_CMD" <*>
    commands: <*>
      - "console command 1" # Without /
      - "console command 2" # Without /
```
- Explanation:

Execute as many commands as you want through console.

You can use cmd placeholders such as %player% and %enchant_level%, PlaceholerAPI placeholders or the random() function built in PrisonEnchants.

Example: ![image](https://github.com/Pulsih/PrisonEnchants-Wiki/assets/74119488/4873b397-b708-4cdf-b5ec-abbafa4b2563)

## <details>
  <summary>EXPLOSION</summary>

## EXPLOSION

</details>

## PLAY_SOUND


## SEND_MESSAGE


## SEND_TITLE


## SPAWN_ENTITY


## SPAWN_MINER
- Format
```yaml
on-activation:
  action-name:
    action: "SPAWN_MINER" <*>
    location: "yourLocation" <*>
    entity-type: "yourEntity" <*>
    custom-name: "&a%player%'s entity" # The entity custom name.
    range: "yourRange" <*>
    max-range: "yourMaxRange"
    direction: "yourDirection" # The direction where the entity will go.
    speed: 4 # The movement speed.
    mine-speed: 10 # Delay between explosions, in ticks.
    stay-time: 4 # Delay before removing the entity, in seconds.
```
- Explanation

Summon the selected entity and make it mine for you.

The entity will mine a cuboid, based on your range, on your fortune and your selected speed (`mine-speed`).