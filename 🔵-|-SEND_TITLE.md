Send a title to the player.

> [!NOTE]
> Properties marked with `<*>` are necessary.

```yml
on-activation:
  action-name:
    action: "SEND_TITLE" <*>
    title: "title<*>,subtitle,fadeIn,stay,fadeOut" <*>
```

Values explaination:
- `title` | The title main text. (supports colors)
- `subtitle` | The subtitle. (supports colors)
- `fadeIn` | Time, in ticks, that takes the title to fade in.
- `stay` | Time, in ticks, for the title to stay.
- `fadeOut` | Time, in ticks, that takes the title to fade out.

> [!NOTE]
> 20 ticks = 1 second.