Spawn an entity that mines over time.

> [!NOTE]
> Properties marked with `<*>` are necessary.

```yml
on-activation:
  action-name:
    action: "SPAWN_MINER" <*>
    entity-type: "yourEntity" <*>
    custom-name: "yourName"
    movement: "movement"
    movement-delay: seconds
    movement-loop: true/false
    stay-time: seconds
    on-death-action: "anotherAction"

    # Seems familiar? The spawn miner action is a fusion between SPAWN_ENTITY and EXPLOSION action, it's really that simple!
    explosion-type: "explosionType" <*>
    range: "yourRange" <*>
    max-range: "yourMaxRange"
    height: "yourRange"
    max-height: "yourMaxRange"

    mine-delay: ticks
```

The `SPAWN_MINER` action contains the **base** of `SPAWN_ENTITY` to spawn the entity that will move **+** the **base** of `EXPLOSION` action to create explosions.

- Learn about the **spawning entity section** [here](https://github.com/Pulsih/PrisonEnchants-Wiki/wiki/%F0%9F%90%BC-%7C-SPAWN_ENTITY).
- Learn about the **explosion section** [here](https://github.com/Pulsih/PrisonEnchants-Wiki/wiki/%F0%9F%92%A5-%7C-EXPLOSION).

### Value `mine-delay`
The only additional value is `mine-delay`: It defines the delay, in ticks (20 ticks = 1 second), before each explosion.

> [!NOTE]
> If the mine-delay is not specified, it will use 5 as default.

### Examples found in apocalypse.yml
Spawn a zombie in a random location within 5 blocks that mines cubes every 5 ticks while going down.
```yml
on-activation:
  spawn-miner:
    action: "SPAWN_MINER"
    location: "RANDOM[5]"
    entity-type: "zombie"
    movement: "MOVE_DOWN"
    movement-delay: 0.2
    movement-loop: true
    stay-time: 10
    custom-name: "<green><b>%player%'s Zombie"

    explosion-type: "CUBE"
    range: "BASED_ON_LEVEL"
```