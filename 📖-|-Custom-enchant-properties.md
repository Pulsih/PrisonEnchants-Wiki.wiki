> [!IMPORTANT]
> Custom enchants inherit all the properties of normal enchants!

> [!NOTE]
> Properties marked with <*> are necessary.

```yml
# The chance to activate the enchant, you can also use decimals.
# If not specified the enchant won't activate.
chance: "50%" <*>

 # The enchant cooldown in ticks (20 ticks = 1 second).
cooldown: 20

activation-type: "activationType" # The enchant activation type
on-activation:
  action-name:
    action: "actionType"
    ...
```

## Activation type
PrisonEnchants has currently **2** activation types.

### 1° | BLOCK-BREAK
```yml
activation-type: "BLOCK-BREAK"
```
Makes the enchant activate when breaking blocks.

### 2° | RAYCAST
```yml
activation-type: "RAYCAST[interaction]"
```
Activate the enchant at the closest block the player is watching, based on the specified `interaction`.

There are various interaction types:

- `RAYCAST[LEFT]` -> Activate the enchant when left-clicking.
- `RAYCAST[SHIFT_LEFT]` -> Activate the enchant when ONLY shifting + left-clicking.
- `RAYCAST[UP_LEFT]` -> Activate the enchant when ONLY NOT shifting + left-clicking.
- `RAYCAST[RIGHT]` -> Activate the enchant when right-clicking.
- `RAYCAST[SHIFT_RIGHT]` -> Activate the enchant when ONLY shifting + right-clicking.
- `RAYCAST[UP_RIGHT]` -> Activate the enchant when ONLY NOT shifting + right-clicking.
> **Continue to: [Enchant actions](https://github.com/Pulsih/PrisonEnchants-Wiki/wiki/%F0%9F%93%A6-%7C-Enchant-actions)**