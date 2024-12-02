To see the command permissions click [here](https://github.com/Pulsih/PrisonEnchants-Wiki/wiki/%E2%9A%99%EF%B8%8F-%7C-Permissions).

# Commands List
Command | Description
------------- | -------------
**/prisonenchants discord** | _Shows the link to join the support discord._
**prisonenchants.economyList** | _Access to the `/prisonenchants economyList` command._
**prisonenchants.enchant** | _Access to the `/prisonenchants enchant` command._
**prisonenchants.enchantList** | _Access to the `/prisonenchants enchantList` command._
**prisonenchants.forceEnchant** | _Access to the `/prisonenchants forceEnchant` command. (Usefull for custom guis to force players to enchant the item in the hand)_
**prisonenchants.help** | _Access to the `/prisonenchants help` command. (Display all the info about commands)_
**prisonenchants.placeholders** | _Access to the `/prisonenchants placeholders` command._
**prisonenchants.reload** | _Access to the `/prisonenchants reload` command._

# Commands mechanism
PrisonEnchants's commands use an unique way to manage the final result of the execute commands.

Thanks to the `command modifier arguments` you can determine if the command will be **executed silently**, if the possible receiver of the command will **receive the message** or not and many other features.

Adding one of these arguments at the **end** of the command will modify the command behaviour.

> [!NOTE]
> Not every command is provided with these modifies.

# Command modifier arguments
- `silent=true` | _Makes the execute command **silent** for who sent it. (Usefull when adding tokens through the console without spamming the chat)_
- `target_silent=true` | _Makes the execute command **silent** for the receiver. (Example: The player won't receive the message that he received tokens)_
- `bypass_cost=true` | _Allows you to enchant items with enchants without paying._
- `apply_multiplier=true` | _When using the **economy add cmd**, it will add tokens based on the players multiplier (Normally the multipliers are ignored)_

> [!NOTE]
> To be allowed to use these commands modifies you need have the permission `prisonenchants.admin`

> [!NOTE]
> With the help of the tab completion you can see which modifiers are available for each command.

# Specific situations
### **1# Avoiding TokenFinder from spamming the chat**

![image](https://github.com/Pulsih/PrisonEnchants-Wiki/assets/74119488/9af6f082-6f1d-414e-8485-d30300e68e7d)

We use `silent_target=true` + the [economy recap](https://github.com/Pulsih/PrisonEnchants-Wiki/wiki/%F0%9F%92%B8-%7C-Economies#economy-recap) feature to notify the player about the tokens he received **once in a while**.
