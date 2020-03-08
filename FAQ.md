# Frequently Asked Questions
These are some of the questions we get asked quite frequently. We would appreciate it, if you check to see if your question has already been answered here, before asking us directly.

## The plugin doesn't load properly...
### Versions 3.x.x and higher
Make sure you have the following plugins installed:
* [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/)
* [ProtocolLib](https://www.spigotmc.org/resources/protocollib.1997/)
* Optional:
  * [Vault](https://www.spigotmc.org/resources/vault.41918/) (for economy, ranks, prefixes, etc.)
  * [EssentialsX](https://www.spigotmc.org/resources/essentialsx.9089/) (for economy, kits, AFK status, flying state, vanished state, etc.)
### Versions 1.x.x and 2.x.x
Make sure all the dependencies are installed:
* [Vault](https://www.spigotmc.org/resources/vault.41918/)
* [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/)
* [WorldGuard](https://dev.bukkit.org/projects/worldguard)*
* Any Economy plugin (EssentialsX, CraftConomy, iConomy, ...)**

## My placeholders don't work..
The newest version of PlaceholderAPI removed the auto download function for expansions. You will have to do it **manually** from now on. Here are some examples:
* **%player_name%** = Expansion name: `player`. Info displayed: The player's name. Download: `/papi ecloud download player`. Go [here](https://github.com/PlaceholderAPI/PlaceholderAPI/wiki/Placeholders#player) to find out more placeholders using this expansion.
* **%vault_eco_balance%** = Expansion name: `vault`. Info displayed: The player's Vault balance (balance associated with a [Vault](https://www.spigotmc.org/resources/vault.41918/)-compatible economy plugin such as Essentials/EssentialsX or CraftConomy). Download: `/papi ecloud download vault`, then make sure you have Vault installed on your server, otherwise this will not work. This will display as a value (without currency symbol); example: `23.50`.
* **%vault_eco_balance_fixed%** = Same as above (also same requirements) but will not display the player's change, only the whole dollar (or whatever your currency shall be).
* **%essentials_fly%** = Will tell you if you have toggled flight or not with the `/fly` command. Boolean value: `true` or `false`.

After you've downloaded your expansions, edit the placeholders in your boards, then type `/papi reload` followed by `/ibr reload`. This will make sure the expansions are properly hooked and that IBR properly reads them. Note: if things aren't working after running these commands: (1) make sure your placeholders are spelled correctly and reload the plugins again; (2) if they still don't work properly, restart the server.

TIP 1: You can download almost all of the expansions directly in-game, so long as you have enabled the PAPI ecloud in your PAPI config. For example: `/papi ecloud download <name>` (replace `<name>` with name of the expansion, without the `<>` characters). You can also download them manually, if you so choose; just simply download them directly form PlaceholderAPI's website and putting it in "plugins/PlaceholderAPI/expansions" folder.

TIP 2: The easiest way to find out what expansion you need to download is in the placeholder itself - for something like **%player_name%**, the first word before the underscore (`_`) is **player**, thus the command to run would be `/papi ecloud download player`

## I don't know where to find placeholders!
Some plugins have placeholders built-in and don't require an expansion; other plugins require you to download the expansion to make them work. For reference, you can find PAPI placeholders in any of these 4 sites. Make sure to double-check your plugin's overview page for links to placeholders; if all else fails, go here:
* Page 1: https://www.spigotmc.org/wiki/placeholderapi-placeholders/
* Page 2: https://www.spigotmc.org/wiki/placeholderapi-plugin-placeholders-page-1/
* Page 3: https://www.spigotmc.org/wiki/placeholderapi-plugin-placeholders-page-2/
* Alternatively, you can also find them on [GitHub](https://github.com/PlaceholderAPI/PlaceholderAPI/wiki/Placeholders) (updated list)

## Why are my MVdWPlaceholderAPI placeholders not being replaced?
or `Error by MVdWPlaceholderAPI: Unable to replace placeholders.`

This is most-likely because you don't have one of MVdW's plugins... don't ask me why you need them, it's just because it is a requirement for his version of PlaceholderAPI. More info on the PlaceHolderAPI plugin list.

Or for short:
MVdW placeholders
(Requires MVdWPlaceholderAPI and one of Maxims placeholder plugins)
* `%mvdw_<placeholder without brackets>%`

A list of MVdW placeholders can be found here: https://www.spigotmc.org/wiki/mvdw-placeholders/

***

## Notes
\*  WorldGuard placeholders have been known to break for each plugin update; do NOT rely on this to prevent boards from displaying in certain regions (there is no workaround at this time). Version 3.x.x of IBR removes this feature.
\** Essentials and/or any economy plugin is not required to use this plugin, only if you want to display things such as the player's balance.
###