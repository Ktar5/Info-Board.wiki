InfoBoard Reborn hooks in to PlaceHolderAPI to get all there placeholders... there are a lot of them.

## Valid Placeholders
PlaceholderAPI has made an alphabetical list off all the Expansions. [PlaceholderAPI placeholders](https://github.com/PlaceholderAPI/PlaceholderAPI/wiki/Placeholders). All the info about what placeholders and what command to execute are also listed on there.

Here are the links to the list on Spigot:
[link-1](https://www.spigotmc.org/wiki/placeholderapi-placeholders/), [link-2](https://www.spigotmc.org/wiki/placeholderapi-plugin-placeholders-page-1/), [link-3](https://www.spigotmc.org/wiki/placeholderapi-plugin-placeholders-page-2/)

## Placeholders explained
Placeholders are easy to use you just need to know which expansion to download.
 
Let's take an example from the default board.yml file. On one of the lines you can see `'&e%player_health%&a/&c%player_max_health%'`. As you can see a placeholder is defined by the percentage symbols (%...%). So in this example there are two placeholders. The first one get's the players health the other one get the players max health. Pretty simple, but now what expansion do you need? Most of the time the name of the expansion is the first word between the percentage symbols, in this case the expansion is Player. It could be that it's not the same. If it doesn't you can check the list linked above to see what the correct one is. 

To download an expansion mannually do: `/papi ecloud download <expansion name>`in console or by an **OP player**, so in this case: `/papi ecloud download player`

## Old placeholders
The old placeholders with '<' and '>' are no longer in use. they have been replaced by '%'. Also the old placeholders like <player> don't work (in version 2.0.0 or above). For more info on **valid placeholders** look on the top of the page.
 * Example: OLD: `<player>` | NEW: `%player_name%` 
    (don't forget "/papi ecloud download player")
 * Example: OLD: `<money>` | NEW: `%vault_eco_blance%` 
    (don't forget "/papi ecloud download vault")


## Not Supported?
Lucky you; send me a message, post an issue or post something on spigot. I (pixar02) will make your expansion for your given plugin... 
On the condition that:
1. It doesn't **already exist**
2. You don't ask me to **add a placeholder** to an expansion that **isn't mine**.
3. The plugin has **straight code** (Doesn't have to be an API just simple to get.)
4. **I won't buy premium plugins to create placeholders...**

## Custom Expansions
Here I (pixar02) will give a list of plugin expansions I created already for you guys!
* [GriefPrevention-Expansion](https://www.spigotmc.org/resources/griefprevention-expansion.44640/)
* [PowerRanks-Expansion](https://www.spigotmc.org/resources/powerranks-expansion.46371/)
* [McCombatLevel-Expansion](https://www.spigotmc.org/resources/mccombatlevel-expansion.47040/)
* [Worldborder-expansion](https://www.spigotmc.org/resources/worldborder-expansion.57000/)

## Requested Expansions
Here is a list of all the expansions I (pixar02) have been asked to do (so far).
* [SkyWars](https://dev.bukkit.org/projects/skywars)
* Timer expansion
* [MythicMobs](https://www.spigotmc.org/resources/%E2%9A%94-mythicmobs-%E2%96%BAthe-1-custom-mob-creator%E2%97%84.5702/)
* More soon

## Installing custom expansion?
It is very simple, just follow these steps.
1. Download PlaceholderAPI and plugin required by the expansion and put them in your plugins folder
2. Start server
3. Put this expansion in plugins/PlaceholderAPI/expansions
4. Do /papi reload in console
5. Use one of the given placeholders form the expansion in a plugin that hooks in PlaceHolderAPI