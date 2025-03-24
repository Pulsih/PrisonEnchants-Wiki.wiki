Spawn the specified entity.

> [!NOTE]
> Properties marked with `<*>` are necessary.

```yml
on-activation:
  action-name:
    action: "SPAWN_ENTITY" <*>
    entity-type: "yourEntity" <*>
    custom-name: "yourName"
    movement: "movement"
    movement-delay: seconds
    movement-loop: true/false
    stay-time: seconds
    on-death-action: "anotherAction"
```

[Where to find the different entity namespacekeys?](https://github.com/Pulsih/PrisonEnchants-Wiki/wiki/%F0%9F%93%91-%7C-Find-Sound,-Particle-&-Entitiy-NamespaceKeys)

Values explanation:
- `entity-type` | The entity namespacekey.
- `custom-name` | The name that will be seen over the entity.
- `direction` | The name that will be seen over the entity.
- `custom-name` | The name that will be seen over the entity.
- `movement` | The movement to execute, or a custom movement id from **custom_movements.yml** file.
- `movement-delay` | The delay in seconds between each movement. (You can use decimals)
- `movement-loop` | Choose if repeating the movement or not. (If not, it will stop once finished the movement)
- `stay-time` | The time in seconds before the entity will be despawned. (By default 5 seconds)
- `on-death-action` | Another action, between the one of the enchant actions, to be run once the entity get despawned.

### Movement types
Here is a list of all the available movements that an entity can do.
- `MOVE_FORWARD` | Move the entity forward compared to where he is looking.
- `MOVE_RIGHT` | Move the entity to the right compared to where he is looking.
- `MOVE_BACKWARDS` | Move the entity backwards compared to where he is looking.
- `MOVE_LEFT` | Move the entity to the left compared to where he is looking.
- `MOVE_UP` | Move the entity up by 1 block.
- `MOVE_DOWN` | Move the entity down by 1 block.
- `ROTATE` | Rotate the entity by 90°.
- `SET_X_ROTATION` | Set the x head rotation to the specified value.
- `SET_Y_ROTATION` | Set the y head rotation to the specified value.
- `RESET_Y` | Set the y head rotation to 0. (Doesn't required additional arguments)

> [!NOTE]
> By default, movements increase by **1 block**, but you can specify the value using this format: `ACTION-value`
>
> **Example found in dancing_zombie.yml**: `ROTATE-30` (Rotate the head by 30°)

If a **custom movement** has been specified, it will execute the whole list of movements, waiting `movement-delay` between each step.

If `movement-loop` is enabled, the movement type or custom movement will be **executed from the beginning**, till the entity gets removed.

### Example of on-death-action found in nuke
When the TNT has been spawned, play the spawn sound, and when the TNT has been removed, execute the explosion action.

```yml
on-activation:
  spawn-nuke: # Spawn 4 nukes.
    action: "SPAWN_ENTITY"
    entity-type: "tnt"
    apply-random-velocity:
      - "[0.2, 1, 0.2]" # x, y, z
      - "[0.2, 1, 0]"
      - "[0, 1, 0.2]"
      - "[-0.2, 1, -0.2]"
      - "[-0.2, 1, 0]"
      - "[0, 1, -0.2]"
      - "[-0.2, 1, 0.2]"
      - "[0.2, 1, -0.2]"
    stay-time: 10

    on-death-action: "explode"
    on-end-action: "play-spawn-sound"

    loop-times: 3 # The first time + 3 more = 4 TNTs spawned.
    loop-delay: 10 # In ticks, if not specified, will use at least 1 to avoid crashes.

  play-spawn-sound: # Play a sound when spawning a nuke.
    depend-on-action: true
    action: "PLAY_SOUND"
    sound: "ENTITY_CHICKEN_EGG,5,1,true"
    on-end-action: "spawn-particle"

  explode: # Explode when the nuke has been removed.
    # When an action depend on another one, and it does not
    # specify its location, it will use the location of the action
    # origin (this will explode at the entity death location).
    depend-on-action: true
    action: "EXPLOSION"
    explosion-type: "SPHERE"
    range: "DYNAMIC"
    max-range: 12
    on-end-action: "play-explosion-sound"
```