PrisonEnchants gives a massive amount of choices to edit custom enchants, this is the place where everything will be explained!

## Displayname
The displayname is the name that will be shown in the item lore, you can also use color codes and hex colors, if you choose to add a prefix to the enchants in the config.yml (custom-enchantment-lore.enchantment-prefix), the name of the enchant will be prefix + enchant name for **every** enchant.
If the path is missing the enchant will use the default value "&7" + enchant name. 

Identifier | Value
-----------|------------
displayname | String


## Max Level
This section is self-explanatory, the **max level** of the enchant.
If the path is missing the enchant will use max level = 1 by default.

Identifier | Value
-----------|------------
max-level | Integer

## Enchant chance
The enchant chance is how likely is it to activate, this will only affect the enchant if the `activation-type` is on `BLOCK_BREAK`.
If the path is missing, the enchant will have the chance set to 100% by default.

Identifier | Value
-----------|------------
chance | Double (0.00...)

## Enchant cooldown
The enchant cooldown starts when the enchant has been activated, it is used most likely to reduce the usage of an enchant.
The cooldown value is in ticks (20 ticks = 1 second).
If the path is missing the enchant will have no cooldown.

Identifier | Value
-----------|------------
cooldown | Integer

## Activation message
The message sent to the player when the enchant is activated, remove the path or put "" to not send anything.
It works exactly the same as **messages.yml**, you can choose if sending 1 single message or more messages.

Identifier | Value
-----------|------------
activaction-message | String / List of Strings

## Activation title
The title sent to the player when the enchant is activated, remove the path or put "" to not send anything.
The values Fade-In, Stay and Fade-Out are in ticks (20 ticks = 1 second).
The last 3 values are optional, if not specified, the plugin will use 20 ticks by default.

Identifier | Value
-----------|------------
activaction-title | String(Title),String(Sub-Title),Integer(Fade-In),Integer(Stay),Integer(Fade-Out)

## Activation sound
The sound player to the player when the enchant is activated, remove the path or put "" to not send anything.
The last value is optional, if not specified, the enchant will use "false" by default, it is used to specify if the played sound should be "ambient" (true) or not (false), which means that the sound will be played for all nearby players (the distance of the sound is based on the sound volume).

Identifier | Value
-----------|------------
activaction-sound | String([Sound-Enum-Name](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Sound.html)),Integer(Volume),Integer(Pitch),Boolean(Ambient)

## Activation particle
The particle spawned when the enchant is activated, remove the path or put "" to not send anything.

Identifier | Value
-----------|------------
activaction-particle | String([Particle-Enum-Name](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Particle.html)),Integer(Volume),Integer(Pitch)

## Enchant activation type *
This value is **really important**, if not specified, the enchant will not be activated.
This is used to specify the way the enchant will be activated.

You can choose between `BLOCK-BREAK` and `INTERACT[LEFT/RIGHT/SHIFT_LEFT/SHIFT_RIGHT/UP_LEFT/UP_RIGHT]`

**BLOCK-BREAK** means that the enchant will be activated when mining blocks.

**INTERACT** means that the enchant will be activated when clicking with the item in the hand (You need to specify the click type inside the square brackets)
- LEFT -> Will activate when left clicking (both shifted and not)
- RIGHT -> Will activate when right clicking (both shifted and not)
- SHIFT_LEFT -> Will activate when shift + left clicking (only when shifting)
- RIGHT_RIGHT-> Will activate when shift + right clicking (only when shifting)
- UP_LEFT -> Will activate when left clicking (only when not shifting)
- UP_RIGHT -> Will activate when right clicking (only when not shifting)

(Example: If you want to replicate an enchant such as laser, you will type **activaction-type: "INTERACT[SHIFT_RIGHT]"**)

Identifier | Value
-----------|------------
activaction-type | String(Type)