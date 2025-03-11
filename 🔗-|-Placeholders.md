> [!IMPORTANT]
> In order to use these placeholders you MUST download [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/), otherwise they won't be displayed.

> [!NOTE]
> PrisonEnchants already register the placeholders to your server, you won't have to type or download anything.
>
> You can see the registered placeholders in-game with the command **/pe placeholders**.

# Enchant placeholders

> Placeholder format: `%prisonenchants_placeolderIdentifier[FirstEnchantArgument][SecondPossibleNumberArgument]%`
>
> The **first** argument is needed to retrieve the information from it, the **second** one is optional and you can only use it in some placeholders.

Identifier | Description
------------- | -------------
%prisonenchants_base_cost[`enchantName`]% | **Get the base cost of the selected enchant.**
%prisonenchants_chance[`enchantName`][`level`]% | **Get the activation chance percentage at the level 1, or at the specified level in the second pair of parenthesis.**
%prisonenchants_cooldown[`enchantName`]% | **Get the base cooldown of the selected custom enchant.**
%prisonenchants_cost[`enchantName`][`levels`]% | **Calculate the cost of the next level + additional levels specified in the second pair of parenthesis.**
%prisonenchants_current_level[`enchantName`]% | **Get the current level of the selected enchant in your hand.**
%prisonenchants_description[`enchantName`]% | **Get the description of the selected enchant.**
%prisonenchants_displayname[`enchantName`]% | **Get the displayname of the selected enchant.**
%prisonenchants_enchant_economy[`enchantName`]% | **Get the economy name used from the selected enchant.**
%prisonenchants_maxlevel[`enchantName`]% | **Get the max level of the selected enchant.**
%prisonenchants_refund_amount[`enchantName`][`levels`]% | **Get the refund amount of the current level + additional levels specified in the second pair of parenthesis.**

> [!NOTE]
> `enchantName` is your desired enchant, `number` is your desired number.


# Economy placeholders
Identifier | Description
------------- | -------------
%prisonenchants_`economyName`% | **Returns how much `economyName` the player has (By default formatted with commas).**
%prisonenchants_`economyName`_total_multipliers% | **Returns the current total % of `economyName` multipliers for the player.**
%prisonenchants_`economyName`_temporary_multipliers% | **Returns the current total % of `economyName` temporary multipliers for the player.**
%prisonenchants_`economyName`_permanent_multipliers% | **Returns the current total % of `economyName` permanent multipliers for the player.**

You can also format the placeholder adding at the end of it:
- **_long** | _Return the amount of economyName raw._
- **_formatted** | _Return the amount of economyName formatted._
- **_formatted_long** | _Return the amount of economyName formatted without decimals._

> [!NOTE]
> `economyName` is your desired economy.

Example: `%prisonenchants_tokens_formatted%` -> `4.35k`