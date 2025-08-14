Templates allow you to include sections of a room as a grouped entity in your maps! They let you give all sorts of behaviors these groups, such as being cassette blocks, dream blocks, zipmovers, falling blocks and more (and, of course, you can also combine these behaviors). To use templates, make a room titled zztemplates-[ROOMNAME] to store all your templated regions. Then, place a template filler over the region you want to turn into a group (This is not the room that the player enters - it is just a room to build the structures that get pasted in to the rest of the map). For the 'template' parameter of the filler, put some [TEMPLATENAME]. It's encouraged to add a node to act as the 'origin' of the entity group. If you don't add one, it defaults to the filler's top left corner. Finally, to use this group, simply use [ROOMNAME]/[TEMPLATENAME] as the template parameter in any of the template entities! Template recursion is a core feature of this mod - you can build up very complicated features by putting templates inside of eachother. Most vanilla entities and modded entities are 'supported', but not all of them will properly work in all cases since the template system makes assumptions about how classes are implemented. Templates can be used with every layer in loenn - decals, entities, triggers and both tile types. They automatically offset the depth of all items inside to provide correct layering. This offset can be customized.

## Curve following templates
These templates follow paths, either curved or straight. Paths have segments, with each segment going between 'stopping points'. They're built using nodes. There are two types of nodes - knots and regular. Knots are made by placing two nodes directly on top of eachother. These knots are the 'stopping points' that the segments run between. Further detail can be added using singlular nodes The 'spline' option allows a choice of spline type. The current options are
 - simpleLinear: This makes all nodes into knots. This is the most analogous to existing entities.
 - compoundLinear: Connects nodes within a segment with straight lines. Makes jagged paths.
 - centripetal/uniform Normalized/Denormalized: Varieties of curved splines. Each segment will smoothly run through the nodes and will sharply turn at knots. 'centripetal' and 'uniform' change how the spline is shaped (centripetal is generally more stable). Normalized splines move at a constant speed and denormalized splines move 'faster' where the distance between nodes is larger. It's reccomended to try playing around with these to find the mode you like.

Spline using entities have a 'Last Node is Knot' checkbox, ticked by default. When making loops, however, it may be desirable to uncheck this to smoothly define the lasat segment of the loop (or provide one continuous smooth shape in the case of the curved splines). Further details are specific to each entitiy:   

### Template Zipmover
When the zipmover is triggered from rest, it travels to the next knot of the spline.  
 - return type: How the zipmover should return
   - none: The zipmover will move down its path once, getting stuck at the end
   - loop: The zipmover can be triggered from the last node and will travel to the first
   - normal: The zipmover travels backwards through the knots once it reaches the end. Vanilla behavior.
 - activation type: How to activate the zipmover.
   - ride: normal behavior
   - dash: activate by dashing into a solid part of the template
   - ride/dash automatic: require the player to activate at the first node but move through all remaining nodes automatically (a la starlight station)
   - manual: the zipmover will only be triggered by triggering events. See the template trigger modifier for more details!

You may want to make grouped zipmovers. This can be done by specifying a channel - zipmovers on the same channel will move together.

### Template Belt
Creates a string of templates that move along a path like a conveyer belt. If loop is not selected, new instances will be created on the initial end and be destroyed at the far end.
 - speed: How far each item on the belt will travel along the segment in a second. The amount of time to travel from one knot to the next is 1/speed regardless of how far appart they are.
 - num per segment: The number of instances that will be on the belt per segment
 - initial offset: the offset of the first instance on the belt (from here, all further instances will have even spacing)

### Template Channelmover
Moves to the knot matching the channel. If it has three knots and the channel it is on changes from zero to five, it will move forward by 5 segments, wrapping around once and ending on knot 2. 
 - asym: an asymmetry parameter for speed. Moving in the negative direction has its speed multiplied by this amount.
 - easing: the easing to be applied when moving along each segment.
 - complete: the channelmover won't switch its direction until it reaches a knot. Changes behavior only when the channel changes while the mover is in motion.
 - alternate easing: Easing applies the same in both directions of movement

### Template Swapblock
Dashing will move the block to the next node. You can specify custom speeds. Does not automatically return by default, though the behavior can be enabled.

## Collinding Templates
Colliding templates move through the level and are stopped when a solid they contain hits a solid or jumpthru in the level (like vanilla fallingblocks or move blocks). There are various options they all share:
 - Hit Jumpthrus: Whether jumpthrus will stop the template's motion. (Only stops templates going in the opposite direction of the jumpthru. A left-facing jumpthru from maddie's helping hand will only stop left-moving colliding templates - the same behavior as it exists for players)
 - throughDashblocks: Whether the entity will go through dashblocks and tempalte blocks
 - leniency: The amount of cornercorrection these entities will use when blocked by a small amount
 
All entities here are highly configurable with physics options, custom speeds and swappable sound effects

### Template Pushblock
Like the entity from sj's frosted fragments, dashing into this entity will push it in the direction of the dash. 
 - no physics time: the grace time in which gravity does not apply after being hit. Specifying more values (comma sepperated) will apply them to various physics moments. In order: Dash, block beneath removed, template hitting a spring, hitting a spring on the template
 - Horizontal Drag: the drag applied horizontally. By default, the drag on floors is twice as high as midair. Specifying two values (comma seperated) will use the second value as the floor drag.
 - alwaysDrag: apply horizontal drag even in no physics time

There are many other customizable physics settings but they are all intuitive.

### Template Falling Block
A falling block. Custom falling directions can be specified.
 - Trigger channel: When this channel changes, the block will get triggered
 - Set trigger channel: Set the trigger channel above to 1 when starting to fall. Can be used to make grouped falling blocks that are triggered together.
 - triggered by riding: the default behavior. When unchecked, can only be triggered by triggering events (see trigger modifier)
 - Reverse channel: Reverses the direction the template falls when set.

### Template Moveblock
A moveblock. Placing a node adds an arrow decal that indicates the direction of movement. There is an option to make these steerable
 - uncollidable blocks: Uncollidable solids in the template (such as nonpresent cassette blocks) won't stop the block from moving through stuff

### Template Kevin
Works like kevin. The directions he can be hit from can be specified and an option for no auto returning is available. Speed can also be customized.

## Templates that sometimes disappear
### Template Cassette Block
Turn template into cassette
 - channel: which channel to make the entities solid on. Also controls which material group this entity is a part of. If no material group exists on the specified channel, the template will simply become invisible when its channel is not activated. See advanced cassette section for more details. 
 - freeze: whether to stop entities from updating when not solid

### Template Staticmover
Attach a template to a moving solid
 - Liftspeed smear: Due to the way blocks move in celeste, the amount blocks move in any given frame is inconsistent when not moving at a multiple of 60 speed. This specifies how long liftspeed should be 'smeared' over to provide more consistency.
 - Smear average: The default behavior is to take the maximum liftspeed over the smeared frames - this will use average instead.
 - Channel: The cassette layer to use as visuals when the staticmover is disabled (from block disappearing). See more information in cassette section. If
this is left blank, the template will be destroyed/reconstructed whenever the staticmover is disabled or enabled. Put any value into this field to disable this behavior.

### Template Fake Wall
Fake wall; disappears when you enter it. (It's supposed to be persistent but like I accidentally deleted that line right before last release)
 - Freeze: suppress all entity updates that are part of the wall
 - dontOnTransitionInto: won't appear at all if you transition into this entity
 - Persistent - whether to stop loading this entity once it is uncovered once. Saved in session (i.e. restarting chapter resets this)
 - Disappear Depth - depth of the template as it disappears

## Template Holdable
Holdable container esque template. The collider size exactly matches the size in loenn. If a node is used, will align with the node origin in the template filler. Many of the fields are self-explanatory. The less obvious ones are
 - Always Collidable: Keep solids in the template collidable even while being held by Madeline. Do not put solids on top of where Madeline would be if using this.
 - Holdable collider expand: Expand the holdable collider (the zone that can be used for pickups) outwards by this amount. Giving just one value will expand all sides by the same amount. Giving two (comma seperated) will expand the top and bottom by the first and the sides by the second. Three specify the top, sides and bottom in order and 4 dictates each side in clockwise order.
 - Player/Holdable momentum weight: How to determine speed after grabbing. Holdable weight of 1 and player weight of 1 will add together both velocities for final speed. Weights can be above one (to the joy of a certain mapper ;shivers;)

## Modifier templates
These templates modify the behavior/interactions of entities inside them

### Material template
For use with material layers. See wiki on the material controller

### Template Dreamblock Modifier
Turn this into a big dreamblock. Entities work normally if the player is not dashing but if they are, anything in this template can be dreamdashed through without normal interactions. Moving entities in this template will give the player liftspeed when traveling through.

### Template Trigger Modifier
ugh i don't wana write this now

### Template Block
A generic template for pasting in something that doesn't need to move/disappear/be attached to stuff
 - Exit block behavior: Whether to make this block an exit block (will be invisible if the player starts inside it and will fade in once the player leaves)
 - Triggerable: Whether this should break on trigger events (see trigger modifier)
 - Trigger on break: Whether breaking this should trigger parent templates
 - Breakable by blocks: Whether colling templates will break this block
 - Visible: Whether the things in the template are visible
 - Collidable: Whether they can be collided with
 - Active: Whether entities inside should update
 - Can break: whether the player's dash can break this block
 - Only redbubble...: like the temple blocks you need a redbubble for yaknow?
 - Persistent: if the block has been broken, don't make it again when the room is reloaded



### Templalte Cassette Block Manager
Manages visuals for template cassette blocks and can also be used to set up a rhythm. This is a very non-trivial entity. Sorry. It is recommended to look at auspicioushelper test map for clarification if confused. We use timeevents to refer to a list of things to do at a certain time. They are specified as a k/v pair like "sound:[SOUNDEVENT],channels:{x:1,y:0}" (do not use quotes). The sound can either be big/small to use the default cassette clicks or an fmod event path. Channels specify a list of channels to set and the values to set them to.
 - timings: List of time/timeevent pairs. May appear like "0:{sound:big,ch:{x:1,y:0}},1:{sound:small},2:{sound:big,ch:{x:0,y:1}},..."
 - materials: Specifies how to render things when they are not solid. Can be left blank to make entities completely invisible. Takes the form of [CHANNEL]:{param1:...,param2:...} where [CHANNEL] is the channel used by the templates (including verbatim modifiers! x will not render in a group with x[+0]) and the usable params are
   - border: hexcolor of the border
   - innerlow/high: these values will be interpolated between based on the color the entity would have at the given position. For instance, innerlow:#0008, innerhigh:#4448 would cause a dimmer version of the original entities to be present when not solid
   - x/y/time/phase: coefficients for sine function for diagonal stripes. x:0,y:1 creates horizontal stripes, x:1,y:0 does vertical and x:0.7,y:0.3 would do diagonal. Use smaller values to have wider stripes.
   - stripecutoff: cutoff of sine function to use for stripes. Between -1 and 1. Higher values result in skinnier stripes.
 - channel/useChannel: If selected, will only activate the timing loop when a certain channel is active 
 - onactivate/deactivate: The timing event to use when the activation channel changes to active/inactive
 - beats per measure: As expected, specifies highest key for timing events used in timings section
 - beats per minute: beats per minute
 - correct: If active, will run through timing events when reactivated to correctly set channel state
 - trysync/offset: to be implemented later, whether to try to sync to music

### Entity ID Marker
To mark an entity for later use in channel math controller reflection functions. Uses the loenn entity ID as the parameter 'path'. This does not work for all entities but does work for many. With templates, it becomes possible to have many entities from the same id. When using this entity to mark items in templates, use the entire path of the template's entityid's. Say you are placing a template cassette block containing a template zipmover containing a jelly. You should use the path [ID of template cassette block]/[ID of template swapblock]/[Id of jelly]