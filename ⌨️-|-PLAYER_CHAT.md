Force the player to chat.

> [!NOTE]
> Properties marked with `<*>` are necessary.

```yml
on-activation:
  action-name:
    action: "PLAYER_CHAT" <*>
    messages: <*>
      - "Message1" # Normal chat message.
      - "/command" # Like a chat message, if starting with /, will force the player to execute that command.
```