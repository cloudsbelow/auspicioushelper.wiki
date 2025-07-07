[obsolete wiki] i rewrote this and it didn't save apparently... just look at the examples in test map sorry


Load shader effects and place them at various depths! This overrides the typical rendering pipeline when in use.
 - **Path**: path to shader effect in effects folder. Do not include .cso extension in this path.
 - **params**: uniform parameters to pass to the shader as a list of k/v pairs. Can pass bools, colors, ints, floats and floatarrays as well as dynamic channel values. An example parameter set may appear as "color:#fff, strength:@strchannel*0.3, offset: 0.15, position:[1,1]"
   - Colors declared as hex values are passed as float4
   - float/int type is determined by the existence of a decimal point in the provided thing
   - Channels must be prepended with an @ and can be amended by a multiplicative factor to use (since channels take integer values and we pass uniform floats to the shader). To pass one tenth the value of a channel *numjumps* you would use *@numjumps/10* as your parameter value.
   - Lists specified as *[n1, n2, n3]* are passed as contiguous floats to the shader. If filling a float3 value, there should be 3, for instance, and if filling a float2[5] or float[10] there should be 10. Just use what makes sense.
 Monogame hates me so sometimes these can be weird.
 - **Path**: an identifier for this shader. ***If the identifier is the same, auspicioushelper assumes the path and params are the same.*** Leave blank to automatically use a identifier unique to the path and params. Effects will be kept at full strength when transitioning if a materialcontroller with the same identifier is present both before and after.
 - **Depth**: at what depth to render this effect
 - **Fade in/out**: How to fade in/out the effect when moving from a room without it to a room with or vice versa.
   - *Always*: Keep this effect at full strength for the entire transition
   - *Never*: Do not show this effect for the entire transition
   - *Linear/Cosine/Sqrt*: different easing functions
 - **independent**: whether this effect can be used without first rendering the higher depth portions of the scene. If unchecked, the incomplete gameplay buffer will be passed to the shader on texture 2. ***Do not uncheck this if it can be avoided for better performance***.
 - **always**: Whether to draw this effect even if there are no materials in the layer's queue (This is for a future wip system and should always be checked)
 - **simple**: Part of same wip system, do not check.
 - **uselast**: Whether to pass the previous frame's result to the effect. If checked, passes the texture on texture 4
 - **usebg**: Whether to pass the bg stylegrounds to the effect. Since monocle renders these after gameplay, this requires switching the order which can cause visual issues with other effect mods. ***Only check if needed***.
 - **reload**: Whether to reload the effect when the entity is constructed. Can be useful if you are coding an effect and want to test changes without relaunching the game. The default behavior is to cache effects.