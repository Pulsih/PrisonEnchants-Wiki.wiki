In this page you will understand how to `add` / `remove` economies, `editing` the one that already exist and adding `external economies`.

# Plugin economies
![image](https://github.com/Pulsih/PrisonEnchants-Wiki/assets/74119488/933c4c2e-1622-4bcb-b4c0-9bb14c4a8b9d)

By default, PrisonEnchants starts with **3** different economies: **Tokens**, **Gems** and **Shards**.
An economy can be used to pay for enchantments or to just have more currencies in the server.

The economy section contains **3 keys**, but only one of the is essential: `enabled:`
```yaml
economy:
  plugin-economies:
    tokens:
      enabled: true <*>
      color: "&6"
      first-join-amount: 100
```

### **Keys**
  - `enabled: true` | If not enabled, this economy won't be loaded to the server.
  - `color: "&6"` | The color that will replace the placeholder %economy_color% in the messages.
  - `first-join-amount: 100` | The amount of tokens given to the player the first time that he join in the server.

You must specify if the economy is enabled with `enabled: true/false`, the other paths can also not be specified.

When an economy is **not** enabled, it **won't be registered** to the server.

The **economy commands** will be registered to the server correctly only **after a restart**.

# Custom economies

# Adding / removing more economies