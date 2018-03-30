# The Basics
Assuming that you already installed the plugin and didn't have any errors, continue reading this page; else check the [Instalation](https://github.com/Ktar5/Info-board/wiki/Installation) page. 

## Default files
By default the plugin gives you a few files. One of them is the board.yml file. You can change the scoreboards in there in a way you like or create them.
Default board.yml [File](https://github.com/Ktar5/Info-Board/blob/master/src/main/resources/board.yml).

There is also the config.yml here you can change a debug mode, update msg, custom varaibles,... Default config.yml [File](https://github.com/Ktar5/Info-Board/blob/master/src/main/resources/config.yml). 

Some other files are messages.yml and the varaibles.yml file. In the messages.yml you can change the messages that appear (if there are any). Default messages.yml [File](https://github.com/Ktar5/Info-Board/blob/master/src/main/resources/messages.yml)

 varaibles.yml is just a INFO file about all the PLACEHOLDERAPI placeholder plugins. if you plugin is not in there there is a chance it's not supported. More over placeholder on [PlaceholderAPI](https://github.com/Ktar5/Info-board/wiki/PlaceholderAPI) page.


## Features
If you want a fancy scoreboard, you can Enable Scrolling text and changeable text in the config file. These are disabled by default.

### Per world scoreboard
A scoreboard per world? We got it, read this section for more info about it!
To set up the scoreboard per world all you need to know is the world's name (this is **case-sensitive**).Then you create a board in the board.yml file, with instead of GLOBAL in the default config the world you want to show this board. Here is an example, I want to show the second board only in the nether (the nether isn't called the nether it's called world_nether): 

![](https://i.imgur.com/R310mV9.png)

The rows are still editable!

### Per rank scoreboard
A scoreboard per rank? We got it, read this section for more info about it!
To set up a scoreboard per rank all you need to know is the rank's name (this is **case-sensitive**). Then you create a board in the board.yml file, but instead of DEFAULT in the default board file the rank you want to show the board to, goes there. Here is and example, I want to show the second scoreboard only to the people with the rank Admin: 

![](https://i.imgur.com/2KEjHAc.png?1)

The rows are still editable!

### Scrolling text
if you want scrolling text in your scoreboard, follow these steps:
1. Enable it in the config.yml .
2. The line that you want to have scrolling on add `<scroll>` in it.
   Ex: `'Hello World!'` => `'<scroll> Hello World!'`
3. Reload the PLUGIN, if you reload the server you may lose the changes you made in the config.

### Changeable text
Everyone want more text on 1 line then just a few words. So if you want to have "multiple" lines on the same line you could use this feature. Follow these steps to use it correctly:
1. Enable it in the config.yml .
2. Create you Changeable in the config.yml (by default there is one "healthloc")
3. Make your lines as you want it. (order TOP -> BOTTOM)
4. Then change how fast it should cycle though the lines. (in seconds)
5. Reload the PLUGIN,  if you reload the server you may lose the changes you made in the config.

### Conditions
if you want to check if something is true/false or equals a value, use these steps:
1. Enable Conditions in the config.yml
2. The line you want to have the condition shown do `<condition_<variable>>`
3. To create your own check, name it someething.
4. Under Check placeh the placeholder you want to check
5. Under Awnsers place all the possible awnsers you want to awnser and what it should become
6. Change the interval to adjust the speed of the check (in seconds)
7. Reload the PlUGIN, if you reload the server you may lose the changes you made in the config.