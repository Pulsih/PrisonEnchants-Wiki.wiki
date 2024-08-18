# Normal Enchant Properties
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
```
These are the properties that every single enchant will have.

The **displayname** is the only propriety that an enchant config needs to specify.


***


# Custom Enchant Properties
```yaml
chance: "50%" # The chance to activate the enchant.
cooldown: 20 # The enchant cooldown in ticks.

activation-type: "yourActivationType"
on-activation:
  action-name:
  ...
```
The custom enchant implements all of the [normal enchant properties](https://github.com/Pulsih/PrisonEnchants-Wiki/wiki/%F0%9F%93%96-%7C-Enchant-Config/#normal-enchant-properties) + `chance`, `cooldown`, `activation-type` and `on-activation` section.


***


# Activation type
The activation type allows you to choose the way the enchant will be activated.

Summary:
- [BLOCK-BREAK](https://github.com/Pulsih/PrisonEnchants-Wiki/wiki/%F0%9F%93%96-%7C-Enchant-Config/#block-break)
- [INTERACT](https://github.com/Pulsih/PrisonEnchants-Wiki/wiki/%F0%9F%93%96-%7C-Enchant-Config/#interact)


### BLOCK-BREAK
```yaml
activation-type: "BLOCK-BREAK"
```
Activate the enchant when **breaking** a block, this will also unlock the [enchant action location](https://github.com/Pulsih/PrisonEnchants-Wiki/wiki/%F0%9F%93%96-%7C-Enchant-Config/#enchant-action-location) `BROKEN_BLOCK`.


### INTERACT
```yaml
activation-type: "INTERACT[...]"
```
Activate the enchant when **interacting** the the item in the hand, this type of activation needs to specify an **additional argument**.
- **LEFT** | _Activate the enchant when left-clicking._
- **SHIFT_LEFT** | _Activate the enchant when ONLY shifting + left-clicking._
- **UP_LEFT** | _Activate the enchant when ONLY not shifting + left-clicking._
- **RIGHT** | _Activate the enchant when right-clicking._
- **SHIFT_RIGHT** | _Activate the enchant when ONLY shifting + right-clicking._
- **UP_RIGHT** | _Activate the enchant when ONLY not shifting + right-clicking._

Examples: 
![image](https://github.com/Pulsih/PrisonEnchants-Wiki/assets/74119488/20613e2b-1762-4e6c-8e8c-1bb9d62f3763)
![image](https://github.com/Pulsih/PrisonEnchants-Wiki/assets/74119488/30bee428-68ea-428c-841c-3c98dc982e1c)


***


# Enchant Action Location
Some activating actions needs to specify a **location** in order to work (ex: `EXPLOSION` or `SPAWN_ENTITY`).

```yaml
on-activation:
  action-name:
    action: "yourAction"
    location: "yourLocation" <--
```

Summary:
- [BROKEN_BLOCK](https://github.com/Pulsih/PrisonEnchants-Wiki/wiki/%F0%9F%93%96-%7C-Enchant-Config/#broken_block)
- [PLAYER](https://github.com/Pulsih/PrisonEnchants-Wiki/wiki/%F0%9F%93%96-%7C-Enchant-Config/#player)
- [RANDOM](https://github.com/Pulsih/PrisonEnchants-Wiki/wiki/%F0%9F%93%96-%7C-Enchant-Config/#random)
- [WATCHING_DIRECTION](https://github.com/Pulsih/PrisonEnchants-Wiki/wiki/%F0%9F%93%96-%7C-Enchant-Config/#watching_direction)


## BROKEN_BLOCK
```yaml
location: "BROKEN_BLOCK"
```
Use the broken block location, this location can be specified **only** when using the `activation-type: "BLOCK-BREAK"`.


## PLAYER
```yaml
location: "PLAYER"
```
Use the player location.


## RANDOM
```yaml
location: "RANDOM[distance]"
```
Use a random location inside the specified `distance`, if not specified, it will use 0.

The **center** of the random location is the player position.

The distance must be a number **without decimals**.


## WATCHING_DIRECTION
```yaml
location: "WATCHING_DIRECTION"
```
Get the location on the block the player is **looking at**.

The max distance of the player watching direction is specified in the `config.yml` file in the option `enchant-settings.max-watching-direction-distance`


## Modifying Result Location
You can modify the location choose using the key-character `+`, the `amount` and the `axis`.

You also add more than **1** axis per time.

Example:
```yaml
location: "PLAYER+2x+2z"
location: "RANDOM[10]+-2y"
location: "BLOCK_BREAK+5y"
```


***


# Available Enchant Action
```yaml
on-activation:
  action-name:
    action: "yourAction" <--
    actionArguments...
```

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
```yaml
action: "CONSOLE_CMD" <*>
commands: <*>
  - "console command 1" # Without /
  - "console command 2" # Without /
```
Execute as many commands as you want through console.

You can use cmd placeholders such as %player% and %enchant_level%, PlaceholerAPI placeholders or the random() function built in PrisonEnchants.

Example: ![image](https://github.com/Pulsih/PrisonEnchants-Wiki/assets/74119488/4873b397-b708-4cdf-b5ec-abbafa4b2563)


## EXPLOSION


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


## SPAWM_PARTICLE
- Format
```yaml
on-activation:
  action-name:
    action: "SPAWN_PARTICLE" <*>
    location: "yourLocation" <*>
    particle: "yourParticle" <*>
```
- Explanation

Spawn the selected particle at the given location.

The `particle` path has a sintax to follow:

```yaml
particle: "PARTICLE_ENUM_NAME<*>,count,offSetX,offSetY,offSetZ,extra"
```
The particle will work if you at least specify the PARTICLE_ENUM_NAME that you can find typing on google "particle enum list spigot <yourServerVersion>"
- `count` -> How many particles will be spawned.
- `offSetX` -> Random range on the x axis where the particle can spawn.
- `offSetY` -> Random range on the y axis where the particle can spawn.
- `offSetZ` -> Random range on the z axis where the particle can spawn.
- `extra` -> Extra value that modify the particles (usually the speed).