> [!IMPORTANT]
> In order to use these placeholders you MUST download [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/), otherwise they won't be displayed.

> [!NOTE]
> PrisonEnchants already register the placeholders to your server, you won't have to type or download anything.
>
> You can see the registered placeholders in-game with the command **/pe placeholders**.

### **Enchant placeholders:**
Identifier | Description
------------- | -------------
**%prisonenchants_base_cost:enchantName%** | _Get the base cost of the selected enchant._
**%prisonenchants_cost:enchantName%** / **%prisonenchants_cost:enchantName:number%** | _Get the actual cost of the selected enchant at the current level (You can also specify how the cost would be with more levels adding another `:` and your number at the end, for example `:3`._
**%prisonenchants_current_level:enchantName%** | _Get the current level of the selected enchant in your hand._
**%prisonenchants_description:enchantName%** | _Get the description of the selected enchant._
**%prisonenchants_displayname:enchantName%** | _Get the displayname of the selected enchant._
**%prisonenchants_enchant_economy:enchantName%** | _Get the economy name is use of the selected enchant._
**%prisonenchants_current_maxlevel:enchantName%** | _Get the max level of the selected enchant._

> [!NOTE]
> `enchantName` is your desired enchant, `number` is your desired number.


### Economy placeholders:
Identifier | Description
------------- | -------------
**%prisonenchants_[economyName]%** | _Returns how much `[economyName]` the player has (Already formatted with `.`)._

You can also format the placeholder adding at the end of it:
- **_long** | _Return the amount of [economyName] raw._
- **_formatted** | _Return the amount of [economyName] formatted._
- **_formatted_long** | _Return the amount of [economyName] formatted without decimals._

Where `[economyName]` is the name of the economy.

Example: `%prisonenchants_tokens_formatted%` -> `4.35k`