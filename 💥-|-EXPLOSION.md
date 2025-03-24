Generate an explosion with all possible customizations.

> [!NOTE]
> Properties marked with `<*>` are necessary.

```yml
on-activation:
  action-name:
    action: "EXPLOSION" <*>
    explosion-type: "explosionType" <*>
    range: "yourRange" <*>
    max-range: "yourMaxRange"
    height: "yourRange"
    max-height: "yourMaxRange"
```

Explosion types:
- `CUBE` | Create a cube with _range_ as radious.
- `LAYER` | Create a cube with _range_ as width and _height_ as height.
- `SPHERE` | Create a sphere with _range_ as radious.
- `TNT` | Create a minecraft-like tnt explosion with _range_ as power.

`height` and `max-height` are required only when using `LAYER` as explosion type.

### Range configuration
- `range` -> Is the base range that is used as radius.
- `max-range` -> Is the max range value that won't be exceeded (in case of calculations).

You can use a normal **number** as range, or 2 automatic calculations:
- `BASED_ON_LEVEL` -> The range amount will be equals to the current enchant level.
- `DYNAMIC` -> Returns an average between the current level and the max range (Needs to specify the **max-range**).

### Example with DYNAMIC range
```yml
max-level: 4

on-activation:
  explode:
    action: "EXPLOSION"
    explosion-type: "CUBE"
    range: "DYNAMIC"
    max-range: "20"
```
`range = "DYNAMIC", max-range = 20, max-level = 4` -> Calculation: `(max-range / max-level) * currentLevel`.

Range in different levels:
- `1` -> **range = 5**.
- `2` -> **range = 10**.
- `3` -> **range = 15**. 
- `4` -> **range = 20**.