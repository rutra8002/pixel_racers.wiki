# Enabling debug mode
To turn on debug mode, open the 'config.ini' text file in the game files. There, you will find a variable called enable_debug; to enjoy the following benefits, simply set that value to 1.

# Advanced stats
When in Debug Mode, pressing the backslash key grants access to the "Advanced Stats" overlay. In the top-right corner, you'll find five lines of information: the current game version, screen resolution, FPS cap, current FPS, and the active display. Additionally, you'll have access to checkpoint data and detailed stats for each car on the map during gameplay. Also, when you left click anywhere on the map, your car teleports there. If you teleport inside a wall, the car will immediately warp back as a result of the way our collision works.


# Map maker
When you are in Debug Mode, there is an additional button in main menu, called "Make a map". Clicking it takes you to map maker display, in which you can create your own maps. To use map maker you need to know these shortcuts:
* `p` - player
* `c` - checkpoint
* `m` - first checkpoint
* `e` - enemy
* `u` - powerup
* `b` - banana
* `n` - brama
* `o` - arrow
* `q` - coin
* `v` - speedbump
* `x` - increase angle
* `z` - undo
* `↔` - change shape of brush
* `+` - increase size of brush
* `-` - decrease size of brush
* `1` - wall
* `2` - kujawski oil
* `3` - gravel
* `4` - ice
* `5` - spike
* `6` - pitstop

# Console

You can access console by clicking `
This is python console, with some custom commands:
* `set_coins(amount)` - Set the global coin count
* `infinite_nitro()` - Toggle infinite nitro
* `repair_tires()` - Repair all tires
* `super_speed(multiplier)` - Increase speed
* `invincible(duration)` - Temporary invincibility
* `fill_nitro()` - Fill nitro to 100%
* `teleport_checkpoint(checkpoint_number)` - Teleport to checkpoint
* `fast_win()` - Teleport to next checkpoint until game is won
* `reset_cheats()` - Reset all cheats to default
* `help()` - Display this help message