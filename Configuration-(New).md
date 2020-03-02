## Overview
* [Config.yml]()

_InfoBoardReborn\boards_
* [Default.yml]() 
* [PlayerStats.yml](url) (source link)
* [ServerStats.yml](url) (source link)


### Config.yml

* [Updater]()
* [Debug]()
* [Force permission-board]()
* [Custom Variables]()
* [Board Update]()
* [Ladders]()
***

#### Updater
Description: Enable/disable the update checker.

Values: **true/false**

Default value: ``true``
***
#### Debug
Description: Enable/disable the debug mode.

Values: **true/false**

Default value: ``false``
***
#### Force permission-board
Description: Enable/disable, when true a board without a permission receives the permission: ibr.board.boardname .

Values: **true/false**

Default value: ``false``
***
#### Custom Variables
Description: Add reusable lines, variables. This way you only need to change the value once instead of multiple times.

Values: **variable:value**

Default value: 

``  <website>: yoursitehere.net``

``  <plugindev>: Ktar5 & pixar02``
***
#### Board Update
Description: The speed at which the boards are updated (in ticks). 

Values: **Integer (1 to 20)** (in ticks, 1 second = 20 ticks)

Default value: ``2``
***
#### Ladders
Description: Create custom ladders for your players.

Values: 
* **Inherit permissions**: When true, the ladders permissions node will be a master permission node.
* **boards**: Contains all the boards of the ladder. 

Default value: [see source file](url)

***

### Boards
* [Title]()
* [Rows]()
* [ShowTime]()
* [Disabled Worlds]()
* [disabled-worlds-acts-as-whitelist]()
* [Permission]()
* [Priority]()

***
#### Title
Description: The title of this board.
***
#### Rows
Description: The rows of the board (this is a list of Strings). The maximum ammount of rows you can have is 15.
***
#### Showtime
Description: The time this board is allowed to be seen. By default in seconds, you can change it to ticks by doing this: 120t (120 ticks = 6 seconds). 1 Second = 20 ticks
***
#### Disabled Worlds
Description: A list of world names, where this board is **not** allowed to be seen.
***
#### disabled-worlds-acts-as-whitelist
Description: Flip the Disabled Worlds list, instead of a blacklist it will become a whitelist. The board is only allowed to be seen in the worlds that are in the list.
***
#### Permission
Description: The permission for this board. You can leave this empty with '', when force permission-board is true and this section is empty, then it will become ``ibr.board.boardname`` (boardname = the actual name of the file, without .yml).
***
#### Priority
Description: The board's priority in a ladder, a high priority is shown first. With this you can sort the ladder a player has (Boards with equal priority are sorted alphabetically).
***
