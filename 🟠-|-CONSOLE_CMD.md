Run commands from the console.

> [!NOTE]
> Properties marked with `<*>` are necessary.

```yml
on-activation:
  action-name:
    action: "CONSOLE_CMD" <*>
    commands: <*>
      - "yourCommand1"
      - "yourCommand2"
```

In the commands list, you can specify as many commands as you want to be executed from the console.

> [!IMPORTANT]
> The command string must not start with the `/` (The console already add it by it-self)

The commands contains various **placeholders**, such as:
- `%player%` | Returns the **name** of the player that activated the enchant.
- `%enchant_level%` | Returns the **current level** of the enchant that has the player.

The console commands has also a `random number generator feature`:
- `random(from;to)` | Generate a **random number** between the 2 ranges (inclusive).

You can also edit the ranges by **adding or subtracting** other values: **random(%enchant_level% + 5; 20)**

### Example found in TokenMiner
```yml
on-activation:
  give-tokens:
    action: "CONSOLE_CMD"
    commands:
      - "tokens add %player% random(%enchant_level%-2;%enchant_level%+2) silent=true target_silent=true apply_multiplier=true"
```