## Overview
### General
* [`/ibr`](https://github.com/Ktar5/Info-Board/wiki/Command-Usage#ibr)
* [`/ibr set <page>`](https://github.com/Ktar5/Info-Board/wiki/Command-Usage#ibr-set-page)
* [`/ibr show`](https://github.com/Ktar5/Info-Board/wiki/Command-Usage#ibr-sow)
* [`/ibr hide`](https://github.com/Ktar5/Info-Board/wiki/Command-Usage#ibr-hide)
* [`/ibr toggle`](https://github.com/Ktar5/Info-Board/wiki/Command-Usage#ibr-toggle)
* [`/ibr reload [file]`](https://github.com/Ktar5/Info-Board/wiki/Command-Usage#ibr-reload-file)

### Arguments
* `<required>`: you must specify this argument when running the command
* `[optional]`: you do not need to specify this argument. A default will be used if none are given.

## Command Details
### `/ibr`
**Permission**: n/a

**Info**: Shows all the possible command with explanation.

### `/ibr set <page>`
**Permission**: ibr.set

### `/ibr show`
**Permission**: ibr.toggle

**Info**: Shows the scoreboard if it isn't shown.

### `/ibr set`
**Permission**: ibr.toggle

**Info**: Hides the scoreboard if it isn't hidden.

### `/ibr toggle`
**Permission**: ibr.toggle

**Info**: Toggles the visibility of the scoreboard.

### `/ibr reload [file]`
**Permission**: ibr.reload

**Arguments**: 
* `[file]` can be: board, config, messages or all. When left empty it will reload all the files.

**Info**: Reloads the plugin or the given file