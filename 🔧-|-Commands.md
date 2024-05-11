To see the command permissions click [here](https://github.com/Pulsih/PrisonEnchants-Wiki/wiki/%E2%9A%99%EF%B8%8F-%7C-Permissions).


## Commands mechanism
PrisonEnchants's commands use an unique way to manage the final result of the execute commands.

Thanks to the `command modifier arguments` you can determine if the command will be **executed silently**, if the possible receiver of the command will **receive the message** or not and many other features.

Adding one of these arguments at the **end** of the command will modify the command behaviour.

> [!NOTE]
> Not every command is provided with these modifies.

### Command modifier arguments
- `silent=true` | _Makes the execute command **silent** for who sent it. (Usefull when adding tokens through the console without spamming the chat)_
- `target_silent=true` | _Makes the execute command **silent** for the receiver. (Example: The player won't receive the message that he received tokens)_
- `bypass_cost=true` | _Allows you to enchant items with enchants without paying._
- `apply_multiplier=true` | _When using the **economy add cmd**, it will add tokens based on the players multiplier (Normally the multipliers are ignored)_

> [!NOTE]
> To be allowed to use these commands modifies you need have the permission `prisonenchants.admin`


## Examples
![image](https://github.com/Pulsih/PrisonEnchants-Wiki/assets/74119488/ec1c9168-702f-4814-b8d5-bd7638fbff43)
_(Add tokens to everyone silently)_

![image](https://github.com/Pulsih/PrisonEnchants-Wiki/assets/74119488/fbf8826b-23fc-45c0-9148-7d057643cd43)
_(Enchant the item with 1 level of speed without paying)_


## Specific situations
### **1# Avoiding TokenFinder from spamming the chat**

![image](https://github.com/Pulsih/PrisonEnchants-Wiki/assets/74119488/9af6f082-6f1d-414e-8485-d30300e68e7d)

We use `silent_target=true` + the token recap feature to notify the player about the tokens he received **once a while**.
