Send one or more messages to the player.

> [!NOTE]
> Properties marked with `<*>` are necessary.

```yml
on-activation:
  action-name:
    action: "SEND_MESSAGE" <*>
    message: <*>
      - "Message1"
      - "Message2"
```

The messages support **PlaceholderAPI** and [colors](https://github.com/Pulsih/PrisonEnchants-Wiki/wiki/%E2%99%BB%EF%B8%8F-%7C-Legacy%E2%80%90To%E2%80%90New-Format).