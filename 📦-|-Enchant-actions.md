```yml
on-activation:
  action-name: # <--- This is an action, the name can be whatever you want.
    action: "actionIdentifier"
    ... # Action values
```

## Action Types
PrisonEnchants has many different actions allowing you to fully customize your enchants.

Current action names:
- [`CONSOLE_CMD`](https://github.com/Pulsih/PrisonEnchants-Wiki/wiki/%F0%9F%9F%A0-%7C-CONSOLE_CMD) | Execute a command through console.
- `EXPLOSION` | Create an explosion that break blocks.
- `PLAY_SOUND` | Play a sound.
- `SEND_MESSAGE` | Send a message to the player.
- `SEND_TITLE` | Send a title to the player.
- `SPAWN_ENTITY` | Spawn an entity that can move.
- `SPAWN_MINER` | Spawn an entity that can move and mine.
- `SPAWM_PARTICLE` | Spawn a particle.

You can see all the defalt enchants created by me with all the actions set up [here](https://github.com/Pulsih/PrisonEnchants-Wiki)