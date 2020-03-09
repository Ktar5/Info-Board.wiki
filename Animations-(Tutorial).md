Previous versions of InfoBoardReborn (anything below 3.x) allowed you to use animations in the board. After much testing, the new way of handling it was not optimized and had errors with PlaceholderAPI. So, here is a tutorial for using one of PAPI's own animation expansions [Animations](https://github.com/PlaceholderAPI/PlaceholderAPI/wiki/Placeholders#animations), based on a plugin by **Niall7459**. Note: custom placeholders set in the InfoBoardReborn `config.yml` file will not work in these animations. The original IBR animations also used in this expansion include `Rainbow`, `Glow`, and `Scroll`.

# Disclaimer
Considering you are browsing this page right now, I am going to assume you already have a working infoboard. If not, please do so and confirm with yourself that the basics work.

***
## 1) Setting Up
Before you start working with the infoboard files, run the following commands (in order):
* `/papi ecloud download Animations`
* `/papi reload`
* `/ibr reload`

This will make sure the expansion is downloaded (if already downloaded, it will make sure it is updated) and that both IBR and PAPI successfully register the expansion. If you don't reload IBR afer PAPI, none of the placeholders will be replaced properly.

## 2) Using the Placeholders
Now that you've got the basics down, let's get some placeholders. These are not in any particular order, and you may not use all of them, but here they are anyway. Note: any `<>` characters you see within the placeholders do not need to be there. The general structure is simple, but you need to know one thing: any PAPI placeholders you wish to use in this placeholder need to be enclosed in curly brackets `{}` instead of percent signs `%%`. Examples will be shown.

### Scroll
One of the more-popular forms, this allows you to go past the 40-character limit of InfoBoardReborn without it giving you a bunch of errors.
* `%animations_scroll?width=32,space=32_Whatever you want to be displayed%`

**Options**
* `width`: The width of the text displayed.
* `space`: The spacing between the end of the text and when it appears again.

You'll have to experiment with the values to see which ones fit best, but this here generally suits your needs:
* `%animations_scroll?width=20,space=25_&eWelcome &f{player_name}&e to the server!%`

### Healthbar
Here's a fun one. This will display a player's health (requires the `player` expansion) as a letter, number, or special character (including symbols). Assuming you've set the board to update every few ticks (by default, it's in ticks) to keep up with the player's health.
* `%animations_healthbar?symbol=♥,fill=&c,empty=&7_{player_health}%`

**Options**
* `symbol` = What you want the value to be represented as.
* `fill` = The color you want your symbol to be to represent how much health the player still has
* `empty` = The color you want your symbol to be to represent how much health the player lost

### Blink
Pretty self-explanatory. This one makes your text...blink. Not much to this one, just text in the placeholder.
* `%animations_blink_This text blinks!%`

**Options**
* None

### Fade-In
Another self-explanatory one. This makes the text fade in this order: `black`, `dark gray`, `light gray`, `white`.
* `%animations_fadein_This text fades in!%`

**Options**
* None

### Fade-Out
Literally the opposite of the previous, it goes in this order: `black`, `dark gray`, `light gray`, `white`.
* `%animations_fadeout_This text fades out!%`

**Options**
* None

### Glow
Make your text glow! Unfortunately, this does not work with the infoboard title, but it's still cool.
* `%animations_glow?normal=&7,start=&d,middle=&5,end=&d,size=5,pause=10_This text is glowing!%`

**Options**
* `normal` = The normal color for the board text, when the text is not glowing
* `start` = The color your text will start to fade in as
* `middle` = The prominent color; the color that will stand out the most
* `end` = The color your text will end as
* `pause` = Time (in ticks) for the pause between glow cycles

### Right-Align
Not sure if this is used by a lot of servers, but it's a feature. This simply puts your text on the right side of the infoboard.
* `%animations_right_This text is right%`

**Options**
* None

### Left-Align
Same thing as above, but on the left.
* `%animations_left_This text is left%`

**Options**
* None

### Pulsating Text
A combination of fade-in and fade-out. Again, a simple one.
* `%animations_pulse?pause=1,color=multi_This test pulses in and out%`

**Options**
* `pause` = Number of times of the frames where the text is paused (i.e. 1 means 1*frame-update - 1 frame update is 1 tick)
* `color` = What color your text will be
  * Acceptable values: `red`, `yellow`, `green`, `cyan`, `blue`, `white`, `black`, `multi`
  * `multi` means every one of those colors

### Typewriter
Your text will appear as it does when you type text in a document.
Note: 
* `%animations_typewriter?cursor=.,reverse=true,pause=10_Typed text%`

**Options**
* `cursor` = The character you want the cursor to be; in a document, the default is a vertical bar `|`. This CANNOT be an underscore `_` or else it will break the infoboard!
* `reverse` =  A Boolean value (`true` or `false`). `true` means your text will appear to "delete" itself
* `pause` = Same pause value as that of "**Pulsating Text**".

### Wave
**! WARNING !** This placeholder is VERY buggy, and it is suggested you do NOT use it! If players start using this and ask why it is broken (and to please fix), this portion will be removed. This will remain here for people to experiment.

Your text will appear in all colors, going from right-to-left.
* `%animations_wave?colors="&e,&a,&c"_This is a rainbow wave%`

**Options**
* `colors` = What your rainbow colors will be; supports all Minecraft color and formatting values
  * Note 1: MUST be placed within quotes `"` else it will not format properly. If all else fails, copy the example

### Rainbow
Similar to "**Wave**", except instead of the text going from right-to-left as a rainbow, the entirety of the text changes colors.
* `%animations_rainbow_This text is a rainbow!%`

**Options**
* None

***

## 3) Done!
No, really...that's all! This is a super-simple animations expansion that can be used in a wide range of circumstances.
Example board files:
* v3.0.0 and above: [click here](https://pastebin.com/BXHqZF1w)
* v2.0.0 and below: [click here](https://pastebin.com/DLmDPTd8)

***
## Links
### PAPI Animations Expansion
* [Placeholders](https://github.com/PlaceholderAPI/PlaceholderAPI/wiki/Placeholders#animations)
* Download: `/papi ecloud download Animations`

### PlaceholderAPI
* [Spigot Page](https://www.spigotmc.org/resources/placeholderapi.6245/)
* [Wiki](https://github.com/PlaceholderAPI/PlaceholderAPI/wiki)
* [Placeholders](https://github.com/PlaceholderAPI/PlaceholderAPI/wiki/Placeholders)