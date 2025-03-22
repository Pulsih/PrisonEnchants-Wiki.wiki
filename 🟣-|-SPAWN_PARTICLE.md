Spawn the selected particle at the given location.

> [!NOTE]
> Properties marked with `<*>` are necessary.

```yml
on-activation:
  action-name:
    action: "SPAWN_PARTICLE" <*>
    particle: "particle.namespacekey<*>,count,offSetX,offSetY,offSetZ,extra" <*>
```

[Where to find the different particle namespacekeys?](https://github.com/Pulsih/PrisonEnchants-Wiki/wiki/%F0%9F%93%91-%7C-Find-Sound,-Particle-&-Entitiy-NamespaceKeys)

Values explanation:
- `particle.namespacekey` | The particle to spawn.
- `count` | How many particles will be spawned.
- `offSetX` | Random range (a numer) on the x axis where the particle can spawn.
- `offSetY` | Random range (a numer) on the y axis where the particle can spawn.
- `offSetZ` | Random range (a numer) on the z axis where the particle can spawn.
- `extra` | Extra value (a numer) that modify the particles (usually the speed).

> [!NOTE]
> Some particles are special, such as **ENTITY_EFFECT**: the values of _offset_ and _extra_ will manage the color (RED, GREEN, BLUE and Size)