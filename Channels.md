Channels store integer data on string keys - they're a lot like flags and counters. It is recommended to use channel names without white space or special characters other than underscores such as 1_fish or x (for the regex enjoyers, they should match /\w+/). Channels are very performant and do not busily poll. 
### Access modifiers:
Sometimes you might want to invert the value of a channel for a certain entity (or some similarly simple operation) without the use of a Math Controller. Access modifiers can accomplish this! Simply decorate a channel with some operations in brackets. For example, if we have channel x, we can make another channel x[+1,%3,==2] which will be tied to the value (x+1)%3==2. In addition to the basic arithmetic operations (+, -, *, /, %, ==, >, <, >=, <=, !) and bitwise operations (~, ^, &, |, <<, >>), we also support max and min which work as expected and x/, x>>, x<< which perform the corresponding operations with orders reversed (so ch[x/3] has value 3/ch). Finally, we support 'safe modulo' %s which is in the positive interval even for negative inputs. Note that for entities that set channels, modifiers have no effect. A channel switch on channel x[+1] will directly change the value of x.

### Channel Player Trigger
Modifies a specified channel when the player does a certain action inside the trigger. These actions include entering and leaving the zone, dashing and jumping. You can choose the operation to perform on the player action (such as addition, xor, etc)

### Channel Clear Controller
Clear certain channels with a certain prefix when constructed and can also set the value of a single channel.

### Channel Math Controller
Can be used to run short arithmetic scripts on channels and read flags, entity statuses and more. Information on scripts can be found at the [compiler](https://cloudsbelow.neocities.org/celestestuff/mathcompiler). Typical behavior is to run the script in the entity's update step if one of the used channels have been changed, though a polling rate can be set instead.
 - Compiled operations: the compiled script from the above site
 - Run immediately: runs the script as soon as a channel it uses is changed. This can cause infinite loops very easily so be careful!
 - Custom Polling Rate: If specified, how many frames between each execution of the script
 - Debug: Whether to print debugging information to the console (print statements will always print)

### Channel Switch
A core switch that changes a channel when a player hits it
 - on/off only: Whether the switch should only be usable in the on/off positions respectively
 - player/throwable/seeker toggle: Which entities can flip the switch
 - on/off value: the values to change the channel to
 - cooldown: How long until the switch can be used again

### Channel Sprite
An entity for displaying animations based on a channel. Animation states are read from Sprites.xml and work just like xmls for other entities. The animation played will be the one specified in "case[XYZ]" where [XYZ] is the current value of the channel. An example can be found in auspicioushelper/Graphics/Sprites.xml [here](/cloudsbelow/auspicioushelper/blob/main/Graphics/Sprites.xml)
 - Attached: Whether to try to attach this entity to moving blocks. Looks for blocks at exact entity position.
 - Edge type: Whether to loop through cases or clamp when value is greater than the number of provided animation states
 - offset X/Y: How much to offset the sprite from the entity position
 - xml spritename: The name of the sprite to use in Sprites.xml.
 - cases: The number of animation states provided in Sprites.xml

### Channelmover / Template Channelmover
Move between two node positions based on the least significant bit of the channel (original position of channel is even, node position if odd). Immediately changes direction when channel changes. Non-template channelmovers are obsolete.
 - Move time: the duration in seconds of the movement
 - Asym: the relative (asymmetric) speed of the movement of the outgoing block to the returning one

### Channelblock / Template Cassette Block
Appear based on the provided channel. Channelblocks are obsolete. See Template Cassette section for more information.

### Channel Booster
Booster that can be missing/normal/reverse based on a channel. Self-activating will change the channel every time you boost from it.

### Channel Jelly
Jellyfish that can be made inactive/into a platform/into an ice core block based on a channel value

### Channel Theo
Wymiki made me do this. I am not to be blamed for the horrors of this entity.
