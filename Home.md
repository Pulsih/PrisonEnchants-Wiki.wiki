# IMPORTANT!
We ask you to **follow** the following tips to **avoid** errors or bugs while using the plugin! Thank you!

`1.` Make sure to **always** update your config files when you upgrade the plugin version.   
`2.` Please avoid touching some config parts if you don't know what are they used for, join my discord to get support instead.   
`3.` Remember that you must be verified to get support about PrisonEnchants in my discord.   

If you want to add `more enchants` you can join my discord and `suggest` them, they will be add `as soon as possible`!

# Basics

***

### **How does this plugin works?**
This is a custom-enchant plugin that allow servers to have exclusive enchants, with custom names, levels, cost, and much more! Every enchant is configuratble via config, messages and mechanics are also configurables!

***

### **"My enchants are not working, what can i do?"**
If you have `WorldGuard` installed, firstly check if you have the region claimed with the flag `BLOCK_BREAK` on the value `DENY`.   
If yes, you need to give him the value `ALLOW`, this prevent the explosions from breaking other blocks out the mine.

You can disable this `WorldGuard Check` by setting on false the option `addons.worldguard.hook`.   
You can still make the explosion ignoring some blocks by using the `Block-Blacklist`, situated in the config files of the folder `plugins\PrisonEnchants\CustomEnchants`.   

If you are using the plugin **[Prison](https://www.spigotmc.org/resources/prison.1223/)**, make sure the enable the support in the `autoFeaturesConfig.yml` config, putting the value `isProcessPrisonEnchantsExplosiveEvents` on true, and putting `PrisonEnchantsExplosiveEventPriority` on "NORMAL".   

If you are using the enchantment `DragonRush` and you have `WorldGuard`, you can't put the flag `MOB_SPAWNING` on `DENY`, otherwise the dragon won't spawn!