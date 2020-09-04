This page explains everything about all the commands. This includes the permissions they require and what they do.

## List of commands:
* [/ibr `toggle`](https://github.com/Ktar5/Info-Board/wiki/Commands-(New)#ibr-toggle)
* [/ibr `board`](https://github.com/Ktar5/Info-Board/wiki/Commands-(New)#ibr-board)
* [/ibr `ladder`](https://github.com/Ktar5/Info-Board/wiki/Commands-(New)#ibr-ladder)
* [/ibr `view <boardname> [playername]`](https://github.com/Ktar5/Info-Board/wiki/Commands-(New)#ibr-view-board-name-playername)
* [/ibr `skip`](https://github.com/Ktar5/Info-Board/wiki/Commands-(New)#ibr-skip)
* [/ibr `reload`](https://github.com/Ktar5/Info-Board/wiki/Commands-(New)#ibr-reload)
* [/ibr `update`](https://github.com/Ktar5/Info-Board/wiki/Commands-(New)#ibr-update)

***
#### `/ibr`
**Permission node:** ibr.command

**Default:** true

**Aliases:** `/ib` `/infob` `/iboard` `/InfoBoard` `/InfoBoardReborn`

Base command and help command.

****

#### `/ibr toggle`
**Permission node:** ibr.toggle

**Default:** true

**Aliases:** `/ibr show`   `/ibr hide`

Toggles the visibility of the scoreboard, `/ibr show` will ony show it if hidden and `/ibr hide` will only hide it when visible.

****

#### `/ibr board`
**Permission node:** ibr.inspect

**Default:** OP

...

***

#### `/ibr ladder`
**Permission node:** ibr.inspect

**Default:** OP

Gives you more info on your current ladder. A list of the boards that are in it, what permissions you have to see them, the next and current scoreboard

***

#### `/ibr view <board name> [playername]`
**Permission node:** ibr.view

**Default:** OP

**Arguments:**
   * `<boardname>` - The name of the board you want to see/shown
   * `[playername]` - The player that should see the board

If you want to see a specific board that you have permission for or if you want to show someone else a one of your boards (The sender will need to have the permission of that board!)

***

#### `/ibr skip`
**Permission node:** ibr.skip

**Default:** OP

Let's you skip a board.

***

#### `/ibr reload`
**Permission node:** ibr.reload

**Default:** OP

Allows you to reload the plugin

***

#### `/ibr update`
**Permission node:** ibr.update

**Default:** OP

Allows you to manually check for updates.

***