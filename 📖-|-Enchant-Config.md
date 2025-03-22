
# Available Action Locations
By default, an action uses the **activating location** as location, but you can specify different locations. (For example _apocalypse.yml_)

Available action locations: `ACTIVATING_LOCATION`, `PLAYER`, `PLAYER_EYES`, `RANDOM[range]`.
```yaml
on-activation:
  action-name:
    action: "yourAction"
    location: "yourLocation" <--
```

- `ACTIVATING_LOCATION` -> If not specified, this will be used. (The broken block or the block the player was looking at)
- `PLAYER` -> Uses the player bottom location.
- `PLAYER_EYES` -> Uses the player eyes location.
- `RANDOM[range]` -> Uses a random location in the specified range. (range = A number)

## Modifying Result Location
You can modify the location choose using the key-character `+`, the `amount` and the `axis`.

You also add more than **1** axis per time.

Example:
```yaml
location: "PLAYER+2x+2z"
location: "RANDOM[10]+-2y"
location: "ACTIVATING_LOCATION+5y"
```


***


# Available Enchant Action
The enchant actions are tasks executed once the custom enchant has been **activated**.
```yaml
on-activation:
  action-name:
    action: "yourAction" <--
    ...
```

Available enchant actions: `CONSOLE_CMD`, `EXPLOSION`, `PLAY_SOUND`, `SEND_MESSAGE`, `SEND_TITLE`, `SPAWN_ENTITY`, `SPAWN_MINER`.

Every enchant action has **2** common values: `depend-on-action`, `on-end-action`.
- `depend-on-action: true/false` -> If true, the action won't be processed when activating the enchant, but only if being called from another action.
- `on-end-action: "actionName"` -> When that action has finished, the specified action will be called.

In the following tutorials, you will be able to see all possible features that each action has.

> [!NOTE]
> The action key that ends with `<*>` means that the action must specify that path.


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
```yaml
on-activation:
  action-name:
    action: "EXPLOSION"
    explosion-type: "yourExplosion" # The type of the explosion
    range: "yourRange/number" # The range of the explosion.
    max-range: "yourRange/number" # The range limit that will never be surpassed.
    height: "yourHeight/number" # The height of the explosion. (Currently needed only for LAYER)
    max-height: "yourHeight/number" #The height limit that will never be surpassed.
```

Create an explosion of the specified shape with the specified range.

Available explosion types **(4)**: `CUBE`, `LAYER`, `SPHERE`, `TNT`.
- `CUBE` -> Create a perfect cuboid using as radius the specified **range**. (range = 3, cube side = 3 + 3 + 1)
- `LAYER` -> Create a perfect cuboid using as radius the specified **range** and as height the specified **height**. (Needs to specify height)
- `SPHERE` -> Create a perfect sphere using as radius the specified **range**.
- `TNT` -> Create an explosion similar to minecraft tnts using as power the specified **range**.

The `range` can be specified in **3** different ways: `BASED_ON_LEVEL`, `DYNAMIC`, `[number]`.
- `BASED_ON_LEVEL` -> The range amount will be equals to the current enchant level.
- `DYNAMIC` -> This options required to specify the **max-range**, see under for more explaination.
- `[number]` -> The range will be the specified number.

`range: "DYNAMIC"` is an intelligent way to automatically calculate the range based on your **current enchant level**, the **max-level** and the **max-range/** amount.

Example: 
- `range: "DYNAMIC"` + `max-range: 20` + `max-level 4`: Effective range calculation: `(max-range / max-level) * currentLevel`.
- Result: When at `level 1 -> range = 5`, `level 2 -> range = 10`, `level 3 -> range = 15`, `level = 4 -> range = 20`.

The previous mechanism is also valid for `height` and `SPAWN_MINER` action.


## PLAY_SOUND
```yaml
on-activation:
  action-name:
    action: "PLAY_SOUND" <*>
    sound: "yourSound" <*>
    location: "yourLocation" # The location where to play the sound. (ACTIVATING_LOCATION by default)
```

`sound` syntax:
```yaml
sound: "SOUND_ENUM_NAME<*>,volume,pitch,ambient"
```

Play the specified sound with the selected properties.

- `SOUND_ENUM_NAME` -> The sound to play.
- `volume` -> The volume of the sound. (How far it will be heard) [number]
- `pitch` -> The pitch of the sound. [number]
- `ambient` -> If the sound will be played only for the player (false: by default) or for everyone around (true). [boolean (true/false)]


## SEND_MESSAGE
```yaml
on-activation:
  action-name:
    action: "SEND_MESSAGE" <*>
    message: <*>
      - "Message1"
      - "Message2"
```

Send the specified messages to the player.

The messages support **PlaceholderAPI** and **color codes**.


## SEND_TITLE
```yaml
on-activation:
  action-name:
    action: "SEND_TITLE" <*>
    title: "yourTitle" <*>
```

Send the specified title to the player.

`title` syntax:
```yaml
title: "Title<*>,Subtitle,fadeIn,stay,fadeOut"
```

- `Title` -> The title main text.
- `Subtitle` -> The subtitle.
- `fadeIn` -> Time in ticks that takes the title to fade in. [number]
- `stay` -> Time in ticks for the title to stay. [number]
- `fadeOut` -> Time in ticks that takes the title to fade out. [number]


## SPAWN_ENTITY
```yaml
on-activation:
  action-name:
    action: "SPAWN_ENTITY" <*>
    entity-type: "yourEntity" <*>
    custom-name: "yourName" # The entity custom name. (You can use %player% placeholder)
    location: "yourLocation" # The location where to spawn the entity. (ACTIVATING_LOCATION by default)
    direction: "yourDirection" # The direction where the entity will go. (DOWN by default)
    stay-time: [number] # Delay before removing the entity, in seconds.
    on-death-action: "anotherAction" # Execute another action when this entity is dead or removed.
```

If you want to just spawn an entity without any mining, use this action.

To search the **entity enum type**, search on your browser "entity type enum list spigot [yourServerVersion]".

## SPAWN_MINER
```yaml
on-activation:
  action-name:
    action: "SPAWN_MINER" <*>
    entity-type: "yourEntity" <*>
    range: "yourRange" <*> # The entity mining range.
    max-range: "yourMaxRange" The entity mining max-range.
    location: "yourLocation" # The location where to spawn the entity. (ACTIVATING_LOCATION by default)
    custom-name: "yourName" # The entity custom name. (You can use %player% placeholder)
    direction: "yourDirection" # The direction where the entity will go. (DOWN by default)
    speed: [number] # The movement speed.
    mine-speed: [number] # Delay between explosions, in ticks.
    stay-time: [number] # Delay before removing the entity, in seconds.
    on-death-action: "anotherAction" # Execute another action when this entity is dead or removed.
```

Summon the selected entity and make it mine for you, the mining shape is a cuboid, based on the specified range.

To search the **entity enum type**, search on your browser "entity type enum list spigot [yourServerVersion]".

You should avoid using entities such as `LIGHTNING` or `TNT` because they have a short live-time and they won't work well with the movement.

## SPAWM_PARTICLE
```yaml
on-activation:
  action-name:
    action: "SPAWN_PARTICLE" <*>
    particle: "yourParticle" <*>
    location: "yourLocation" # The location where to spawn the particle. (ACTIVATING_LOCATION by default)
```

Spawn the selected particle at the given location.

`particle` syntax:
```yaml
particle: "PARTICLE_ENUM_NAME<*>,count,offSetX,offSetY,offSetZ,extra"
```

To search the **particle enum name** search on your browser "particle enum list spigot [yourServerVersion]".

- `PARTICLE_ENUM_NAME` -> The particle to spawn.
- `count` -> How many particles will be spawned. [number]
- `offSetX` -> Random range on the x axis where the particle can spawn. [number]
- `offSetY` -> Random range on the y axis where the particle can spawn. [number]
- `offSetZ` -> Random range on the z axis where the particle can spawn. [number]
- `extra` -> Extra value that modify the particles (usually the speed). [number]