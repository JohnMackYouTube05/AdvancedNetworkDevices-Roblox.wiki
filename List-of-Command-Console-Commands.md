# Commands
This page provides all of the commands that can be used on the clocks and their valid parameters, as well as some usage examples.
Every command is structured as follows: [command] '[parameter]' (Any parameter passed into these commands **must** be wrapped in single quotes, or else the command will not work recognize the parameter.)

## clock
**Function:** Changes the clock size.
**Accepted Parameters:**

 - 'small'
 - 'large'

Any other parameter used with this function will send back an error.
**Usage Example:** `clock 'large'`

## datecolor
**Function:** Changes the text color of the label showing the current date.
**Accepted Parameters:**
- 'red'
- 'gold'
- 'green'
- 'yellow'

**Usage Example:** `datecolor 'red'`

## hourminutecolor
**Function:** Changes the text color of the label showing the current hour and minute.
**Accepted Parameters:**
- 'red'
- 'gold'
- 'green'
- 'yellow'

**Alternate Command Name:** `hmcolor`

**Usage Example:** `hourminutecolor 'yellow'`

## secondscolor
**Function:** Changes the text color of the label showing the current second.
**Accepted Parameters:**
- 'red'
- 'gold'
- 'green'
- 'yellow'
**Alternate Command Name:** `seccolor`

**Usage Example:** `secondscolor 'green'`

## playsound
**Function:** Plays a sound with the specified audio ID through the clock's inbuilt speaker.
- This command's parameter is optional. Specifying a parameter of '0', two single quotes with nothing in between them, or no quotes at all will tell the clock to stop playing the sound.
**Accepted Parameters:**
- '0'
- ''
- the asset id of any (non-archived) audio on the Roblox Library.

**Usage Example:** `playsound '4909082864'`

## alarm
**Function:** Turns on the corresponding alarm LED, and plays the corresponding pixel art design and sounds.

**Accepted Parameters:**

- 'tornado' - Turns on the red LED, while playing the text-to-speech tornado warning and playing the corresponding animation.
- 'lockdown' - Turns on the blue LED and makes it blink, while playing the lockdown announcement and displaying the corresponding animation.
- 'fire' - Turns on the white LED and makes it blink, while playing a fire alarm announcement and displaying the corresponding pixmap.
 - 'evac'/'evacuate' - Turns on the white LED and makes it blink, while playing a siren and a voice announcement to evacuate the building, and displaying "Evacuate" as a pixmap on the display.
- 'hold' - Turns on the blue LED, while displaying "HOLD" on the screen as a pixmap.
- 'test' - Turns on all 3 LEDs and makes them blink, while displaying "TEST" on the screen as a pixmap.
- 'clear' - Turns off all LEDs, and plays an all-clear announcement, while scrolling the same thing that the announcement says across the display.

**Usage Example:** `alarm 'lockdown'`

## message

**Function:** Scrolls a custom message across the display for a few seconds before returning to the default clock mode.
*Please note that anything longer than a short sentence or two will be most likely truncated.*

**Accepted Parameters:**

- You can literally wrap any small amount of text in single quotes. and it will scroll across the display.

**Usage Example:** `message 'Hello World!'`

**Alternate Command Name:** `msg`

## setclockname

Sets the name of the clock (Defined in the module script). More use on this function coming soon.

**Usage Example:** `setclockname 'Rick Roll Clock'`

**Accepted Parameters:** Any string wrapped in single quotes.

## getclockname

Returns the currently set name of the clock.

**Usage Example:** `getclockname`

**Accepted Parameters:** N/A (No parameters needed)

## help
**Function:** Displays the help menu in the command console.

**Accepted Parameters:** N/A

## bell
**Function:** Plays a 700 Hz tone for 4 seconds (like a school bell).

**Accepted Parameters:** N/A
___

