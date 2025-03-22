Plays a sound, for the player or for everyone near the location.

> [!NOTE]
> Properties marked with `<*>` are necessary.

```yml
on-activation:
  action-name:
    action: "PLAY_SOUND" <*>
    sound: "sound.namespacekey<*>,volume,pitch,ambient" <*>
```

[Where to find the different sound namespacekeys?](https://github.com/Pulsih/PrisonEnchants-Wiki/wiki/%F0%9F%93%91-%7C-Find-Sound,-Particle-&-Entitiy-NamespaceKeys)

Values explaination:
- `sound.namespacekey` | The sound to play. (This is the only value needed)
- `volume` -> The volume (a number) of the sound. (How far it will be heard)
- `pitch` -> The pitch (a number) of the sound. (Speed up or slow down the sound)
- `ambient` -> If the sound will be played only for the player or for everyone around. (true/false: false by default)