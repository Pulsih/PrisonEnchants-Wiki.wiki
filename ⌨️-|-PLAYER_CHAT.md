Force the player to chat (At difference from SEND_MESSAGE, this action will make the player type a message in chat, or execute a command).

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