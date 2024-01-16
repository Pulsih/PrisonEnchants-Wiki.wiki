In this page you will understand how to `add` / `remove` economies, `editing` the one that already exist and adding `external economies`.

# Plugin economies

![image](https://github.com/Pulsih/PrisonEnchants-Wiki/assets/74119488/94fc6920-03d6-4a63-bd6f-67222fb5ef46)


By default, PrisonEnchants starts with **3** different economies: **tokens**, **gems** and **shards**.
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

You must at least specify if the economy is enabled with `enabled: true/false`, the other keys can be ignored.

When an economy is **not** enabled, it **won't be registered** to the server.

The **economy commands** will be registered to the server correctly only **after a restart**.

# Custom economies

# Adding / removing more economies

When you download the plugin for the first time, your economies section will looks like this:
```yaml
economy:
  plugin-economies:
    tokens:
      enabled: true
      color: "&6"
      first-join-amount: 100
    gems:
      enabled: true
      color: "&a"
      first-join-amount: 0
    shards:
      enabled: true
      color: "&5"
      first-join-amount: 0
```

If you want to **edit** the plugin economies, follow these steps:

### Adding more economies
Let's say that you want to **add** another economy called `bricks`, the way to add it is pretty intuitive.

In your config, you want to **add another section**, with the name of our economy ("bricks"), then **fill it** with all the keys inside, our config file will look like this:
```yaml
economy:
  plugin-economies:
    tokens:
      enabled: true
      color: "&6"
      first-join-amount: 100
    gems:
      enabled: true
      color: "&a"
      first-join-amount: 0
    shards:
      enabled: true
      color: "&5"
      first-join-amount: 0
    bricks:
      enabled: true
      color: "&2"
      first-join-amount: 50
```

Doing so, your plugin will have now **4** economies, **tokens**, **gems**, **shards** and **bricks**.

The new economy added will have as color `&2` (green) and new players will start with `50` bricks.

### Removing existing economies

Using our previous config as example, we now want to **remove** the economy called `gems`.

To remove the gems economy, you simply have to delete the **gems section** and **all the paths inside**, so now our config will look like this:

```yaml
economy:
  plugin-economies:
    tokens:
      enabled: true
      color: "&6"
      first-join-amount: 100
    shards:
      enabled: true
      color: "&5"
      first-join-amount: 0
    bricks:
      enabled: true
      color: "&2"
      first-join-amount: 50
```